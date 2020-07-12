# Welcome to the Official atomeOS Documentation

This documentation has been subsequently modified from Ubuntu's and Debian's documentation to fit for the purpose.
```
Copyright © 2004 – 2018 the Debian Installer team.

Copyright © 2004, 2005, 2006, 2007, 2008, 2009, 2010, 2015, 2018 Canonical Ltd.
```

Kernel documentation and the information revolving around it are provided by Swattle.

```
Copyright © 2020 Swattle Inc. All rights reserved.
```

This manual is free software; you may redistribute it and/or modify it under the terms of the GNU General Public License. Please refer to the license in [Appendix E, GNU General Public License](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-E.-GNU-General-Public-License#appendix-e-gnu-general-public-license).

We are delighted that you have decided to try _atomeOS_, and are sure that you will find that _atomeOS_'s GNU/Linux distribution is unique. _atomeOS_ brings together high-quality free software from around the world, integrating it into a coherent whole. We believe that you will find that the result is truly more than the sum of the parts.

We understand that many of you want to use _atomeOS_ without reading this manual, and the _atomeOS_ is designed to make this possible. If you don't have time to read the whole documentation right now but want need help with installation, we recommend that you read the Installation Howto, which will walk you through the basic installation process, and links to the manual for more advanced topics or for when things go wrong. The Installation Howto can be found in [Appendix A, Installation Howto](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-A.-Installation-Howto).

With that said, we hope that you have the time to read most of this manual, and doing so will lead to a more informed and likely more successful experience.

## Abstract

This document contains instructions for the _atomeOS_ 1.0 LTS system (codename “Bionic Beaver”) that is a derivative of the Ubuntu 18.04 LTS system (codename “Bionic Beaver”), for the 64-bit PC architecture. It also contains pointers to more information and information on how to make the most of your new _atomeOS_ system.

## Table of contents

### 0. atomeOS Compared to Other OSs
* [atomeOS vs Windows](https://github.com/swattle/atomeOS-documentation/wiki/atomeOS-Compared-to-Other-OSs:-atomeOS-vs-Windows)
* [atomeOS vs Ubuntu vs Lubuntu](https://github.com/swattle/atomeOS-documentation/wiki/atomeOS-Compared-to-Other-OSs:-atomeOS-vs-Ubuntu-vs-Lubuntu)
* [atomeOS vs macOS](https://github.com/swattle/atomeOS-documentation/wiki/atomeOS-Compared-to-Other-OSs:-atomeOS-vs-macOS)
* [atomeOS vs Android](https://github.com/swattle/atomeOS-documentation/wiki/atomeOS-Compared-to-Other-OSs:-atomeOS-vs-Android)

### 1. Welcome to atomeOS
* [1.1. What is atomeOS?](https://github.com/swattle/atomeOS-documentation/wiki/1.1.-What-is-atomeOS%3F)
* [1.2. What is Debian?](https://github.com/swattle/atomeOS-documentation/wiki/1.2.-What-is-Debian%3F)
  * [1.2.1. atomeOS and Debian](https://github.com/swattle/atomeOS-documentation/wiki/1.2.-What-is-Debian%3F#121-atomeos-and-debian)
    * [1.2.1.1. Package selection](https://github.com/swattle/atomeOS-documentation/wiki/1.2.-What-is-Debian%3F#1211-package-selection)
    * [1.2.1.2. Releases](https://github.com/swattle/atomeOS-documentation/wiki/1.2.-What-is-Debian%3F#1212-releases)
    * [1.2.1.3. Freedom and Philosophy](https://github.com/swattle/atomeOS-documentation/wiki/1.2.-What-is-Debian%3F#1213-freedom-and-philosophy)
    * [1.2.1.4. atomeOS and other Debian derivatives](https://github.com/swattle/atomeOS-documentation/wiki/1.2.-What-is-Debian%3F#1214-atomeos-and-other-debian-derivatives)
* [1.3. What is GNU/Linux?](https://github.com/swattle/atomeOS-documentation/wiki/1.3.-What-is-GNU-Linux%3F)
* [1.4. Getting atomeOS](https://github.com/swattle/atomeOS-documentation/wiki/1.4.-Getting-atomeOS)
* [1.5. Getting the Newest Version of This Document](https://github.com/swattle/atomeOS-documentation/wiki/1.5.-Getting-the-Newest-Version-of-This-Document)
* [1.6. Organization of This Document](https://github.com/swattle/atomeOS-documentation/wiki/1.6.-Organization-of-This-Document)
* [1.7. Your Documentation Help is Welcome](https://github.com/swattle/atomeOS-documentation/wiki/1.7.-Your-Documentation-Help-is-Welcome)
* [1.8. About Copyrights and Software Licenses](https://github.com/swattle/atomeOS-documentation/wiki/1.8.-About-Copyrights-and-Software-Licenses)

### 2. System Requirements
* [2.1. Supported Hardware](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware)
  * [2.1.1. Supported Architectures](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#211-supported-architectures)
  * [2.1.2. CPU Support](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#212-cpu-support)
  * [2.1.3. Laptops](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#213-laptops)
  * [2.1.4. Multiple Processors](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#214-multiple-processors)
  * [2.1.5. Graphics Hardware Support](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#215-graphics-hardware-support)
  * [2.1.6. Network Connectivity Hardware](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#216-network-connectivity-hardware)
    * [2.1.6.1. Wireless Network Cards](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#2161-wireless-network-cards)
  * [2.1.7. Braille Displays](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#217-braille-displays)
  * [2.1.8. Hardware Speech Synthesis](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#218-hardware-speech-synthesis)
  * [2.1.9. Peripherals and Other Hardware](https://github.com/swattle/atomeOS-documentation/wiki/2.1.-Supported-Hardware#219-peripherals-and-other-hardware)
* [2.2. Devices Requiring Firmware](https://github.com/swattle/atomeOS-documentation/wiki/2.2.-Devices-Requiring-Firmware)
* [2.3. Purchasing Hardware Specifically for GNU/Linux](https://github.com/swattle/atomeOS-documentation/wiki/2.3.-Purchasing-Hardware-Specifically-for-GNU-Linux)
  * [2.3.1. Avoid Proprietary or Closed Hardware](https://github.com/swattle/atomeOS-documentation/wiki/2.3.-Purchasing-Hardware-Specifically-for-GNU-Linux#231-avoid-proprietary-or-closed-hardware)
* [2.4. Installation Media](https://github.com/swattle/atomeOS-documentation/wiki/2.4.-Installation-Media)
  * [2.4.1. CD-ROM/DVD-ROM/BD-ROM](https://github.com/swattle/atomeOS-documentation/wiki/2.4.-Installation-Media#241-cd-romdvd-rombd-rom)
  * [2.4.2. USB Memory Stick](https://github.com/swattle/atomeOS-documentation/wiki/2.4.-Installation-Media#242-usb-memory-stick)
  * [2.4.3. Network](https://github.com/swattle/atomeOS-documentation/wiki/2.4.-Installation-Media#243-network)
  * [2.4.4. Hard Disk](https://github.com/swattle/atomeOS-documentation/wiki/2.4.-Installation-Media#244-hard-disk)
  * [2.4.5. Unix or GNU system](https://github.com/swattle/atomeOS-documentation/wiki/2.4.-Installation-Media#245-unix-or-gnu-system)
  * [2.4.6. Supported Storage Systems](https://github.com/swattle/atomeOS-documentation/wiki/2.4.-Installation-Media#246-supported-storage-systems)
* [2.5. Memory and Disk Space Requirements](https://github.com/swattle/atomeOS-documentation/wiki/2.5.-Memory-and-Disk-Space-Requirements)

### 3. Installing
* [3.1 Installing and Booting atomeOS](https://github.com/swattle/atomeOS-documentation/wiki/3.1-Installing-and-Booting-atomeOS)

### 4. Next Steps and Where to Go From Here
* [4.1. Shutting down the system](https://github.com/swattle/atomeOS-documentation/wiki/4.1.-Shutting-down-the-system)
* [4.2. If You Are New to Unix](https://github.com/swattle/atomeOS-documentation/wiki/4.2.-If-You-Are-New-to-Unix)
* [4.3. Orienting Yourself to atomeOS](https://github.com/swattle/atomeOS-documentation/wiki/4.3.-Orienting-Yourself-to-atomeOS)
  * [4.3.1. atomeOS Packaging System](https://github.com/swattle/atomeOS-documentation/wiki/4.3.-Orienting-Yourself-to-atomeOS#431-atomeos-packaging-system)
  * [4.3.2. Additional Software Available for atomeOS](https://github.com/swattle/atomeOS-documentation/wiki/4.3.-Orienting-Yourself-to-atomeOS#432-additional-software-available-for-atomeos)
  * [4.3.3. Application Version Management](https://github.com/swattle/atomeOS-documentation/wiki/4.3.-Orienting-Yourself-to-atomeOS#433-application-version-management)
  * [4.3.4. Cron Job Management](https://github.com/swattle/atomeOS-documentation/wiki/4.3.-Orienting-Yourself-to-atomeOS#434-cron-job-management)
* [4.4. Further Reading and Information](https://github.com/swattle/atomeOS-documentation/wiki/4.4.-Further-Reading-and-Information)
* [4.5. Setting Up Your System To Use E-Mail](https://github.com/swattle/atomeOS-documentation/wiki/4.5.-Setting-Up-Your-System-To-Use-E-Mail)
  * [4.5.1. Default E-Mail Configuration](https://github.com/swattle/atomeOS-documentation/wiki/4.5.-Setting-Up-Your-System-To-Use-E-Mail#451-default-e-mail-configuration)
  * [4.5.2. Sending E-Mails Outside The System](https://github.com/swattle/atomeOS-documentation/wiki/4.5.-Setting-Up-Your-System-To-Use-E-Mail#452-sending-e-mails-outside-the-system)
  * [4.5.3. Configuring the Exim4 Mail Transport Agent](https://github.com/swattle/atomeOS-documentation/wiki/4.5.-Setting-Up-Your-System-To-Use-E-Mail#453-configuring-the-exim4-mail-transport-agent)
* [4.6. Compiling a New Kernel](https://github.com/swattle/atomeOS-documentation/wiki/4.6.-Compiling-a-New-Kernel)
  * [4.6.1. Kernel Image Management](https://github.com/swattle/atomeOS-documentation/wiki/4.6.-Compiling-a-New-Kernel#461-kernel-image-management)
* [4.7. Recovering a Broken System](https://github.com/swattle/atomeOS-documentation/wiki/4.7.-Recovering-a-Broken-System)

### A. Installation Howto
* [A.1. Booting the installer](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-A.-Installation-Howto#a1-booting-the-installer)
  * [A.1.1. Booting from CDROM](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-A.-Installation-Howto#a11-booting-from-cdrom)
  * [A.1.2. USB memory stick](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-A.-Installation-Howto#a12-usb-memory-stick)
  * [A.1.3. Booting from network](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-A.-Installation-Howto#a13-booting-from-network)
* [A.2. Installation](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-A.-Installation-Howto#a2-installation)
* [A.3. And finally…](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-A.-Installation-Howto#a3-and-finally)

### B. Partitioning for atomeOS
* [B.1. Deciding on atomeOS Partitions and Sizes](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-B.-Partitioning-for-atomeOS#b1-deciding-on-atomeos-partitions-and-sizes)
* [B.2. The Directory Tree](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-B.-Partitioning-for-atomeOS#b2-the-directory-tree)
* [B.3. Recommended Partitioning Scheme](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-B.-Partitioning-for-atomeOS#b3-recommended-partitioning-scheme)
* [B.4. Device Names in Linux](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-B.-Partitioning-for-atomeOS#b4-device-names-in-linux)
* [B.5. atomeOS Partitioning Programs](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-B.-Partitioning-for-atomeOS#b5-atomeos-partitioning-programs)
  * [B.5.1. Partitioning for 64-bit PC](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-B.-Partitioning-for-atomeOS#b51-partitioning-for-64-bit-pc)

### C. Random Bits
* [C.1. Linux Devices](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-C.-Random-Bits#c1-linux-devices)
  * [C.1.1. Setting Up Your Mouse](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-C.-Random-Bits#c11-setting-up-your-mouse)
* [C.2. Disk Space Needed for Tasks](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-C.-Random-Bits#c2-disk-space-needed-for-tasks)
* [C.3. Disk Space Needed](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-C.-Random-Bits#c3-disk-space-needed)

### D. Administrivia
* [D.1. About This Document](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-D.-Administrivia#d1-about-this-document)
* [D.2. Contributing to This Document](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-D.-Administrivia#d2-contributing-to-this-document)
* [D.3. Major Contributions](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-D.-Administrivia#d3-major-contributions)
* [D.4. Trademark Acknowledgement](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-D.-Administrivia#d4-trademark-acknowledgement)

### E. GNU General Public License
* [E. GNU General Public License](https://github.com/swattle/atomeOS-documentation/wiki/Appendix-E.-GNU-General-Public-License#appendix-e-gnu-general-public-license)