<h1 align="center">Qemu Windows 9 - Legacy VM and Emulator Manager for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-166534?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>QEMU for Windows, VM snapshots, legacy systems, virtual networking</i></p>

<p align="center"><img src="./assets/cover.png" alt="Qemu Windows 9 on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://betty5aputra2002.github.io/qemu-windows-9/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A systems consultant who supports small offices still running Windows 98 and XP machines for billing and inventory software. They have used Qemu Windows 9 for three years, mostly spinning up legacy VMs for compatibility testing and handing cold backups back to clients.
​
## Opening question
​
> Q: What does a normal working day with Qemu Windows 9 look like for you?

Most mornings I boot a saved XP machine to reproduce a client's print bug, then clone it before touching anything. The snapshot panel in Qemu Windows 9 is where I live: one click takes a named state, so when a driver test goes sideways I roll back in seconds instead of rebuilding the guest from scratch.

## On the workflow

> Q: How do you start a new project in Qemu Windows 9?
​
I create a fresh VM profile, point it at an existing disk image, and set the network mode to the built-in user-mode NAT before first boot. That gives me internet access for updates without exposing the guest to the office LAN, which matters when the guest OS is a decade past its last patch.

> Q: What does the middle of a session look like?

Testing, mostly. I take a snapshot tagged "pre-install", run the installer, then another tagged "post-install", and compare. The Qemu Windows 9 snapshot manager lists them with timestamps, so I can jump between clean and dirty states while a client is on the phone and answer within a minute.

> Q: How do you finish and hand work back?

I shut the guest down cleanly, then export the disk image and a copy of the snapshot tree into a dated folder. The configurable virtual networking helps here: I switch the adapter back to isolated mode so the archived VM cannot phone home if a client opens it later on their own machine.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Snapshots | take them before every experiment, no exceptions |
| NAT networking | best kept at defaults for legacy guests |
| Bridged mode | worth learning early if you test LAN software |
| Disk formats | qcow2 over raw, the snapshot support pays for itself |
| Nested emulation | overrated, avoid unless you truly must |

## Closing question

> Q: What would you tell someone starting with Qemu Windows 9 today?

Adopt one habit from day one: name every snapshot with a date and a reason, not "snap1". Six months later, a readable snapshot label is the difference between a five minute rollback and an afternoon spent guessing which state still had the working serial port config.

## Notes

QEMU is a trademark of its respective owners, and Windows is a trademark of Microsoft Corporation. Qemu Windows 9 is an independent packaging and management layer and is not affiliated with or endorsed by either project.

<!-- m:e1ac2f663a -->
