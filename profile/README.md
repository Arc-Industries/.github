<p align="center">
  <img src="https://raw.githubusercontent.com/Arc-Industries/.github/main/Banner2.png" alt="Arc Corporation" width="100%" />
</p>

<h1 align="center">Arc Corporation</h1>

<p align="center">
  <strong>Operating systems, interfaces and cloud services.</strong><br />
  Arc is a technology company building software from the kernel to the setup screen.<br />
  Privacy, security and accessibility guide how we design each part.
</p>

<p align="center">
  <a href="#arcos"><img alt="ArcOS · In development" src="https://img.shields.io/badge/ArcOS-In_development-2563EB?style=flat-square&amp;labelColor=172554" /></a>
  <a href="#arfs"><img alt="ARFS · File system" src="https://img.shields.io/badge/ARFS-File_system-0F766E?style=flat-square&amp;labelColor=134E4A" /></a>
  <a href="#axisos"><img alt="axisOS · Prototype" src="https://img.shields.io/badge/axisOS-Prototype-7C3AED?style=flat-square&amp;labelColor=3B0764" /></a>
  <a href="#accounts"><img alt="Arc Accounts · In design" src="https://img.shields.io/badge/Arc_Accounts-In_design-BE185D?style=flat-square&amp;labelColor=500724" /></a>
</p>

<p align="center">
  🌐 <a href="https://madebyarc.dev"><strong>madebyarc.dev</strong></a> &nbsp; · &nbsp;
  👥 <a href="https://github.com/Arc-Industries/.github/blob/main/collaboratorsAndMembers.md">Meet the team</a> &nbsp; · &nbsp;
  ✉️ <a href="https://github.com/Arc-Industries/.github/blob/main/contactUs.md">Contact us</a>
</p>

<a name="arcos"></a>

## 🖥️ ArcOS

ArcOS is our desktop operating system. We’re building it from the ground up, from the first instructions that run at startup to the services applications rely on.

### ⚙️ Inside ArcOS

| Component | What it does |
| :--- | :--- |
| **UEFI boot** | Takes over from the computer’s firmware and prepares the system to start the kernel. |
| **Kernel** | Manages the processor, memory and hardware through a monolithic architecture. |
| **Memory management** | Uses paging to map the virtual addresses software works with to physical memory. |
| **Scheduling and interrupts** | Decides which task runs next and responds when hardware needs attention. |
| **Driver framework** | Gives device drivers a common way to communicate with the operating system. |

<a name="arfs"></a>

### 🗂️ ARFS · Arc File System

**ARFS is the native file system for ArcOS.** It defines how the system organises files and directories on disk and finds their contents again.

When an application opens a document, it knows the file by its path. ARFS connects that path to the data on the drive. We develop ARFS alongside the ArcOS kernel so we can design how the two handle file access together.

> [!NOTE]
> 🔒 **ArcOS is in active development.** The [source repository](https://github.com/Arc-Industries/ArcOS) is private and only accessible to the ArcOS development team.

<a name="axisos"></a>

## 📱 axisOS

axisOS is our mobile operating system concept. We use interactive Figma prototypes to explore how the interface looks, moves and responds to touch.

**First-time setup** is one of the first experiences we’re designing. The order of the screens matters just as much as the layout.

1. 🌍 **Language** — Choose the language for the rest of setup.
2. ♿ **Accessibility** — Adjust the interface before working through the remaining screens.
3. 📶 **Wi-Fi** — Choose a network and connect.

Putting accessibility before Wi-Fi means you can adjust the screen before you need to read a list of network names or enter a password.

<a name="accounts"></a>

## ☁️ Arc Accounts

We’re designing Arc Accounts as one place to manage your devices, cloud services and account security. Our current work focuses on how those settings fit together.

| Area | What we’re designing |
| :--- | :--- |
| 📲 **Devices** | A record of the devices linked to your account and their backup settings. |
| ☁️ **Arc Cloud** | A breakdown of storage used by photos, files, messages and backups. |
| 🛡️ **Privacy** | Controls for email aliases, forwarding addresses and Secure Relay. |
| 🔑 **Recovery** | Options for regaining access using recovery codes, words or a recovery file. |
| 👥 **Family sharing** | A view of family memberships and the services shared with each group. |

---

<p align="center">
  <strong>Arc Corporation</strong><br />
  <a href="https://madebyarc.dev">Website</a> &nbsp; · &nbsp;
  <a href="https://github.com/Arc-Industries/.github">Public resources</a> &nbsp; · &nbsp;
  <a href="https://github.com/Arc-Industries/.github/blob/main/trademarkLicenseAgreement.md">Trademark and branding licence</a>
</p>
