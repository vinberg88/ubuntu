<p align="center">
  <a href="https://github.com/vinberg88">
   <img width="729" height="207" alt="ubuntu-bild" src="https://github.com/user-attachments/assets/6ed9f9f1-3c45-4357-bc65-ab72e848a7ca" />
</p>

This script for UBUNTU 24.04 will make any desktop to start for WSL [Start scirpt for ubuntu 24.04](https://github.com/vinberg88/ubuntu24.04-wsl2-systemd-script)

**Developed by [Mattias Vinberg](https://github.com/vinberg88)** | **[Ubuntu](https://ubuntu.com)** 2026

# Ubuntu for Windows 11 — Linux Desktops via WSL

<p align="center">
  <img src="https://img.shields.io/badge/Windows-11-0078D4?logo=windows11&logoColor=white" alt="Windows 11">
  <img src="https://img.shields.io/badge/WSL-2-4D4D4D?logo=linux&logoColor=white" alt="WSL2">
  <img src="https://img.shields.io/badge/Ubuntu-22.04%20%E2%86%92%2026.10-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu versions">
  <img src="https://img.shields.io/badge/Desktop-X11%20%2F%20Wayland-772953" alt="X11 and Wayland">
</p>

Run full Linux desktop environments on **Windows 11 with WSL2** using Ubuntu releases from **22.04 LTS through 26.10**.

This repository collects installation guides, screenshots and videos for running different Linux desktops on Ubuntu under WSL. The goal is simple: test as many desktop environments as possible and document working setups for Windows 11.

You can also use Ubuntu normally from the terminal with tools such as **vim, emacs and nano**, and install applications, compilers and libraries from the Ubuntu repositories maintained by Canonical.

**WSL INFO [WSL](https://vinberg88.github.io/)**

WSL stands for Windows Subsystem for Linux, a feature of Windows that allows users to run a Linux environment directly on their Windows machine without needing a separate virtual machine or dual-booting.


---

Test UBUNTU 27.04 and it works well via WSL - 2026

Open Powershell and install Ubuntu 27.04 via powershell

    wsl --install Ubuntu-26.04 --name Ubuntu-27.04

Now Update all to Ubuntu 27.04 Ubuntu Tenacious T-Rex (development branch) x86_64

Copy and Paste in terminal:

    sudo cp /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
    sudo sed -i 's/resolute/tenacious/g' /etc/apt/sources.list.d/ubuntu.sources

And Just UPDATE all to Ubuntu 27.04:

    sudo apt update && sudo apt dist-upgrade

DONE =] Test by typing this in terminal.

    lsb_release -a

    Distributor ID: Ubuntu
    Description:    Ubuntu Tenacious T-Rex (development branch)
    Release:        27.04
    Codename:       tenacious

    Thank you for testing Ubuntu Tenacious T-Rex 27.04 - Relase date next YEAR =)

<p align="center">
<a href="https://github.com/vinberg88">
<img width="1200" height="500" alt="Ubuntu-27 04" src="https://github.com/user-attachments/assets/f17f0e02-0254-4819-bb77-c00cfc418750" />
</p>

---

## Quick Overview

| Ubuntu version | Desktop | Display | Install guide | Video |
|---|---|---|---|---|
| **27.04 LTS** | Cinnamon | X11 / X410 | [Guide](Ubuntu-27.04-Cinnamon.txt) | YOUTUBE COMMING |
| **26.04** | NIRI | Wayland | [Guide](Ubuntu-26.04-NIRI.txt) | [YouTube](https://www.youtube.com/watch?v=fgJOtVvZyRA) |
| **26.10** | GNOME 51 | Wayland | [Guide](Ubuntu-26.10-Gnome51.txt) | [YouTube](https://www.youtube.com/watch?v=oRg0p-oceAY) |   
| **27.04 LTS** | MATE | X11 / X410 | [Guide](Ubuntu27.04-MATE.txt) | [YOUTUBE](https://www.youtube.com/watch?v=3lUmjcDlluU) |
| **27.04 LTS** | KDE Plasma 6 | X11 / X410 | [Guide](Ubuntu-27.04-KDE6.txt) | [YouTube](https://www.youtube.com/watch?v=zS_EUWQ78KI) |
| **26.10** | KDE Plasma 6 | X11 / X410 | [Guide](Ubuntu26.10-KDE.txt) | [YouTube](https://www.youtube.com/watch?v=mQXaubKRRRU) |
| **26.04 LTS** | KDE Plasma 6 | X11 / Wayland | [Guide](Ubuntu26.04-KDE.txt)  | [YouTube](https://www.youtube.com/watch?v=JRmqEL7EVF4) |
| **26.04 LTS** | Cinnamon DE | X11 / Wayland | [Guide](Ubuntu-26.04-cinnamon.txt)  | [YouTube](https://www.youtube.com/watch?v=lZxRtC17xzk) |
| **25.10** | UKUI | X11 / X410 | [Guide](UBUNTU-25.10-UKUI.txt) |  [YouTube](https://www.youtube.com/watch?v=cy_jWZgNfks) |
| **24.04 LTS** | Budgie | X11 / X410 | [Guide](Ubuntu24.04-BUDGIE.txt) | [YouTube](https://www.youtube.com/watch?v=JtnlmX010mM) |
| **24.04 LTS** | Pantheon | X11 / X410 | [Guide](Ubuntu-24.04-Pantheon.txt) | [YouTube](https://www.youtube.com/watch?v=gXKeX5Ykjj8) |
| **24.04 LTS** | UKUI | X11 / X410 | [Guide](UBUNTU-24.04-UKUI.txt) | [YouTube](https://www.youtube.com/watch?v=me_5z6B7AXc) | 
| **22.04 LTS** | Deepin | X11 / X410 | [Guide](Ubuntu22.04-Deepin.txt) | [YouTube](https://www.youtube.com/watch?v=ecsessrf5ac) |
| **24.04 LTS** | GNOME | X11 / X410 | [Guide](UBUNTU-24.04-GNOME.txt) | YOUTUBE COMMING |
  
## Requirements - Ubuntu WSL =]

<p align="center">
<a href="https://github.com/vinberg88">
<img width="480" height="156" alt="canonical" src="https://github.com/user-attachments/assets/70098060-a4e3-457d-a057-c35f7a7d537b" />
</p>

Recommended setup:

- **Windows 11**
- **WSL2**
- **WSLg** for Linux GUI/audio integration
- **X410** for full X11 desktop sessions
- A current Windows / WSL kernel
- Enough disk space for a complete Linux desktop environment

> Desktop support varies between Ubuntu releases. Some environments work best through X11/X410, while newer desktops may also use Wayland.

## Download Ubuntu WSL Images

Prebuilt Ubuntu WSL images from **22.04 through 26.10** are available here:

**[Download release 0.2.0](https://github.com/vinberg88/ubuntu/releases/tag/0.2.0)**

More WSL and Linux desktop projects:

**[github.com/vinberg88](https://github.com/vinberg88)**

## Project Goal

The goal of this repository is to build a practical collection of Ubuntu desktop environments running through WSL on Windows 11.

Planned and tested desktops include:

**GNOME · KDE Plasma · XFCE · Deepin · UKUI · Kylin · MATE · Budgie · and more**

Both **X11** and **Wayland** configurations are explored where possible.

<p align="center">
    <a href="https://github.com/vinberg88">
      <img width="734" height="272" alt="im" src="https://github.com/user-attachments/assets/5e8a8a28-690c-49d1-b3d1-cc1a8bb2f5a1" />
</p>
      
---

# Ubuntu 27.04 and Cinnamon Desktop

How to install Cinnamon desktop via Ununtu 27.04 - WSL - GITHUB - TEXT

    https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-27.04-Cinnamon.txt

How to install Cinnamon desktop via Ununtu 27.04 - WSL - YouTUBE - MOVIE

    Comming SONE....

<p align="center">
      <a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-27.04-Cinnamon.txt">
<img width="1920" height="1080" alt="Ubuntu-27 04-cinnamon" src="https://github.com/user-attachments/assets/0fe8df8b-3a31-4f07-9063-394685a2c3e1" />
</p>

About Cinnamon Desktop - https://ubuntucinnamon.org

Community-driven, featuring Linux Mint’s Cinnamon Desktop with Ubuntu at the core, packed fast and full
of features, here is the most traditionally modern desktop you will ever love. Cinnamon takes the more traditional
approach of a GNOME 2 and MATE-like desktop. Similar to Windows 7, it is easy to transition from your Windows
system to Ubuntu Cinnamon, and even if you still prefer to keep Windows on the side, you can always dual-boot
Windows and Ubuntu Cinnamon.

About Ubuntu Tenacious T-Rex 27.04 - https://ubuntu.com

Ubuntu is an ancient African word meaning ‘humanity to others’. It is often described as reminding us that ‘I am what I am
because of who we all are’. We bring the spirit of Ubuntu to the world of computers and software. The Ubuntu 
distribution represents the best of what the world’s software community has shared with the world. Canonical is the
publisher of Ubuntu. Members of the Canonical team lead aspects of Ubuntu such as the kernel, default desktop,
foundations, security, OpenStack, and Kubernetes. The first official Ubuntu release — Version 4.10, codenamed
the ‘Warty Warthog’ — was launched in October 2004, and sparked dramatic global interest as thousands of free
software enthusiasts and experts joined the Ubuntu community.

Regards Mattias Vinberg - SwEden - Cinnamon - Ubuntu 27.04

---

# Ubuntu 26.04 and NIRI desktop via Wayland.

How to install NIRI desktop via Ubuntu - https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-26.04-NIRI.txt

How to install NIRI desktop via Ubuntu 26.04 - WSL - MOVIE . https://www.youtube.com/watch?v=fgJOtVvZyRA

FIND START FILES FOR NIRI HERE: https://github.com/vinberg88/ubuntu/tree/main/NIRI

<p align="center">
    <a href="https://github.com/vinberg88/ubuntu/tree/main/NIRI">
<img width="1920" height="1080" alt="Ubuntu-26 04-NIRI" src="https://github.com/user-attachments/assets/5f10f011-d999-42da-b2a1-2f33f354bd34" />
</p>

About Ubuntu 26.04 - https://ubuntu.com - 2026 - WSL

Ubuntu today has many flavours and dozens of specialised derivatives. There are also special editions for servers, 
OpenStack clouds, and connected devices. All editions share common infrastructure and software, making Ubuntu a unique
single platform that scales from consumer electronics to the desktop and up into the cloud for enterprise computing.

About NIRI Desktop for Ubuntu 26.04 - https://github.com/niri-wm/niri

Windows are arranged in columns on an infinite strip going to the right. Opening a new window never causes existing windows to resize.
Every monitor has its ownseparate window strip. Windows can never "overflow" onto an adjacent monitor. Workspaces are dynamic and
arranged vertically. Every monitor has an independent set of workspaces, and there's always one empty workspace present all
the way down. The workspace arrangement is preserved across disconnecting and connecting monitors where it makes sense.
When a monitor disconnects, its workspaces will move to another monitor, but upon reconnection they will move back to the
original monitor.

---

# Ubuntu 26.10 and Gnome 51 via Wayland.

[Guide - how to install GNOME 51](Ubuntu-26.10-Gnome51.txt)

[Guide - Video via YouTUBE how to install GNOME 51](https://www.youtube.com/watch?v=oRg0p-oceAY)

Read About Ubuntu: https://github.com/vinberg88/ubuntu

Run your choice of Linux text editors, including vim, emacs, and nano. Install applications, compilers and libraries from the Ubuntu 
repository, securely maintained by Canonical. Ubuntu is a Linux distribution derived from Debian and composed mostly
of free and open-source software. Ubuntu is officially released in multiple editions: Desktop, Server, and Core
for Internet of things devices and robots.

<p align="center">
<a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-26.10-Gnome51.txt">
<img width="1920" height="1080" alt="Ubuntu-26 10-Gnome51" src="https://github.com/user-attachments/assets/20758635-fd3b-4e45-90c5-ea29447fdfa3" />
</p>

Read About GNOME DESKTOP: https://www.gnome.org - 2026

Every part of GNOME has been designed to make it simple and easy to use. The Activities Overview is a simple way 
to access all your basic tasks. A press of a button is all it takes to view your open windows, launch applications, or 
check if you have new messages. Having everything in  one convenient place means you don’t have to learn your way 
around a maze of different technologies. 


---

# Ubuntu 27.04 and KDE 6  - BETA 

Install Ubuntu Tenacious T-Rex 27.04 and KDE 6. This is BETA. Ubuntu is a free and open-source 
operating system based on the Linux kernel, developed and maintained by Canonical Ltd. Since
its initial release in 2004, Ubuntu has grown rapidly in popularity due to its ease of 
use, stability, and vast ecosystem of applications and tools. 

**Install guide:**  
[Ubuntu27.04-KDE.txt](Ubuntu-27.04-KDE6.txt)

**Video:**  
[Video for UBUNTU 27.04 VIA YOUTUBE and WSL](https://www.youtube.com/watch?v=zS_EUWQ78KI)

<p align="center">
      <a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-27.04-KDE6.txt">
       <img width="1920" height="1080" alt="Ubuntu-27 04-KDE6" src="https://github.com/user-attachments/assets/a8274896-d3d7-47df-b0c6-b93f13ee0582" />
</p>

About KDE 6 Plasma for Ubuntu 27.04 - https://kde.org

KDE Plasma is a modern, feature-rich desktop environment
for Linux-based operating systems. Known for its sleek
design, customizable interface, and extensive set of
applications, it is also open source, devoid
of ads, and makes protecting your privacy and
personal data a priority.

---

# Ubuntu 27.04 and Mate Desktop

**Install guide:**  
[Guide for MATE dekstop via Ubunbtu 27.04](Ubuntu27.04-MATE.txt)

**Video:**  
Video for UBUNTU 27.04 MATE - [LOOK HERE - YOUTUBE](https://www.youtube.com/watch?v=3lUmjcDlluU).

<p align="center">
      <a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu27.04-MATE.txt">
      <img width="1920" height="1080" alt="Ubuntu27 04-MATE" src="https://github.com/user-attachments/assets/7a372e1e-8588-4638-9e0b-1a09b07ea1ff" />
</p>

About Mate desktop - https://ubuntu-mate.org/features

The traditional desktop is Mate. New to some, a classic to others. MATE is an intuitive attractive desktop using 
traditional metaphors. The legacy of GNOME 2 continues to be modern, lightweight and fast. It provides an intuitive
and attractive desktop environment using traditional  metaphors for Linux and other Unix-like operating systems.
According to the MATE team's manifesto, they aim to keep a traditional desktop look and feel, maintain an open development
model, have an open relationship with GNU/Linux distributions, and serve as a good alternative for lower-end
hardware. Mate Desktop is for All Linux USERS.

---

# Ubuntu 26.10 and KDE 6

About Ubuntu - Ubuntu today has many flavours and dozens of specialised 
derivatives. There are also special editions for servers, OpenStack
clouds, and connected devices. All editions share common
infrastructure and software, making Ubuntu a unique single
platform that scales from consumer electronics to the desktop
and up into the cloud for enterprise computing.

## KDE Plasma 6

**Install guide:**  
[Ubuntu26.10-KDE.txt](Ubuntu26.10-KDE.txt)

**Video:**  
[How to install KDE Plasma 6 on Ubuntu 26.10 via WSL](https://www.youtube.com/watch?v=mQXaubKRRRU)

<p align="center">
      <a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu26.10-KDE.txt">
       <img width="1920" height="1080" alt="Ubuntu 26.10 KDE Plasma 6" src="https://github.com/user-attachments/assets/b18ea4f0-434f-4627-a7aa-0beba166753c" />
</p>

About KDE 6 - https://kde.org

KDE Plasma is a modern, feature-rich desktop environment
for Linux-based operating systems. Known for its sleek
design, customizable interface, and extensive set of
applications, it is also open source, devoid
of ads, and makes protecting your privacy and
personal data a priority. The KDE Plasma Launcher lets
you quickly and easily launch applications, but it
can do much more -- convenient tasks like bookmarking
applications, searching for documents as you type, or
navigating to common places help you get straight
to the point. With a history of recently started programs
and opened files, you can return to where you left off.
It even remembers previously entered search terms so
you don't have to. Your Plasma desktop is very flexible and
can be configured just how you like it using the System Settings
app. Easily manage hardware, software, and workspaces all in
one place: Keyboard, Printer, Languages, Desktop Themes, Fonts, Networks.
Kde 6 Plasma and its applications to a built-in dark theme.

---

# Ubuntu 26.04 LTS AND KDE 6

About Ubuntu - We bring the spirit of Ubuntu
to the world of computers and software. The Ubuntu 
distribution represents the best of what the world’s software
community has shared with the world. Canonical is the
publisher of Ubuntu. Members of the Canonical team lead
aspects of Ubuntu such as the kernel, default desktop,
foundations, security, OpenStack, and Kubernetes.

## KDE Plasma 6 VIA UBUNTU 26.04

<p align="center">
      <a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu26.04-KDE.txt">
<img width="1920" height="1080" alt="Ubuntu26 04-KDE" src="https://github.com/user-attachments/assets/38347325-59df-407c-992f-e5f56f14251d" />
</p>

How to install KDE via Ubuntu26.04 https://github.com/vinberg88/ubuntu/blob/main/Ubuntu26.04-KDE.txt

How to install KDE via Ubuntu26.04 - video via YouTUBE https://www.youtube.com/watch?v=JRmqEL7EVF4

**Planned:** GNOME, KDE Plasma, XFCE and additional desktop environments using X11 and Wayland.

---

Each release of Ubuntu delivers the latest applications, libraries, and toolchains. 
Ubuntu is a primary platform for all major IDEs, game development tools, and AI/ML software. 
Ubuntu offers essential applications for web browsing, messaging, gaming, and content
creation, including Firefox, Chrome, Discord, Steam, and OBS Studio, supporting all
your daily computing needs.
<p align="center">
<a href="https://github.com/vinberg88">
<img width="692" height="172" alt="Ubuntu" src="https://github.com/user-attachments/assets/84ee9dc9-bc83-44ed-bd64-95f04f0a92b2" />
</p>

---

# Ubuntu 26.04 and Cinnamon

About Ubuntu - We bring the spirit of Ubuntu
to the world of computers and software. The Ubuntu 
distribution represents the best of what the world’s software
community has shared with the world. Canonical is the
publisher of Ubuntu. Members of the Canonical team lead
aspects of Ubuntu such as the kernel, default desktop,
foundations, security, OpenStack, and Kubernetes. Ubuntu 
today has many flavours and dozens of specialised derivatives.

<p align="center">
<a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-26.04-cinnamon.txt">
<img width="1920" height="1080" alt="Ubuntu-26 04-cinnamon" src="https://github.com/user-attachments/assets/d904ea20-88f2-42fa-a3e5-7874344aa8ed" />
</p>

## Cinnamon Desktop VIA UBUNTU 26.04

Community-driven, featuring Linux Mint’s Cinnamon 
Desktop with Ubuntu at the core, packed fast and full
of features, here is the most traditionally modern desktop
you will ever love. Cinnamon takes the more traditional
approach of a GNOME 2 and MATE-like desktop. Similar to
Windows 7, it is easy to transition from your Windows
system to Ubuntu Cinnamon, and even if you still prefer
to keep Windows on the side, you can always dual-boot
Windows and Ubuntu Cinnamon.

About Cinnamon Desktop - https://ubuntucinnamon.org

**Install guide:**  
[Ubuntu26.04 Cinnamon](Ubuntu-26.04-cinnamon.txt)


**Video:**  
[YouTUBE VIDEO FOR Cinnamon](https://www.youtube.com/watch?v=lZxRtC17xzk)

---

Canonical is the publisher of Ubuntu. Members of the Canonical
team lead aspects of Ubuntu such as the kernel, default desktop,
foundations, security, OpenStack, and Kubernetes. Ubuntu 
today has many flavours and dozens of specialised derivatives.

https://canonical.com

<p align="center">
<a href="https://github.com/vinberg88">
<img width="733" height="260" alt="Ubuntu-Pro" src="https://github.com/user-attachments/assets/b6697221-5375-42d1-817d-a1dc3f50067e" />
</p>

---

# Ubuntu 25.10

Ubuntu 25.10 is used for testing desktops environments. UBUNTU 25.10 brings more 
of everything you love about Ubuntu Desktop. More features and customisation
options, more performance and power efficiency and more ways to integrate
with your existing enterprise management tools.

## Ubuntu 25.10 via UKUI/KYLIN - WSL

<p align="center">
<a href="https://github.com/vinberg88/ubuntu/blob/main/UBUNTU-25.10-UKUI.txt">
<img width="1920" height="1080" alt="UBUNTU-25 10-UKUI" src="https://github.com/user-attachments/assets/97dd2aa3-aee5-4c2d-8812-fe176e11e9f1" />
</p>
  
## HOW TO INSTALL UKUI VIA UBUNTU 25.10 and Windows

How to install UKUI - https://github.com/vinberg88/ubuntu/blob/main/UBUNTU-25.10-UKUI.txt

How to install UKUI DESKTOP - MOVIE VIA YOUTUBE - https://www.youtube.com/watch?v=cy_jWZgNfks

UKUI DESKTOP is a beautiful Linux operating system optimized for Chinese users. Since its
creation in 2013, the Ubuntu Kylin open source operating system has released 20 versions, 
downloaded more than 32 million times, contributed millions of lines of code and over
7400 patches to the open source community, and has been accepted by international 
open source communities such as Linux, Debian, Ubuntu, OpenStack, and Ceph.
For now, we have hundreds of thousands of active users worldwide.

---

Ubuntu is one of the world's most popular Linux distributions. It is based on Debian
and developed by Canonical together with a large global open-source community.
Ubuntu was first released in 2004 with the goal of making Linux easier to 
install, use, and maintain. Today it is widely used on desktop computers, 
servers, cloud platforms, development environments, and Windows through WSL.
One of Ubuntu's biggest strengths is its large software ecosystem and excellent 
hardware and software support. Packages can be installed using APT, while
technologies such as Snap, Flatpak, Docker, and other container platforms
make it possible to run a huge variety of applications and development tools.

<p align="center">
<a href="https://github.com/vinberg88">
<img width="573" height="139" alt="pro" src="https://github.com/user-attachments/assets/56572a41-ad31-47fe-96b2-983388e3c75c" />
</p>

---

# Ubuntu 25.04 and GNOME - 2026

Ubuntu's large community, extensive documentation, predictable release cycle, and
wide software compatibility make it an excellent Linux distribution for beginners, 
developers, enthusiasts, and advanced users alike. Ubuntu normally receives
a new release every six months.

## GNOME Desktop for Ubuntu 25.04

**Install guide:**  
[Ubuntu25.04 GNOME](Ubuntu-25.04-GNOME.txt)

**Video:**  
Comming SONE...

<p align="center">
<a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-25.04-GNOME.txt">
<img width="1920" height="1080" alt="Ubuntu-25.04-GNOME" src="https://github.com/user-attachments/assets/a6f34362-5624-4414-bafd-cd24cbf92188" />
</p>

Every part of GNOME has been designed to make it simple 
and easy to use. The Activities Overview is a simple way 
to access all your basic tasks. A press of a button is
all it takes to view your open windows, launch applications, or 
check if you have new messages. Having everything in 
one convenient place means you don’t have to learn your way 
around a maze of different technologies. 

About Gnome desktop - https://www.gnome.org - 2026

---

Ubuntu Cinnamon Remix is an interesting project with a promising future, and
for existing fans of the Cinnamon Desktop who love Ubuntu,
this is probably a no-brainer. We recommend Ubuntu Cinnamon 
Remix to everyone who loves Ubuntu and wants to use the Cinnamon
desktop environment without having to install it on top of another Ubuntu flavor.

https://ubuntucinnamon.org

<p align="center">
<a href="https://github.com/vinberg88">
<img width="892" height="140" alt="Debian" src="https://github.com/user-attachments/assets/71892622-c00f-4ff9-87b2-7cf1050d00d6" />
</p>

---

# Ubuntu 24.04 LTS

Run your choice of Linux text editors, including vim, emacs, and nano.
Install applications, compilers and libraries from the Ubuntu 
repository, securely maintained by Canonical. Ubuntu is a
Linux distribution derived from Debian and composed mostly
of free and open-source software. Ubuntu is officially
released in multiple editions: Desktop, Server, and Core
for Internet of things devices and robots.

## Budgie Desktop for Ubuntu 24.04 LTS

**Install guide:**  
[Ubuntu24.04-BUDGIE.txt](Ubuntu24.04-BUDGIE.txt)

**Video:**  
[How to install Budgie on Ubuntu via WSL](https://www.youtube.com/watch?v=JtnlmX010mM)

<p align="center">
<a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu24.04-BUDGIE.txt">
<img width="1920" height="1080" alt="Ubuntu 24.04 Budgie Desktop" src="https://github.com/user-attachments/assets/033ad70c-eb64-496c-9957-37466923a06d" />
</p>

---

# Ubuntu 24.04 LTS - Pantheon for UBUNTU 24.04

Ubuntu 24.04 LTS (Noble Numbat) is a long-term support release from Canonical that
offers up to 12 years of security maintenance with Ubuntu Pro and introduces major
performance and security improvements. Released in April 2024, it remains a
primary stable release for desktop and enterprise environments.

## Elementary - Pantheon for UBUNTU 24.04

**How to install Pantheon - text** 
[Ubuntu-24.04-Pantheon.txt](Ubuntu-24.04-Pantheon.txt)

**Install video from Youtube:** 
[Elementary - Pantheon via Youtube](https://www.youtube.com/watch?v=gXKeX5Ykjj8)

<p align="center">
<a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-24.04-Pantheon.txt">
<img width="1920" height="1080" alt="Ubuntu- 24 04-Pantheon" src="https://github.com/user-attachments/assets/ee9051f3-88e3-43f1-8fef-59803957ae18" />
</p>

📚 About UKUI Desktop for UBUNTU 24.04 - https://ubuntukylin.com

UKUI DESKTOP is a beautiful Linux operating system optimized
for Chinese users. Since its creation in 2013, the Ubuntu Kylin
open source operating system has released 20 versions, 
downloaded more than 32 million times, contributed millions
of lines of code and over 7400 patches to the open source 
community, and has been accepted by international open source 
communities such as Linux, Debian, Ubuntu, OpenStack, and Ceph.
For now, we have hundreds of thousands of active users worldwide.

---

Each release of Ubuntu delivers the latest applications, libraries, and toolchains. 
Ubuntu is a primary platform for all major IDEs, game development tools, and AI/ML software. 
Ubuntu offers essential applications for web browsing, messaging, gaming, and content
creation, including Firefox, Chrome, Discord, Steam, and OBS Studio, supporting all
your daily computing needs.
<p align="center">
<a href="https://github.com/vinberg88">
<img width="530" height="205" alt="Ubuntu-AI" src="https://github.com/user-attachments/assets/d6a803bf-2960-463b-96cd-9e22990a7219" />
</p>

---

# Ubuntu 24.04 LTS - UKUI 

## UKUI DESKTOP VIA WSL FOR UBUNTU 24.04 LTS

**How to install Pantheon** 
[SETUP UBUNTU AND UKUI](UBUNTU-24.04-UKUI.txt)

**Install video from Youtube:**
[UKUI desktop via Youtube](https://www.youtube.com/watch?v=me_5z6B7AXc)

<p align="center">
<a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu-24.04-Pantheon.txt">
<img width="1920" height="1080" alt="UBUNTU 24.04 4UKUI" src="https://github.com/user-attachments/assets/a9b62299-2584-4bc9-9ba0-500ed10d58ab" />
</p>

Ubuntu 24.04 LTS brings more of everything you love about
Ubuntu Desktop. More features and customisation options, more
performance and power efficiency and more ways to integrate
with your existing enterprise management tools. 

---

# Ubuntu 24.04 LTS - GNOME

## GNOME DESKTOP VIA WSL FOR UBUNTU 24.04 LTS

**How to install Pantheon** 
[INSTALL UBUNTU VIA GNOME](UBUNTU-24.04-GNOME.txt)

**Install video from Youtube:** Comming SONE..
[UKUI desktop via Youtube](https://github.com/vinberg88)

Every part of GNOME has been designed to make it simple 
and easy to use. The Activities Overview is a simple way 
to access all your basic tasks. A press of a button is
all it takes to view your open windows, launch applications, or 
check if you have new messages.

<p align="center">
<a href="[https://github.com/vinberg88/ubuntu/blob/main/UBUNTU-24.04-GNOME.txt">
<img width="1920" height="1080" alt="UBUNTU-24 04-GNOME" src="https://github.com/user-attachments/assets/132ec032-1899-4986-bf48-0aa8db540b69" />
</p>

About Ubuntu 24.04 - WSL - https://ubuntu.com - 2026

Run your choice of Linux text editors, including vim, emacs, and nano.
Install applications, compilers and libraries from the Ubuntu 
repository, securely maintained by Canonical. Ubuntu is a
Linux distribution derived from Debian and composed mostly
of free and open-source software. Ubuntu is officially
released in multiple editions: Desktop, Server, and Core
for Internet of things devices and robots.

---

<p align="center">
<a href="https://github.com/vinberg88">
<img width="600" height="210" alt="nobel" src="https://github.com/user-attachments/assets/b289eb8d-3627-463d-977d-fc4cf6920f1a" />
</p>

---

# Ubuntu 22.04 LTS

Ubuntu 22.04 LTS Run your choice of Linux text editors, including vim, emacs,
and nano. Install applications, compilers and libraries from
the Ubuntu repository, securely maintained by Canonical. Ubuntu
is a Linux distribution derived from Debian and composed mostly
of free and open-source software.

## Deepin Desktop

**Install guide:**  
[Ubuntu22.04-Deepin.txt](Ubuntu22.04-Deepin.txt)

**Video:**  
[How to install Deepin Desktop on Ubuntu via WSL](https://www.youtube.com/watch?v=ecsessrf5ac)

<p align="center">
<a href="https://github.com/vinberg88/ubuntu/blob/main/Ubuntu22.04-Deepin.txt">
<img width="1920" height="1080" alt="Ubuntu 22.04 Deepin Desktop" src="https://github.com/user-attachments/assets/d06cdb05-717a-4e1b-b637-e27f9c1c7682" />
</p>

Deepin is a Remix flavor of system with Deepin Desktop
Environment. DEEPIN is a linux distribution based on
DEEPIN with the most beautiful desktop environment. Deepin
Remix is developed and maintained by the Deepin Community.
Deepin is a Remix of the Ubuntu system with Deepin Desktop 
Environment as the default desktop environment. It is
aIt aims to have a beautiful desktop experience with a modern
design featuring both Dock and Modern Design. Its initial
release is Deepin Remix 20.04 Focal Fossa based on Ubuntu
22.04 LTS and will be supported by the Deepin Team and the
community. Linux distribution based on Ubuntu with the most
Beautiful desktop environment. Deepin is a nice desktop. 

---

# Ubuntu and WSL — Technical Overview

Ubuntu is one of the world's most widely used open-source Linux distributions. Developed by Canonical together with a global community, Ubuntu is based on Debian and provides a stable, secure and versatile Linux platform for desktops, servers, development and cloud infrastructure.

Windows Subsystem for Linux makes it possible to run Ubuntu directly alongside Windows 11. WSL2 provides a real Linux kernel and strong integration with Windows, while WSLg adds support for Linux GUI applications and audio.

For full desktop environments, an external X server such as **X410** can also be used. This makes it possible to experiment with complete desktop sessions such as KDE Plasma, Deepin, Budgie and many others while still working from Windows.

This repository focuses on practical desktop experiments, tested installation methods and reproducible WSL configurations.

## Useful Links

<p align="center">
<a href="https://github.com/vinberg88">
<img width="900" height="299" alt="Ubuntu-Banner" src="https://github.com/user-attachments/assets/dc4f9c11-487e-4972-8012-150764813977" />
</p>
  
- [Ubuntu - WSL](https://vinberg88.github.io/)
- [Ubuntu on WSL](https://github.com/vinberg88/ubuntu/)
- [Microsoft WSL documentation](https://learn.microsoft.com/windows/wsl/)
- [More Linux / WSL projects by vinberg88](https://github.com/vinberg88)
- [Older WSL desktop project](https://github.com/vinberg88/opensuse)

---

<p align="center">
  Built and tested by <strong>Mattias Vinberg</strong> · Stockholm, Sweden<br>
  Ubuntu · Windows 11 · WSL · Linux Desktops https://github.com/vinberg88
</p>

<p align="center">
Tools that i use for Ubuntu WSL

- [Raft WSL](https://apps.microsoft.com/detail/9msmjqd017x7?hl=en-US&gl=US)
- [X410 - X Server](https://apps.microsoft.com/detail/9pm8lp83g3l3?hl=en-US&gl=US)
- [WSL UI free tool for WSL](https://apps.microsoft.com/detail/9p8548knj2m9?hl=sv-SE&gl=SE) 
</p>

<p align="center">
<a href="https://apps.microsoft.com/detail/9p8548knj2m9?hl=sv-SE&gl=SE">
<img width="1920" height="1200" alt="wslui2" src="https://github.com/user-attachments/assets/0bf31ab1-bbbd-4a4c-8e3c-b6527199d54d" />
</p>

---

<p align="center">
  <a href="https://github.com/vinberg88">
<img width="695" height="210" alt="ubuntu-2026" src="https://github.com/user-attachments/assets/6ff003aa-9c1e-4d22-899b-6f62fe6fedf7" />
    </p>
