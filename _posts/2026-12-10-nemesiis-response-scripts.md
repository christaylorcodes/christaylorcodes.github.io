---
layout: post
title: "NemesIIS (CVE-2026-142748): Find, Patch and Hunt with PowerShell"
short_title: "NemesIIS Response Scripts"
date: 2026-12-10 08:00:00 -0000
categories: [PowerShell, Security]
tags: [PowerShell, IIS, ASP.NET, CVE-2026-142748, ConnectWise Automate, MSP]
author: Chris Taylor
excerpt: "NemesIIS lets anyone run code on an unpatched IIS server, and it's being exploited now. Here are free PowerShell scripts that find exposed hosts, install the fix, confirm it's actually live, hunt for signs of compromise, and triage what they flag. Built for ConnectWise Automate, usable from any RMM."
description: "Respond to NemesIIS (CVE-2026-142748) across a fleet of IIS servers with free PowerShell scripts: exposure and compromise monitors, an automated .NET patch with restart, read-only triage, and a request-filtering stopgap for servers with no fix."
---

Here's the short answer if you manage Windows servers and IIS is on any of them:

1. **Find exposed hosts.** Run `Test-NemesIISExposure` as a monitor on every server.
2. **Patch them.** Run `Install-NemesIISPatch`. It restarts the server, because the fix isn't live until it does.
3. **Hunt.** Run `Test-NemesIISCompromise` as a monitor on every IIS host.
4. **Triage what it flags.** Run `Invoke-NemesIISTriage` on each flagged host and read the verdict.
5. **Contain what you can't patch.** Server 2012, 2012 R2 and 2008 R2 have no fix. Retire them, isolate them, or stop IIS.

All the scripts are free on GitHub: [christaylorcodes/NemesIIS-Response](https://github.com/christaylorcodes/NemesIIS-Response). The README there is the full reference for each script; this post walks through the response. They're built for ConnectWise Automate, but they're plain PowerShell. If your Remote Monitoring and Management (RMM) tool can run a script as SYSTEM and read one line of output, they'll work there too.

---

## What NemesIIS Is

NemesIIS (CVE-2026-142748) is an unauthenticated remote code execution flaw in the .NET Framework ASP.NET runtime compilation pipeline, the `System.Web` part. Microsoft shipped the fix on December 8. Huntress saw exploitation starting December 9.

The part that matters for you:

- **Any IIS host with ASP.NET 4.x or 3.5 is exposed.** That includes plain IIS sites, RD Web Access, Exchange, WSUS and Citrix portals.
- **You don't need an ASP.NET app installed.** The feature being there is enough.
- **ASP.NET Core and .NET 5+ aren't affected.**
- **The fix is the December 2026 .NET Framework security update.** The KB depends on the OS build and the installed .NET 4.x branch.

[Huntress has the full write-up](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet), with the attack chain and indicators. Read it. The compromise checks in these scripts are built on it, including its later updates and its [published indicator list](https://github.com/huntresslabs/threat-intel/blob/main/2026/2026-12/20261210_IoC_NemesIIS.csv). A few extra indicators come from other vendors, and the README lists them all.

There's also a second flaw, **iis2bleed (CVE-2026-145705)**. It's an http.sys bug that can leak the ASP.NET machine key, and the December **cumulative update** fixes it, not the .NET update. Install both.

---

## Step 1: Find Exposed Hosts

`Test-NemesIISExposure` is a remote monitor. It prints exactly one line, so set it to **Regex Match `^OK`** and anything else alerts.

```text
OK patched: System.Web 4.8.9366 >= 4.8.9366 [IIS,Exchange] [v1.1.0]
ALERT vulnerable: System.Web 4.8.9300 < 4.8.9366, needs KB5137284 [IIS,RDWeb] [v1.1.0]
ALERT not live: System.Web 4.8.9366 >= 4.8.9366; w3wp started 2026-12-10 01:20 UTC, before the fix
      install 2026-12-10 01:23 UTC - restart or iisreset [IIS] [v1.1.0]
ALERT cumulative update missing: System.Web 4.8.9366 >= 4.8.9366; iis2bleed: build 20348.5900 <
      20348.6016, needs KB5133464 (December cumulative update); HTTP/2 on, HTTP/3 off [IIS] [v1.1.0]
```

It checks every host with IIS. That includes hosts where no ASP.NET feature shows up, because a server can report no ASP.NET and still be exploitable.

**Patched isn't the same as live.** This is the one that'll catch you out. If a `w3wp.exe` worker process started before the update was installed, it's still running the old `System.Web`. The KB is installed, the file version looks right, there's no pending reboot, and the host is still vulnerable. The monitor compares worker start times to the fix's install time and alerts `not live` until IIS or the server restarts.

It also flags a missing December cumulative update, so iis2bleed doesn't slip by, and says whether HTTP/2 and HTTP/3 are on, since the leak needs one of them. On hotpatch servers it only counts the fix as installed when the hotpatch KB is there, because a regular server can sit on a similar build number without it.

It's too long to paste as an Automate remote monitor command, so the monitor installer (Step 3) puts it on the host as a file and you point the monitor at that. Or run it as a script across your servers for a one-off report.

---

## Step 2: Patch

`Install-NemesIISPatch` does the boring parts so you don't have to look up KBs per server:

- **Picks the right KB** by OS build and .NET branch, from Microsoft's December data.
- **Downloads it from the Microsoft Update Catalog** and checks the Microsoft signature.
- **Installs it with DISM.** DISM before Windows 11 can't add an MSU online, so the script expands it and adds the CAB. That also works when the Windows Update service is disabled, which is common on RMM-managed servers.
- **Repairs once if it has to.** A damaged component store gets one `DISM /RestoreHealth` and a retry. That can take an hour, so give the script a 120-minute timeout.
- **Restarts by default**, with a 5-minute warning to signed-in users. `-NoReboot` skips the restart. `-RebootMessageSignature 'Your IT team'` adds a sign-off to the warning.

One result line comes back for your RMM to read:

```text
Status=Success|Result=...|LogPath=C:\Windows\LTSvc\logs\Install-NemesIISPatch.log|Data=...
```

Two things it won't do. It won't put Exchange DAG members into maintenance mode, so patch those one at a time. And it won't install the cumulative update, so your normal patching still has to.

---

## Step 3: Hunt

`Test-NemesIISCompromise` is the second monitor. It's read-only and looks in these places:

- **`C:\Windows\Temp`** for the files Huntress saw dropped: command output files, GodPotato, a fake `svchost.exe`, the miner and agent payloads. It also reads the start of recent text files for the markers exploit output leaves behind, so a renamed output file still shows up.
- **`C:\ProgramData\netsvc`**, the folder the miner installs into
- **IIS logs** from the last three days for exploit requests
- **Temporary ASP.NET Files** for compiled payload remnants
- **netstat and the DNS cache** for the published attacker IPs and domains. A listed IP that only connected *to* your website is noted, not alerted, because that's just the exploit request arriving.

The tricky part is noise. Huntress says most of what they see right now is attackers checking which servers are vulnerable. A probe either sets a response header to check whether the code ran, or runs read-only recon like `whoami`. If every probe alerted, you'd have a red dashboard and no idea which hosts actually matter. So the monitor tells them apart:

- **Probes and recon are counted** in the OK line. They don't alert.
- **Actions alert.** That's a command hidden in the request body, PowerShell, a download, file changes, or an output file on disk.
- **Requests IIS turned away are counted, not alerted.** That's 404 for a wrong path guess, 400 when ASP.NET refused, and 403 for an IP restriction.

That last one has a limit you should know about. Huntress warns not to rely on status codes: the injected code runs before the error the request ends with, and code that ran can set its own status. The monitor stays quiet on these so patched hosts don't light up, but triage takes a second look (Step 4). If you see a pile of "rejected" command requests on a host that was unpatched at the time, triage it anyway. The dropped-file and network checks are the backstop.

Generic scanner traffic with NemesIIS-style dot paths (`/.../`) is counted in the OK line too, never alerted. Plenty of sites answer every URL with a 200, and scanners would otherwise turn your dashboard red.

When you've triaged and cleaned a host, write the current UTC time to `C:\Windows\LTSvc\NemesIIS-Triage\Reviewed.txt`. Older evidence stops alerting and anything new still does.

**Installing the monitors.** Both monitors are too long to paste into an Automate remote monitor, because those cap out at 8,191 characters. So `Install-NemesIISCompromiseMonitor` puts both on the host as files instead. It downloads from GitHub **pinned to one commit and a SHA256 hash per file**, refuses anything that doesn't match, and locks the folder to SYSTEM and Administrators. A script that runs as SYSTEM every few minutes shouldn't be something anyone can swap, including whoever controls the GitHub repo later. The README has the remote monitor commands.

---

## Step 4: Triage What It Flags

`Invoke-NemesIISTriage` is read-only. Big IIS logs take longer, so give it a 30-minute timeout.

It's too big to paste into Automate, so you run it through `Invoke-NemesIISScript`, a small launcher you do paste. The launcher downloads triage (or the patch script) from GitHub with the same commit and SHA256 pinning as the monitor installer, then runs it and passes back its result.

Triage collects:

- **The patch timeline**, including when the fix actually went live (the first boot after install)
- **IIS sites and app pools**, plus the **names** of the `web.config` secrets you'll need to rotate, and where the server-wide machine keys live
- **Every exploit request**, with the attacker's client IP, the HTTP status and how long it took
- **Evidence copies**, `w3wp.exe` child processes, persistence and public connections
- **File hashes** checked against the ones Huntress published, and the payload names Huntress saw, wherever they turn up

Then it gives you a verdict, worst first:

| Verdict | What it means |
| --- | --- |
| Compromised: commands ran | Output files, attacker tools, webshells or `w3wp` children found |
| Compromised: command request | A command request was served, and the command was in the body, so it's not logged |
| Compromised: code ran (recon) | Recon ran |
| Possibly compromised | A command request got a 302 or 400 while the host was vulnerable, but took long enough to have compiled |
| Exploitable: probe code ran | Only probes were served |
| Attempted / Probed | Requests came in but were rejected, or arrived after the patch |
| No exploit requests found | Nothing in the logs |

That "possibly" row is the status-code limit from Step 3. Compiling the exploit takes seconds, while a request that was turned away comes back in a few hundred milliseconds. So a slow 302 or 400 gets flagged, and a fast one doesn't. Timing is a hint, not proof: it can raise a verdict, but a fast response never clears a host.

Persistence names other vendors reported, and Huntress tool names found outside the folders Huntress saw, show up as review items rather than changing the verdict.

Everything lands in a folder and a zip under `C:\Windows\LTSvc\NemesIIS-Triage\`, ready to attach to a ticket or hand to your incident response partner.

**Don't take a quiet EDR as a clean bill of health.** We've seen hosts where commands ran without an EDR alert. Search your EDR's raw process data for anything started by `w3wp.exe` around the times triage shows, rather than relying on its alerts.

If the verdict says commands ran, treat it as a full compromise. That means rotating every secret on the box, including the ASP.NET machine keys, especially where iis2bleed was unpatched too. Order matters:

1. **Install both fixes and restart first.** The .NET update and the cumulative update. Rotate before that and the new keys can leak the same way.
2. **Replace the machine keys.** That's the explicit ones in `web.config` and `machine.config`, and the auto-generated ones. Triage tells you where they are. Web farms change every node together.
3. **Rotate everything else.** The `web.config` secrets triage names, and the app pool and service account passwords.

If you can't install the cumulative update yet, turn off HTTP/2 and HTTP/3 in the registry to close the iis2bleed leak until you can. The README has the keys and a `curl` check.

---

## Step 5: The Servers You Can't Patch

Server 2012, 2012 R2 and 2008 R2 don't get a fix. The real answer is to retire them, isolate them, or stop IIS.

`Set-NemesIISRequestFilter` is a stopgap for the gap between now and then. It adds server-level IIS request filtering that blocks the WinSxS path every published exploit request uses, so IIS returns 404.5 before ASP.NET compiles anything.

**It isn't Microsoft or Huntress guidance, and it isn't a fix.** A variant that takes a different path walks right past it. Test it on one host first. The README has the URL to request and the log entry to look for.

---

## Things That'll Bite You

A few lessons from building these, in no particular order:

- **Automate stores scripts in a 64 KB column.** Triage outgrew it. Rather than squeeze it, the bigger scripts now download from GitHub at run time, pinned to a commit and a hash, so only small, stable launchers live in Automate. When a new version ships, you re-paste the launcher and installer to pick up the new pins.
- **Automate expands `%name%` in pasted scripts.** A `%temp%` inside a regex becomes a real path before PowerShell ever sees it. The pasted scripts don't contain any.
- **The Automate agent is 32-bit.** Without care, it reads `SysWOW64` and `WOW6432Node`, where IIS and the servicing data aren't. The scripts relaunch in 64-bit or read through `Sysnative` and the 64-bit registry view.
- **Big IIS logs are slow in PowerShell** if you build strings from a `char[]`. Decoding with one .NET call and only running the regex on chunks that contain a known token took one scan from about three minutes to about four seconds.

---

## Get the Scripts

Everything's at [github.com/christaylorcodes/NemesIIS-Response](https://github.com/christaylorcodes/NemesIIS-Response), MIT licensed. The README covers each script, its timeout and its output, how to run them outside Automate, and the known limitations. The CHANGELOG lists what's changed as Huntress and others publish more.

Test on one host before you roll anything out. If something doesn't work on your servers, open an issue. Thanks to [Huntress](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet) for publishing the indicators so quickly.
