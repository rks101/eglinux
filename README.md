# eglinux 
<!--[muscot](https://commons.wikimedia.org/wiki/File:Tux.png)-->
eglinux, pronounced as “easy Linux”, compiles and presents helpful Linux commands and pointers for beginners and intermediate users. Efforts have been made to keep the commands and utilities as generic as possible, making them suitable for most Linux distributions or flavours.   

*Disclaimer*: The output shown below for commands or utilities is provided for educational and illustrative purposes only. You may not find exactly the same details or output in your lab, office, or campus (loc). Minor differences are therefore expected.   

*Feedback*: If this page helps you understand Linux and gain hands-on experience, please cite or reference this page. Additionally, please share your suggestions on how I can improve the page in terms of coverage, clarity, and utility.   

Linux powers many servers and large application deployments worldwide. Knowing how to navigate, search, get help, and troubleshoot on Linux is essential for any application developer, sysadmin, or defender. In the age of generative AI, do not believe me, do not believe ChatGPT or other tools. Let's observe the system. Keep your curiosity alive, keep the spirit of inquiry alive, and develop the urge to challenge the answers.     

**Come, let's make penguins happy! 🐧 :)** 

* [eglinux](#eglinux)
  * Part-1
      * [Why Linux](#why-linux)
      * [`ls -lrt`](#ls--lrt)
      * [OS_releases](#os-releases)
      * [Getting help on-the-system](#getting-help-on-the-system)
      * [Know processors](#know-processors)
      * [Know memory](#know-memory)
      * [GB or GiB](#gb-or-gib)
      * [List hardware](#list-hardware)
      * [Environment variables](#environment-variables)
      * [PATH](#path)
      * [Navigating directories](#navigating-directories) 
      * [Locating binaries](#locating-binaries)
      * [Command completion](#command-completion)
      * [Command history](#command-history)
      * [Know File System](#know-file-system)
      * [Mount points](#mount-points)
      * [Disk Usage](#disk-usage)
      * [User account management](#user-account-management) 
      * [The One with File Permissions](#the-one-with-file-permissions) 
      * [`su` and `sudo`](#su-and-sudo) 
      * [Package Manager](#package-manager) 
      * [Simple web server](#simple-web-server)
      * [Remote login using `ssh`](#remote-login-using-ssh)
      * [Transfer files using Secure Copy `scp`](#transfer-files-using-secure-copy-scp)
      * [Get files using `wget`](#get-files-using-wget)
  * Part-2
      * [Processes](#processes)
      * [Process Memory Layout using `proc`](#process-memory-layout)
      * [Process creation](#process-creation)
      * [Process termination](#process-termination)
      * [Operators on commands](#operators-on-commands)
      * [Scheduling jobs](#scheduling-jobs)
      * [`getent`](#getent)
      * [vi editor](#vi-editor)
      * [Input Output redirection](#input-output-redirection)
      * [View file content](#view-file-content) 
      * [`xargs`](#xargs)
      * [File archival and compression](#file-archival-and-compression)
      * [Git](#git) 
      * [Shell Scripting](#shell-scripting)
      * [regex](#regex)
      * [`xdg-open`](#xdg-open)
      * [File conversion](#file-conversion)
      * [Debugging and Troubleshooting](#debugging-and-troubleshooting)
  * Part-3
      * [Windowing System for GUI](#windowing-system-for-gui) 
      * [Systemd versus init based Systems](#systemd-versus-init-based-systems)
      * [`timedatectl`](#timedatectl)
      * [Monitoring Performance](#monitoring-performance)
      * [Managing server logs](#managing-server-logs)
      * [Audit System Logs](#audit-system-logs) 
      * [Installed packages](#installed-packages)
      * [Remove old Linux kernel images](#remove-old-linux-kernel-images)
      * [Free space on Ubuntu system](#free-space-on-ubuntu-system)
      * [The One with mysql admin password](#the-one-with-mysql-admin-password)
  * Part-4
      * [Linux toolchain](#linux-toolchain) 
      * [Linux for Networking](#linux-for-networking)
      * [Linux for Security](#linux-for-security)
      * [HTTPS and Certificates](#https-and-certificates)
      * [Software archives and signing](#software-archives-and-signing)
      * [The Architecture of Open Source Applications](#The-Architecture-of-Open-Source-Applications)
      * [Linux Kernel](#linux-kernel)
      * [Virtualization](#virtualization)
      * [Online Resources](#online-resources)
  * Part-5 Misc
      * [The One with UNIX or Linux History](#the-one-with-unix-or-linux-history)
      * [The One with Linus](#the-one-with-linus)
      * [D-Windows](#d-windows)
  * Part-6 Projects
      * [Course and Projects](#course-and-projects)
      * [Reproducible Research Projects](#Reproducible-Research-Projects)



PART-1

## Why Linux    

For completeness, and especially in the context of computing in 2026, let us consider why Linux is worth learning and studying.    

1. **Linux is open source and freely available.** Linux is an open-source operating-system ecosystem built around the Linux kernel. The kernel source code is publicly available at [kernel.org](https://kernel.org/), and users have the freedom to study it, modify it, and redistribute modified versions under its license. The Linux kernel was first released in August 1991 by Linus Torvalds. Hobbyists, enthusiasts, and community developers have adopted it widely. 
2. **Linux makes the underlying concepts visible.** Linux provides an excellent environment for understanding operating-system concepts at multiple levels—from processes, memory management, filesystems, and networking to system calls, device drivers, and the kernel itself. It allows you not only to learn these concepts, but also to examine how they are implemented and, when appropriate, build and modify working systems. 
3. **Linux provides an unusually open environment for OS development.** Development of the Linux kernel is not controlled by a single vendor whose primary objective is to maximize the profits of a proprietary operating-system product. Its development involves individuals, communities, universities, and companies, with the source code and development process publicly accessible. A regularly maintained kernel is released after every 9-10 weeks. 
4. **Linux helps develop systematic troubleshooting skills**. Working with Linux teaches you to approach problems methodically: observe the symptoms (on-screen messages, behaviour), understand the system, identify possible causes, gather evidence, compare multiple scenarios, test hypotheses, isolate the source of the problem, and verify the solution. These skills go far beyond Linux; they are useful in research, experimentation, software development, engineering, and virtually any technical environment where complex systems must be made to work reliably.  
5. **Linux dominates high-performance computing.** Linux distributions power the overwhelming majority of systems listed in the [TOP500](https://en.wikipedia.org/wiki/TOP500) ranking of the world's most powerful supercomputers. This makes Linux particularly relevant for understanding modern high-performance and scientific computing. 
6. **Linux is important for digital sovereignty and infrastructure.** Governments and public-sector organizations in various countries have adopted or explored Linux and other open-source technologies to reduce dependence on proprietary vendors, control licensing costs, increase technological autonomy, and strengthen their ability to manage critical software infrastructure.  
 
If you want to understand operating systems deeply, why would you not study one of the most important open operating-system kernels in use today?    

---- 

## ls -lrt

Every time you open a terminal (an application or using a shortcut Ctrl+Alt+t) and use a shell through a command line interpreter (CLI) in Linux, one of the first commands to try is `ls` to list files and directories in long format (-l), in reverse order (-r), sorted by (-t) modification time. Do compare this output with various other outputs from the `ls` options. Also, this command helps to see permissions and while files were modified recently.    
```
ls -lrt
```

To list hidden files: use `ls -alrt`   

Q. Do you notice colors in the output of ls? What are all these colors?   
A. For now, try this out using dircolors and check the colors used for the conventions and extensions of files.   
```
$ dircolors --print-ls-colors
```

Q. Why do you recommend `ls -lrt` over `ls`?    
A. This command can reveal a lot about recently modified files. Remember what we discussed about the Linux command.     
> Command has got a name, options, and arguments!

We can get a list of the most recently modified files or directories, inside a directory, using command `ls -lrt <dir>`   

Q. How can we list out only directories inside the ~/Downloads directory, one on each line?    
A. Use -d for directories and -1 for listing one per line. Trailing /*/ is required.   
```
ls -d -1 ~/Downloads/*/ 
```

----

## OS releases

There are several Linux distributions available. This page uses Debian-based Ubuntu operating system for examples.    

Q. What are the major and minor release numbers of the OS, and is there a codename associated with the release?   
A. Check using `lsb_release -a`, `cat /etc/os-release`, and `distro-info -af`   

```
$ lsb_release -a  
Distributor ID:	Ubuntu
Description:	Ubuntu 26.04.1 LTS
Release:	26.04
Codename:	resolute
```
Note: LSB is Linux Standard Base. For those interested in more detail, you can refer to [what is LSB](https://wiki.linuxfoundation.org/lsb/start) and [LSB Specs](https://refspecs.linuxfoundation.org/lsb.shtml). To maintain the flow, continue reading.   

TIMTOWTDI (There Is More Than One Way To Do It): You can use /etc/os-release 
```
$ cat /etc/os-release 
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04.1 LTS (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=resolute
LOGO=ubuntu-logo
```

Previous Ubuntu distributions' information:   

Fun fact: [After October 2004 release of Ubuntu, back in 2005, 2006, Canonical Inc. (Mark Shuttleworth) used to ship Ubuntu CDs ([installable CD and live CD](https://github.com/rks101/eglinux/blob/main/docs/shipit_ubuntu_cd2.png)), free of cost, even to remote places in India, using a portal shipit.ubuntu.com and a tagline "[linux for human beings](https://github.com/rks101/eglinux/blob/main/docs/shipit_ubuntu_cd1.png)". RedHat and Fedora distributions were popular too around the same time, dual booted from Win XP days. In those days, technical books and magazines used to share OS CDs free of cost, internet was mostly 56 kbps dial-up till 2003, chargeable @15 to 25/- per hour in India, USB drives of even 256 MB were a rarity, mobile phone was not common until 2005, personal laptops became affordable around 2007 and later.]    

Old releases of Ubuntu are indexed at [old-releases.ubuntu.com/releases](https://old-releases.ubuntu.com/releases/)   
```
$ distro-info -af
Ubuntu 4.10 "Warty Warthog"       <== October 2004 release 
Ubuntu 5.04 "Hoary Hedgehog"
Ubuntu 5.10 "Breezy Badger"
Ubuntu 6.06 LTS "Dapper Drake"    <== First desktop LTS (and only one without April) 
Ubuntu 6.10 "Edgy Eft"
Ubuntu 7.04 "Feisty Fawn"
Ubuntu 7.10 "Gutsy Gibbon"
Ubuntu 8.04 LTS "Hardy Heron"      <== 
Ubuntu 8.10 "Intrepid Ibex"
Ubuntu 9.04 "Jaunty Jackalope"
Ubuntu 9.10 "Karmic Koala"
Ubuntu 10.04 LTS "Lucid Lynx"       <== 
Ubuntu 10.10 "Maverick Meerkat"
Ubuntu 11.04 "Natty Narwhal"
Ubuntu 11.10 "Oneiric Ocelot"
Ubuntu 12.04 LTS "Precise Pangolin"  <== solid, first LTS release with 5 years support  
Ubuntu 12.10 "Quantal Quetzal"
Ubuntu 13.04 "Raring Ringtail"
Ubuntu 13.10 "Saucy Salamander"
Ubuntu 14.04 LTS "Trusty Tahr"       <== 
Ubuntu 14.10 "Utopic Unicorn"
Ubuntu 15.04 "Vivid Vervet"
Ubuntu 15.10 "Wily Werewolf"
Ubuntu 16.04 LTS "Xenial Xerus"      <== solid LTS release 
Ubuntu 16.10 "Yakkety Yak"
Ubuntu 17.04 "Zesty Zapus"
Ubuntu 17.10 "Artful Aardvark"
Ubuntu 18.04 LTS "Bionic Beaver"     <== solid LTS release  
Ubuntu 18.10 "Cosmic Cuttlefish"
Ubuntu 19.04 "Disco Dingo"
Ubuntu 19.10 "Eoan Ermine"
Ubuntu 20.04 LTS "Focal Fossa"       <==
Ubuntu 20.10 "Groovy Gorilla"
Ubuntu 21.04 "Hirsute Hippo"
Ubuntu 21.10 "Impish Indri"
Ubuntu 22.04 LTS "Jammy Jellyfish"   <== 
Ubuntu 22.10 "Kinetic Kudu"
Ubuntu 23.04 "Lunar Lobster"
Ubuntu 23.10 "Mantic Minotaur"
Ubuntu 24.04 LTS "Noble Numbat"      <== 
Ubuntu 24.10 "Oracular Oriole"
Ubuntu 25.04 "Plucky Puffin"
Ubuntu 25.10 "Questing Quokka"
Ubuntu 26.04 LTS "Resolute Raccoon"  <== 
```

[Ubuntu release cycle](https://ubuntu.com/about/release-cycle) - Each April release in even years is LTS (e.g., 18.04, 20.04, 24.04), and supported for 5 to 10 years or more. Production-grade applications should be hosted on LTS releases.     

Check out [Ubuntu releases](https://www.releases.ubuntu.com/) and [Ubuntu Version History](https://en.wikipedia.org/wiki/Ubuntu_version_history)    

Q. What is my system kernel name, nodename, kernel release, version?   
A. Ask `uname` (Unix Name) for kernel name, nodename, kernel version, target machine processor type (x86_64), hardware platform type (x86_64), etc. It does not give Linux distribution name.    
```
$ uname -a  
Linux eg 7.0.0-31-generic #31-Ubuntu SMP PREEMPT_DYNAMIC Sat Aug  1 04:26:38 UTC 2026 x86_64 GNU/Linux
```

A **computer system** provides four fundamental resources:    

- **Compute** — processors/CPU cores for executing instructions 
- **Memory** — working memory (RAM) for storing programs and data while they are being used 
- **Network** — connectivity and network interfaces for communication 
- **Persistent storage** — non-volatile storage for storing programs and data retention     

In modern computing environments, these resources can be abstracted, shared, allocated, and virtualized. Instead of being directly associated with a particular physical machine, compute, memory, network interfaces, and persistent storage may be provided as virtual resources allocated from a larger pool of physical resources.    

When you use a physical laptop, desktop, or server, much of the underlying hardware is directly present in the machine. In contrast, when you use a virtual machine (VM), cloud server, containerized environment (LXC, Docker), or many modern online services, the compute, memory, networking, and storage available to you may be virtualized or dynamically allocated from resources shared by multiple users or systems.    

A computer system needs an **Operating System (OS)** — a large and complex piece of system software that manages interactions between users, applications, and the underlying hardware. The OS acts as an intermediary between the user and the system hardware, whether it is a laptop, desktop, server, mobile phone, tablet, e-reader, music player, or digital assistant. 

Major operating systems include:     
- Desktop/laptop: Linux, Mac OS, Windows   
- Server: Linux, Unix systems (AIX, HP-UX, Solaris), Windows Server   
- Mobile phone/tablet: Android, iOS 
- Other devices (TV, digital assistants): ChromeOS, webOS, embedded/real-time operating systems

An Operating System can be viewed from two important perspectives: the **kernel**, which forms the core of the OS and manages system resources and hardware, and the **shell**, which provides an interface through which users can interact with the OS. The shell is a program interpreting commands continuously. A Command-Line Interface (CLI) or a Graphical User Interface (GUI) are interface paradigms. On a laptop or desktop with GUI, a terminal emulator provides the environment in which a shell such as Bash, Zsh, or PowerShell can run.    

So, when you use a terminal application, a simplified view of command-line interaction is:    

**User → Terminal → Shell → Programs or Built-ins → Libraries or System Calls → Kernel → Hardware**    

The kernel works largely behind the scenes, while the shell provides convenient means for users to request operations from the OS.    

With or without virtualization, the following conceptual chain is interesting:    

**Physical resources → OS → Abstractions → Applications/Users**      

And then virtualization gives you another layer:    

**Physical resources → Virtualization layer → Virtual resources → OS → Applications/Users**    

That distinction is quite powerful pedagogically because we can then understand why an OS can present a **process, virtual memory, file, socket, and virtual CPU** even though none of these necessarily corresponds directly to one physical hardware object.    

**Hypervisor**: A hypervisor is software that creates and runs Virtual Machines (VMs) on a physical computer or server. It enables multiple guest operating systems to run simultaneously on a single host machine by allocating and managing hardware resources such as compute, memory, network interfaces, and persistent storage. There are two main types of hypervisors: bare-metal and hosted hypervisors. A bare-metal hypervisor runs directly on the host machine, such as VMware ESXi, Microsoft Hyper-V, and Xen. A hosted hypervisor runs as an application within a host operating system, such as VMware Workstation and Oracle VirtualBox.    

Note on ESXi: ESXi uses its own VMkernel. The development environment of the VMkernel and ESXi software is Linux - in other words, a Linux system and the GNU C Compiler/GCC is used to compile the VMkernel. It also makes use of some of the Linux kernel include files to implement the Linux compatible driver interface. However, [ESXi is not a Linux system](https://www.v-front.de/2013/08/a-myth-busted-and-faq-esxi-is-not-based.html).     

More on these topics in next sections. Continue reading to maintain the flow.   

----

## Getting help on-the-system 

What do I do if I do not know commands or their options and arguments?   
- Remember: Command has got a name, options, and/or arguments.   
- There are plain-text on-screen manuals about Linux built-ins and commands.   
- There is a **man** I know who can help, and he tells us from the most reliable sources.   
- These on-screen manuals or man pages are one of the closest forms of context-sensitive help available on the system.   
- (While I am not around,) Always ask **man**, using man followed by command, built-in, or keyword:  
```
man man
man ls 
man lsb_release 
man uname 
man touch 
man timedatectl 
man execve 
man service 
man find 
man grep 
man info 
man 7 glob     <== using man page section, there are 9 of them   
```

Okay, try one of the coolest commands on bash script built-ins:   
```
man [ 
```
[Advanced]: ls -lrt /usr/bin/[ output will confirm that it is a binary executable file.    
The source is located in the coreutils package, specifically in src/lbracket.c and src/test.c    

About man page sections, the text below is verbatim copied from the man page of man command:    
```
DESCRIPTION
       man  is  the system's manual pager.  Each page argument given to man is
       normally the name of a program, utility or function.  The  manual  page
       associated with each of these arguments is then found and displayed.  A
       section,  if  provided, will direct man to look only in that section of
       the manual.  The default action is to search in all  of  the  available
       sections following a pre-defined order (see DEFAULTS), and to show only
       the first page found, even if page exists in several sections.

       The table below shows the section numbers of the manual followed by the
       types of pages they contain.

       1   Executable programs or shell commands
       2   System calls (functions provided by the kernel)
       3   Library calls (functions within program libraries)
       4   Special files (usually found in /dev)
       5   File formats and conventions, e.g. /etc/passwd
       6   Games
       7   Miscellaneous  (including  macro  packages  and  conventions), e.g.
           man(7), groff(7), man-pages(7)
       8   System administration commands (usually only for root)
       9   Kernel routines [Non standard]

       A manual page consists of several sections.

       Conventional section names include NAME, SYNOPSIS,  CONFIGURATION,  DE‐
       SCRIPTION,  OPTIONS,  EXIT STATUS,  RETURN VALUE,  ERRORS, ENVIRONMENT,
       FILES,  VERSIONS,  STANDARDS,  NOTES,  BUGS,  EXAMPLE,   AUTHORS,   and
       SEE ALSO.
```

Now, check these two commands about man and apropos, to see what you notice :)    
```
man -k man     <== 700+ entries, It's man ki baat :)    
apropos man 
```

Also, you should explore **info** pages. Info pages are another trove of information about the Linux system. An example of permissions is given in the "The One with File Permissions" section.    
```
$ info
```
Next, locate a section. A chapter-wise menu will open; read through it. After a few pages, you will surely remember how to locate pages and help.   

Very handy keystrokes:   
H - Help (it's a toggle; to close the pop-up menu as well)    
TAB - next hyperlink    
RET (Enter) - go to a node/page    
u - one level up    
t - top of the current menu    
d - main menu for info    
p - previous node/page in navigation    
n - next node/page in navigation   
Up/Down keys, Pg Up/Down keys, Pg Scroll work.    

You must try these:    
```
info coreutils 
info find 
info date
info numfmt 
info         <== Locate page * File Permissions: 	
```

Apart from, man and info pages, you can see command specific help using -h or --help with several commands. At times, typing a command without any options or arguments, gives usage or help of command. Option -v is associated with verbosity (more details) of the output for several commands. Try the bellow commands.    

```
apt
dpkg --help 
bash --help 
```

----

## Know processors

Q. How many processors does the system have?    
A. To know processor details and processor flags, use cpuinfo or lscpu:   
```
cat /proc/cpuinfo  
cat /proc/cpuinfo | grep -i "processor"            <== filter lines containing text "processor" 
cat /proc/cpuinfo | grep -i "processor" | wc -l    <== count lines containing text "processor" 
```
If you get eight entries with processors numbered from 0 to 7, this suggests there are eight logical cores.  

[Advanced]:    
Q. Could you tell us more about CPU architecture?    
A. There you go with lscpu    
```
$ lscpu
Architecture:             x86_64                              <== 64-bit 
  CPU op-mode(s):         32-bit, 64-bit                      <== can work in 32-bit or 64-bit modes 
  Address sizes:          39 bits physical, 48 bits virtual 
  Byte Order:             Little Endian                       <== Intel systems use little-endian byte order 
CPU(s):                   8                                   <== number of CPUs 
  On-line CPU(s) list:    0-7
Vendor ID:                GenuineIntel
  Model name:             11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz    <== CPU model 
    CPU family:           6
    Model:                140
    Thread(s) per core:   2
    Core(s) per socket:   4
    Socket(s):            1
    Stepping:             1
    CPU(s) scaling MHz:   26%
    CPU max MHz:          4200.0000
    CPU min MHz:          400.0000
    BogoMIPS:             2764.80
    Flags:                fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscal
                          l nx pdpe1gb rdtscp lm constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_f
                          req pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_d
                          eadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault epb cat_l2 cdp_l2 ssbd ibrs ibpb stibp ibrs_enha
                          nced tpr_shadow flexpriority ept vpid ept_ad fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid rdt_a avx512f avx512dq rdsee
                          d adx smap avx512ifma clflushopt clwb intel_pt avx512cd sha_ni avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves split_lock_det
                          ect user_shstk dtherm ida arat pln pts hwp hwp_notify hwp_act_window hwp_epp hwp_pkg_req vnmi avx512vbmi umip pku ospke avx512
                          _vbmi2 gfni vaes vpclmulqdq avx512_vnni avx512_bitalg avx512_vpopcntdq rdpid movdiri movdir64b fsrm avx512_vp2intersect md_cle
                          ar ibt flush_l1d arch_capabilities
Virtualization features:  
  Virtualization:         VT-x                             <== Virtualization flag 
Caches (sum of all):      
  L1d:                    192 KiB (4 instances)            <== L1 data cache 
  L1i:                    128 KiB (4 instances)            <== L1 instruction cache 
  L2:                     5 MiB (4 instances)              <== L2 cache present 
  L3:                     8 MiB (1 instance)               <== L3 cache present 
NUMA:                     
  NUMA node(s):           1
  NUMA node0 CPU(s):      0-7
Vulnerabilities:                                           <== Vulnerabilities with Mitigation, as possible 
  Gather data sampling:   Mitigation; Microcode
  Itlb multihit:          Not affected
  L1tf:                   Not affected
  Mds:                    Not affected
  Meltdown:               Not affected
  Mmio stale data:        Not affected
  Reg file data sampling: Not affected
  Retbleed:               Not affected
  Spec rstack overflow:   Not affected
  Spec store bypass:      Mitigation; Speculative Store Bypass disabled via prctl
  Spectre v1:             Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  Spectre v2:             Mitigation; Enhanced / Automatic IBRS; IBPB conditional; RSB filling; PBRSB-eIBRS SW sequence; BHI SW loop, KVM SW loop
  Srbds:                  Not affected
  Tsx async abort:        Not affected
```

Note: For GPU information, you can check commands gpu-manager, nvidia-smi, nvidia-settings utilities.   

----

## Know memory

Q. How much memory (RAM / main memory / primary memory to run programs) does the system have?    
A. You can see installed, free, and other memory details using meminfo:   
```
cat /proc/meminfo  
```
Check the output for MemTotal, MemFree, and MemAvailable.  

Note: Why should you consider MemAvailable from 2014 onward? [Check this patch](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=34e431b0ae398fc54ea69ff85ec700722c9da773) and [post 1](https://stackoverflow.com/questions/30869297/difference-between-memfree-and-memavailable) and [post 2](https://superuser.com/questions/980820/what-is-the-difference-between-memfree-and-memavailable-in-proc-meminfo). To maintain the flow, continue reading.   

Note: It is good to learn about [types of RAM](https://www.techtarget.com/searchstorage/definition/DIMM), such as earlier SIMM, and DIMM, buffered memory, Load-Reduced or LR-DIMM (with iMB to isolate data and address), Small Outline or SO-DIMM (compact form factor for recent laptops/tablets), etc. A post on [which one to use](https://www.dasher.com/server-memory-rdimm-vs-lrdimm-and-when-to-use-them/) and [difference](https://www.faceofit.com/rdimm-vs-irdimm-vs-udimms/) can be helpful. To maintain the flow, continue reading.    

[Advanced]    
Q. Can we know the main memory (RAM) address ranges?   
A. There you go with lsmem   
```
$ lsmem 
RANGE                                  SIZE  STATE REMOVABLE  BLOCK
0x0000000000000000-0x000000004fffffff  1.3G online       yes    0-9
0x0000000060000000-0x0000000067ffffff  128M online       yes     12
0x0000000100000000-0x000000048fffffff 14.3G online       yes 32-145

Memory block size:       128M
Total online memory:    15.6G
Total offline memory:      0B
```

----

## GB or GiB    

GB and GiB are data storage units in terms of bytes.    

GB  - Gigabyte: is based on the decimal system, 1 GB = 10^9 bytes (1,000,000,000 bytes or 1 billion bytes, 1 followed by 9 zeros)    
GiB - Gibibyte: is based on the binary system, 1 GiB = 2^30 bytes (1,073,741,824 bytes).     

1 GiB (gibibyte) is approximately 7.3% larger than 1 GB (gigabyte)     

1 TB  = 10^12 bytes or 1,000,000,000,000 bytes or 1 trillion bytes, 1 followed by 12 zeros     
1 TiB = 2^40 bytes  or 1,099,511,627,776 bytes     

1 TiB (tebibyte) is approximately 9.9% larger than 1 TB (terabyte)    

1 PiB (pebibyte) is approximately 12.6% larger than 1 PB (petabyte) (1 PiB approximately 1.126 PB)    

Note:    
1. International Electrotechnical Commission (IEC - https://iec.ch) standardized the use of prefixes like "kibi-", "mebi-", "gibi-", "tebi-", "pebi-", etc., to represent binary multiples, reserving "kilo-", "mega-", "giga-", "tera-", "peta-", etc., for decimal multiples.     
2. Certain OS or software utilities may display storage values slightly different or less than vendor published values because of the GB/GiB unit used. For TeraBytes, PetaBytes (and higher), the difference becomes significant because of the growth of the power of 2 versus the power of 10.     
3. One can read the man page of the top command. There is no need to memorize the large numbers. Check `info numfmt` as well.    


---- 

## List hardware 

Q. How can the hardware details be listed?    
A. Check lshw, lspci commands, and hardinfo2 (GUI).    

```
$ sudo lshw -short  
[sudo: authenticate] Password:        
H/W path       Device          Class          Description
=========================================================
                               system         Latitude 5420 (0A20)
/0                             bus            014P1W
/0/1                           memory         1MiB BIOS
/0/400                         processor      11th Gen Intel(R) Core(TM) i5-1135G7 @ 2.40GHz
/0/400/701                     memory         128KiB L1 cache            <== L1d/L1i/L2/L3 caches can be seen with lscpu as well 
/0/400/702                     memory         5MiB L2 cache
/0/400/703                     memory         8MiB L3 cache
/0/700                         memory         192KiB L1 cache
/0/1000                        memory         16GiB System Memory        <== Main Memory or RAM 
/0/1000/0                      memory         8GiB SODIMM DDR4 Synchronous 3200 MHz (0.3 ns)  <== 2 SODIMMs of 8 GB each 
/0/1000/1                      memory         8GiB SODIMM DDR4 Synchronous 3200 MHz (0.3 ns) 
/0/100                         bridge         Tiger Lake-UP3/H35 4 cores Host Bridge/DRAM Registers
/0/100/2       /dev/fb0        display        TigerLake-LP GT2 [Iris Xe Graphics]
/0/100/4                       generic        TigerLake-LP Dynamic Tuning Processor Participant
/0/100/7                       bridge         Tiger Lake-LP Thunderbolt 4 PCI Express Root Port #0
/0/100/7.1                     bridge         Tiger Lake-LP Thunderbolt 4 PCI Express Root Port #1
/0/100/d                       bus            Tiger Lake-LP Thunderbolt 4 USB Controller
/0/100/d/0     usb1            bus            xHCI Host Controller
/0/100/d/1     usb2            bus            xHCI Host Controller
/0/100/d.2                     bus            Tiger Lake-LP Thunderbolt 4 NHI #0
/0/100/e                       storage        Volume Management Device NVMe RAID Controller
/0/100/12                      communication  Tiger Lake-LP Integrated Sensor Hub
/0/100/14                      bus            Tiger Lake-LP USB 3.2 Gen 2x1 xHCI Host Controller
/0/100/14/0    usb3            bus            xHCI Host Controller
/0/100/14/0/6                  multimedia     Integrated_Webcam_HD
/0/100/14/0/8                  generic        58200
/0/100/14/1    usb4            bus            xHCI Host Controller
/0/100/14.2                    memory         RAM memory
/0/100/14.3    wlp0s20f3       network        Wi-Fi 6 AX201                        <== WiFi  
/0/100/15                      bus            Tiger Lake-LP Serial IO I2C Controller #0
/0/100/15.1                    bus            Tiger Lake-LP Serial IO I2C Controller #1
/0/100/16                      communication  Tiger Lake-LP Management Engine Interface
/0/100/17                      generic        RST VMD Managed Controller
/0/100/1c                      bridge         Tiger Lake-LP PCI Express Root Port #7
/0/100/1c/0    mmc0            bus            RTS525A PCI Express Card Reader
/0/100/1d                      generic        RST VMD Managed Controller
/0/100/1f                      bridge         Tiger Lake-LP LPC Controller
/0/100/1f/0                    system         PnP device PNP0b00
/0/100/1f/1                    input          PnP device PNP0303
/0/100/1f/2                    generic        PnP device DLL0a20
/0/100/1f.3    card0           multimedia     Tiger Lake-LP Smart Sound Technology Audio Controller
/0/100/1f.3/0  input17         input          HDA Intel PCH Headphone Mic
/0/100/1f.3/1  input18         input          HDA Intel PCH HDMI/DP,pcm=3
/0/100/1f.3/2  input19         input          HDA Intel PCH HDMI/DP,pcm=7
/0/100/1f.3/3  input20         input          HDA Intel PCH HDMI/DP,pcm=8
/0/100/1f.3/4  input21         input          HDA Intel PCH HDMI/DP,pcm=9
/0/100/1f.4                    bus            Tiger Lake-LP SMBus Controller
/0/100/1f.5                    bus            Tiger Lake-LP SPI Controller
/0/100/1f.6    enp0s31f6       network        Ethernet Connection (13) I219-V
/0/17                          storage        Tiger Lake-LP SATA Controller
/0/1d                          bridge         Tiger Lake-LP PCI Express Root Port #9
/0/1d/0                        storage        Gold P31/BC711/PC711 NVMe Solid State Drive
/1                             power          DELL M3KCN22
/2                             power          
/3             /dev/nvme0      storage        BC711 NVMe SK hynix 512GB             <== storage disk drive
/3/0           hwmon2          disk           NVMe disk
/3/2           /dev/ng0n1      disk           NVMe disk
/3/1           /dev/nvme0n1    disk           512GB NVMe disk
/3/1/1         /dev/nvme0n1p1  volume         1074MiB Windows FAT volume            <== partitions 
/3/1/2         /dev/nvme0n1p2  volume         215GiB EXT4 volume
/3/1/3         /dev/nvme0n1p3  volume         229GiB Windows NTFS volume
/3/1/6         /dev/nvme0n1p6  volume         30GiB Linux swap volume
/4             input0          input          Lid Switch
/5             input1          input          Power Button
/6             input10         input          DELL0A20:00 06CB:CE65 Touchpad
/7             input12         input          Intel HID events
/8             input13         input          Intel HID 5 button array
/9             input14         input          Video Bus
/a             input15         input          Dell Privacy Driver
/b             input16         input          Dell WMI hotkeys
/c             input2          input          Sleep Button
/d             input3          input          AT Translated Set 2 keyboard
/e             input5          input          PS/2 Generic Mouse
/f             input9          input          DELL0A20:00 06CB:CE65 Mouse
```

It is useful to know about system hardware such as hard disk, graphics card, audio, and network controllers (wired and wifi).   

You may run lshw and lspci commands with sudo if need be.    
```
lshw -businfo                           <== get class information (type of hardware)   

lshw -class storage                     <== Storage controllers and disks 
lshw | grep -A7 -i "disk"               <== Hard disk details  

lshw -class display                     <== for graphics display 
lspci -v | egrep -A7 -i "vga|graphics"  <== Graphics card or GPU 

lshw -class multimedia                  <== Audio and Video (camera) device details  

lshw -class network                     <== Ethernet and Wireless interface 
lspci -v | egrep -A7 -i "net|wi-fi"     <== Network Controller for Ethernet (LAN) and wireless (Wi-Fi)

lshw -class power                       <== battery info 
```

On Ubuntu, install hardinfo2 - a GUI for hardware information, includes benchmarks:    
```
sudo apt install hardinfo2
hardinfo2 & 
```

To know about peripheral interconnects/ports:    
```
lspci -vvv 
```

To know about all that is USB:   
```
$ lsusb -vvvt
```

Q. User is not able to locate WiFi options or manage wifi?    
A. First check rfkill list and see if something is disabled at hardware or software level.    

rfkill is used for enabling and disabling wireless devices.    
```
$ rfkill list 
1: dell-wifi: Wireless LAN
	Soft blocked: no
	Hard blocked: no
2: dell-bluetooth: Bluetooth
	Soft blocked: yes
	Hard blocked: no
3: phy0: Wireless LAN
	Soft blocked: no
	Hard blocked: no
```

### Sensors 

`sensors` can be used to display CPU temperature. 

```
$ sensors
dell_smm-virtual-0
Adapter: Virtual device
fan1:           0 RPM  (min =    0 RPM, max = 5300 RPM)
temp1:        +36.0°C  
temp2:        +34.0°C  
temp3:        +27.0°C  
temp4:        +33.0°C  
temp5:        +25.0°C  
pwm1:              0%  MANUAL CONTROL

ucsi_source_psy_USBC000:002-isa-0000
Adapter: ISA adapter
in0:           5.00 V  (min =  +5.00 V, max =  +5.00 V)
curr1:         0.00 A  (max =  +0.00 A)

nvme-pci-e100
Adapter: PCI adapter
Composite:    +22.9°C  (low  =  -0.1°C, high = +82.8°C)
                       (crit = +84.8°C)
Sensor 1:     +22.9°C  (low  = -273.1°C, high = +65261.8°C)
Sensor 2:     +27.9°C  (low  = -273.1°C, high = +65261.8°C)

iwlwifi_1-virtual-0
Adapter: Virtual device
temp1:        +29.0°C  

coretemp-isa-0000
Adapter: ISA adapter
Package id 0:  +37.0°C  (high = +100.0°C, crit = +100.0°C)
Core 0:        +32.0°C  (high = +100.0°C, crit = +100.0°C)
Core 1:        +37.0°C  (high = +100.0°C, crit = +100.0°C)
Core 2:        +35.0°C  (high = +100.0°C, crit = +100.0°C)
Core 3:        +32.0°C  (high = +100.0°C, crit = +100.0°C)

ucsi_source_psy_USBC000:001-isa-0000
Adapter: ISA adapter
in0:           0.00 V  (min =  +5.00 V, max = +20.00 V)
curr1:         0.00 A  (max =  +3.25 A)

BAT0-acpi-0
Adapter: ACPI interface
in0:          12.16 V  
curr1:       250.00 mA 
```

`inxi -Fxxxz` can be used to display system information, hardware, CPU, memory, battery, drivers, etc.    
```
$ inxi -Fxxxz
System:
  Kernel: 7.0.0-31-generic arch: x86_64 bits: 64 compiler: gcc v: 15.2.0        <== Kernel 
    clocksource: tsc
  Desktop: GNOME v: 50.1 tk: GTK v: 3.24.52 wm: gnome-shell
    tools: gsd-screensaver-proxy dm: GDM3 v: 50.1 Distro: Ubuntu 26.04.1 LTS    <== OS
    (Resolute Raccoon)
Machine:
  Type: Laptop System: Dell product: Latitude 5420 v: N/A
    serial: <superuser required> Chassis: type: 10 serial: <superuser required>
  Mobo: Dell model: 014P1W v: A00 serial: <superuser required> part-nu: 0A20
    uuid: <superuser required> Firmware: UEFI vendor: Dell v: 1.56.0
    date: 06/30/2026
Battery:
  ID-1: BAT0 charge: 21.6 Wh (98.1%) condition: 22/42 Wh (52.4%) volts: 12.16   <== Battery
    min: 11.4 model: BYD DELL M3KCN22 type: Li-poly serial: <filter> charging:  <== make, type 
    status: charging control: start: 50% end: 90% type: fast cycles: N/A
CPU:
  Info: quad core model: 11th Gen Intel Core i5-1135G7 bits: 64 type: MT MCP    <== Multi Core Processor  
    smt: enabled arch: Tiger Lake rev: 1 cache: L1: 320 KiB L2: 5 MiB L3: 8 MiB
  Speed (MHz): avg: 1171 min/max: 400/4200 cores: 1: 1171 2: 1171 3: 1171
    4: 1171 5: 1171 6: 1171 7: 1171 8: 1171 bogomips: 22118
  Flags-basic: avx avx2 ht lm nx pae sse sse2 sse3 sse4_1 sse4_2 ssse3 vmx
Graphics:
  Device-1: Intel TigerLake-LP GT2 [Iris Xe Graphics] vendor: Dell              <== Graphics 
    driver: i915 v: kernel arch: Xe ports: active: eDP-1 empty: DP-1, DP-2,
    HDMI-A-1, HDMI-A-2, HDMI-A-3 bus-ID: 0000:00:02.0 chip-ID: 8086:9a49
    class-ID: 0300
  Device-2: Sunplus Innovation Integrated_Webcam_HD driver: uvcvideo
    type: USB rev: 2.0 speed: 480 Mb/s lanes: 1 bus-ID: 3-6:2 chip-ID: 1bcf:28cc
    class-ID: 0e02 serial: <filter>
  Display: wayland server: Xwayland v: 24.1.10 compositor: gnome-shell         <== Display 
    driver: gpu: i915 display-ID: 0
  Monitor-1: eDP-1 model: LG Display 0x068d res: 1920x1080 dpi: 158
    size: 309x174mm (12.17x6.85") diag: 355mm (14") modes: 1920x1080
  API: EGL v: 1.5 hw: drv: intel iris platforms: device: 0 drv: iris
    device: 1 drv: swrast gbm: drv: iris surfaceless: drv: iris wayland:
    drv: iris x11: drv: iris
  API: OpenGL v: 4.6 compat-v: 4.5 vendor: intel mesa v: 26.0.8-1ubuntu0.3
    glx-v: 1.4 direct-render: yes renderer: Mesa Intel Iris Xe Graphics (TGL
    GT2) device-ID: 8086:9a49 display-ID: :0.0
  API: Vulkan v: 1.4.341 layers: 5 surfaces: N/A device: 0
    type: integrated-gpu driver: mesa intel device-ID: 8086:9a49 device: 1
    type: cpu driver: mesa llvmpipe device-ID: 10005:0000
  Info: Tools: api: eglinfo, glxinfo, vulkaninfo x11: xdriinfo, xdpyinfo,
    xprop, xrandr
Audio:
  Device-1: Intel Tiger Lake-LP Smart Sound Audio vendor: Dell                  <== Audio 
    driver: snd_hda_intel v: kernel bus-ID: 0000:00:1f.3 chip-ID: 8086:a0c8
    class-ID: 0403
  API: ALSA v: k7.0.0-31-generic status: kernel-api
  Server-1: PipeWire v: 1.6.2 status: active with: 1: pipewire-pulse
    status: active 2: wireplumber status: active 3: pipewire-alsa type: plugin
Network:
  Device-1: Intel Wi-Fi 6 AX201 driver: iwlwifi v: kernel bus-ID: 0000:00:14.3  <== Wi-Fi
    chip-ID: 8086:a0f0 class-ID: 0280
  IF: wlp0s20f3 state: up mac: <filter>
  Device-2: Intel Ethernet I219-V vendor: Dell driver: e1000e v: kernel         <== Ethernet 
    port: N/A bus-ID: 0000:00:1f.6 chip-ID: 8086:15fc class-ID: 0200
  IF: enp0s31f6 state: down mac: <filter>
RAID:
  Hardware-1: Intel Volume Management Device NVMe RAID Controller driver: vmd
    v: 0.6 port: N/A bus-ID: 0000:00:0e.0 chip-ID: 8086:9a0b rev: class-ID: 0104
Drives:
  Local Storage: total: 476.94 GiB used: 67.2 GiB (14.1%)                       <== Storage 
  ID-1: /dev/nvme0n1 vendor: SK Hynix model: BC711 NVMe 512GB
    size: 476.94 GiB speed: 31.6 Gb/s lanes: 4 tech: SSD serial: <filter>
    fw-rev: 41002131 temp: 23.9 C scheme: GPT
Partition:
  ID-1: / size: 210.6 GiB used: 67.15 GiB (31.9%) fs: ext4 dev: /dev/nvme0n1p2  <== disk partitions 
  ID-2: /boot/efi size: 1.05 GiB used: 49.9 MiB (4.7%) fs: vfat
    dev: /dev/nvme0n1p1
Swap:
  ID-1: swap-1 type: file size: 4 GiB used: 1.51 GiB (37.7%) priority: -1
    file: /swap.img
Sensors:
  Src: /sys System Temperatures: cpu: 37.0 C mobo: 35.0 C                       <== temperature
  Fan Speeds (rpm): N/A
  Power: 12v: N/A 5v: 5 3.3v: N/A vbat: N/A
Info:
  Memory: total: 16 GiB note: est. available: 14.28 GiB used: 6.55 GiB (45.9%)  <== memory 
  Processes: 383 Power: uptime: 15d 23h 2m states: freeze,mem,disk
    suspend: s2idle wakeups: 33 hibernate: platform Init: systemd v: 259
    default: graphical
  Packages: 2594 pm: dpkg pkgs: 2560 pm: snap pkgs: 34 Compilers:
    clang: 21.1.8 gcc: 15.2.0 Shell: Bash v: 5.3.9 running-in: ptyxis-agent     <== Compiler
    inxi: 3.3.40
```

----

## Environment variables    

How to display and change environment variables? Using printenv, we can display/print environment variables that may be helpful to set or display PATH, alias, user, and session details for scripting or debugging.    

```
$ printenv
SHELL=/bin/bash
SSH_AGENT_LAUNCHER=gnome-keyring
COLORTERM=truecolor
XDG_CONFIG_DIRS=/etc/xdg/xdg-ubuntu:/etc/xdg
XDG_MENU_PREFIX=gnome-
LANGUAGE=en_IN:en
PWD=/wah/rps
LOGNAME=rps
XDG_SESSION_TYPE=x11
SYSTEMD_EXEC_PID=2798
HOME=/wah/rps
USERNAME=rps
LANG=en_IN
USER=rps                   <= check echo $USER
DISPLAY=:1
SHLVL=1
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:/wah/scripts
GDMSESSION=ubuntu
_=/usr/bin/printenv        <= check echo $_
```
----

## PATH   

Linux maintains a single hierarchical directory structure to organize all files in the system. At the base of this hierarchy is the _root directory_, named / (slash) and all files and directories are children or further descendants of this root directory.     

Some of the common directories under root ( / ) are:     
- /etc 
- /home 
- /proc  
- /dev
- /bin 
- /usr
- /mnt 
- /run 
- /var 

Each directory contains two special directories labelled as . (dot) and .. (double dot), . (dot) refers to current directory and .. (double dot) refers to parent directory. Tilde (~) refers to home directory ($HOME) of the logged is user ($USERNAME).    

Environment variable PWD and OLDPWD can refer to the same directory within root (/).    
```
$ cd /
$ cd ..
$ pwd
/
$ cd -
/
$ pwd
/
$ echo $PWD
/
$ echo $OLDPWD
/
```

What is a path? No one figured this out quite so well. Jokes apart, in Linux, everything is a file, and we may need to refer to files and where they reside.    

> In Linux, everything is a file (LIFE is FILE and FILE is LIFE).    

* Path helps to navigate around the file system and files in Linux, where almost everything is a file.
* In the hierarchical directory structure, we can refer to the path of a regular file (-), a directory (d), or a symbolic link (l) using an absolute or a relative path.
* An **absolute path** corresponds to a path beginning from / or root. e.g. /home/rps/example.desktop
* A **relative path** corresponds to a path relative to the current directory (pwd) or any other directory. e.g. Downloads/package.deb or ../../home/rps/Downloads/package.deb or ~/data/file.txt     

A special environment variable called PATH, contains a list of directories separated by a colon (:) to be searched for a command, utility, or files and directories.     
```
echo $PATH
```

Update the PATH variable to include the Videos directory   
```
$ echo $PATH                            <== List existing PATH 
/home/rps/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin

$ export PATH=$PATH:/home/rps/Videos    <== appending dir will put additions in the end, pre-pending will put additions first 

$ echo $PATH                            <== check after export 
/home/rps/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/rps/Videos
```

Order of directories in the PATH variable matters! If any command or utility is present in more than one directory in the PATH, the first one in the PATH listing will be picked up.    

To have a newly added directory searched first in the path, add the new directory first and then append the existing contents of the path variable. Use the `which` command to locate the first binary or built-in utility being referenced.    
e.g. To have /home/rps/lsav searched first in the path, use 
```
export PATH=/home/rps/lsav:$PATH
```

For Java, the CLASSPATH is used to locate classes, and LD_LIBRARY_PATH is another famous path variable used by developers for libraries.   

Q. How can I list out all directories in the PATH variable on separate lines?    
A. Okay, echo/print PATH and replace or translate ':' to a newline character.   
```
$ echo $PATH | tr ':' '\n' 
```

### File Types 

f  regular files (in ls -lrt output, it is shown as -)
d  directory 
l  symbolic link 
b  block device 
c  character device 
p  named pipe
s  socket 

### Pathnames 

`basename` can be used to know the basename of a file, or the filename without the directory prefix and extension suffix:    
```
       basename /usr/bin/sort
              -> "sort"
       basename include/stdio.h .h
              -> "stdio"
       basename -s .h include/stdio.h
              -> "stdio"
       basename -a any/str1 any/str2
              -> "str1" followed by "str2"
```

Nice reading: globbing pathnames using `man 7 glob`    

---- 

## Navigating directories   

Once we understand PATH, let us discuss how to navigate file system directories using commands such as cd, cp, mkdir, rm, and others.    

**cd**    
`pwd` - show the present or current working directory as a fully qualified path.    
`cd` - change directory to some directory; Successful cd will add or update OLDPWD environment variable.    
`cd -` - takes you to the previous directory.   
cd without any argument, or `cd ~` takes you to the user's home directory.    
`cd ..` - takes you one level up in the directory tree or to the parent directory of the current directory.   
cd ../../ - takes you two levels up and so on.   
cd ~/../rps/Downloads/qtemp - takes you to the directory relative to the home directory.   

Open a shell or new terminal and try these commands and see the output:   
```
printenv  
pwd  
cd abc  
printenv  
echo $OLDPWD  
cd -  
pwd  
echo $OLDPWD
cd /home/rps/lsav/qtemp
pwd  
cd ../  
pwd
cd ~/../rps/Downloads/qtemp
pwd 
cd
pwd 
```

**cp**   
`cp SOURCE TARGET` - copy source file or directory to target file or directory.    
`cp -r` - recursive or deep copy a directory including all its sub-directories in it.    
`cp -p` - copy and create a new file with the existing timestamp (last modified).    

**touch**    
touch myfile - create a file named myfile if it does not exist, and update the last modified timestamp if it already exists.    
You can create files using Linux-native editors, such as vi, or other text editors.   

**mkdir**    
mkdir mydir - create a new directory mydir if it does not exist.    
`mkdir` has an interesting option -p to make parent directories as needed. This option -p is helpful in creating nested directory structure while parent directory in the structure does not exist. If parent directory exists in dir structure, keep quiet, show no error/warning. This is extensively used in scripts.    

Creating multiple directories:    
```
mkdir -p qtemp/{cmd,logs,reports}
```
This above command creates qtemp in current dir and three directories namely cmd, logs, and reports inside qtemp directory, without -p option this command fails three times, each time with error "No such file or directory" because of the parent dir qtemp is not yet there.     

```
for d in {1..10}; do mkdir -p qt/$d ; done    <== this one creates directories using a loop and a variable dir name     
```

e.g. Create the following directory structure using mkdir:     
```
eglinux/
├── bash
├── cmd
│   ├── common
│   ├── net
│   └── security
└── docs
```
```
mkdir -p eglinux/{bash,cmd/{common,network,security},docs}  <== -p flag is a must to create parent directory first, if it does not exist. 
```

**rm**    
`rm xfile` - remove xfile, a regular file, link, or an empty directory.   
`rm -r qtemp` - recursively delete the qtemp directory with content, including sub-directories in it.    
`rm -rf qtemp` - recursively delete the qtemp directory, including sub-directories in it, do not prompt yes/no/why, nothing, just do it.    

Note: Develop a habit or best practice of never using rm -rf routinely or as a privileged user. Even as a non-root user, be absolutely certain what you are deleting recursively. Remember that the previously executed sudo command has a finite caching time in the current shell. There is no going back after you hit the Enter key. Remember that there is no recycle bin or trash bin for files/directories deleted from the command line.    

**mv**   
`mv source destination` - move source file or directory to destination file or directory.    
`mv qtemp data` - rename qtemp to data.     
`mv ~/Downloads/convertFile.py ~/.scripts/convertFiles.py` - move file from Downloads directory to .scripts directory.    

Note: A few navigation tips on the Terminal that are helpful in typing.    
- Ctrl+A : go to beginning (ahead) of the line
- Ctrl+E : go to end of the line
- Ctrl+U : clear (undo) the line
- Ctrl+K : clear the line after the cursor
- Ctrl+Y : bring back the line just cleared 
- Ctrl+L : clear the screen
- Ctrl+r : reverse search, type something to search after Ctrl+r

----

## Locating binaries    

No challenge in admitting that, at some point in time, we struggle to locate things.    
There are multiple ways to locate commands and binaries and determine a short description or which one is in use.    

`which`             <== which can be used to locate a command or all binaries with -a 
```
which which
which ls
which bash
which locate
which [
which -a which
```

`locate` or 'plocate`    <== locate files by name 
```
locate locate
locate which
locate bash_completion
```

To update database for locate or plocate, use the following command: 
```
sudo updatedb 
```

`whereis`           <== is used to locate a binary, its source, and man page files for a command
```
whereis which
whereis bash
whereis [
whereis whereis
whereis bash_completion 
```

`whatis`           <== one line description from man page 
```
whatis whatis
whatis which
whatis whereis
whatis [
```

Note: whatis may return two or more entries if a command or utility has been maintained at more than one manual page. Check this with chmod and info.   
```
$ whatis chmod 
chmod (1)            - Change the mode of each FILE to MODE. With --reference, change the mode of each FILE t...
chmod (2)            - change permissions of a file
```
To refer the first one, use `man 1 chmod` and `man 2 chmod` for the second man page.   

Q. which compgen, whatis compgen, whereis compgen - none of them help. Why?    
A. Recall what compgen is.    

Q. `locate` is not installed on my system. Command not found.   
A. Okay. Some commands or utilities may not be installed by default in the distribution. You can install locate using: sudo apt install locate    
There are other versions of locate, such as plocate and mlocate.   

Q. Other than these commands?    
A. You should try TAB key, find, and grep.    

Q. What makes locate/mlocate faster than find?    
A. Find searches the actual file system in real-time, while locate/mlocate scans a database of files on the system.    

----

## Command completion

Learn to use the tab key for command completion or completing file/directory names. This can save time in typing.  

Hint: type ds and press the tab to see command completion (e.g., dstat) if it exists or to see matching options.  
Hint: type ls -lrt /home/rps/Do  and then press tab twice, you will get matching suggestions.  

Tip: In case command completion is not working on a system, check that you have installed bash-completion and bash-completion-extras. A related [long story](https://unix.stackexchange.com/questions/264102/bash-completion-is-very-incomplete-on-centos-7).    

Reference file: /usr/share/bash-completion/bash_completion    

**compgen** is a bash builtin to complete aliases, builtins, commands, bash keywords, and functions.     
```
compgen -a                      <== list all aliases 
compgen -b                      <== list all builtins 
compgen -c                      <== list all commands 
compgen -c ls                   <== list all commands starting with ls 
compgen -k                      <== list all keywords 
compgen -A function             <== lists all functions 
compgen -abckA function > compgen_help.txt        <== list most of what compgen can complete
compgen -abckA function | grep -i --color ^ls     <== color, list most of compgen beginning with ls
compgen -abckA function | grep -i --color ls$     <== color, list most of compgen ending with ls
```

Q. How does compgen get this powerful list of items?     
Hint: complete, bash_completion     

----

## Command history    

One of the simplest ways to view the immediately executed commands is by using the **Up and Down arrow keys**.    

To list the existing history of commands, type history:    
```
history
```
Now, to execute any command from this listing, type ! followed by the line number you see in the output of the history command :)   
```
$ !8430         <== mine has 8430  man chfn 
man chfn
$ !8400         <== mine has 8400  man dircolors 
man dircolors
```

To search history recursively:     
Press Ctrl+r and type a few characters to search history, and then use tab to get that command. If there are multiple matches using Ctrl+r, they are in a circular list, so keep typing Ctrl+r to go to the previous entries.    

```
(reverse-i-search)`ssh': ssh -i rps.pem ubuntu@10.10.120.120      <== press ctrl+r and then typed ssh   
```
To see a few previous commands:      
Use the arrow keys: Up for the previous command and Down for the next in the history list.     

To repeat the immediately previous command
```
!!
```
To execute the last command that began with ssh 
```
!ssh
```
To clear the history from the current terminal session or shell:    
```
history -c
```

Q. How do you hide a command from the bash shell history? Suppose you did not want to reveal something :)    
A. Try prefixing the command with one or more spaces 

```
  compgen -abckA function > compgen_help.txt       <== command with one or more spaces as prefix won't appear in history. Check using the Up arrow key or history    
```

----

## Know File System 

Linux File System - ext4, btrfs, xfs, ZFS, etc. define how to store, retrieve, and manage files on the system.     

Use **fdisk -l** (output may contain loop devices, ignore them for now):  
```
$ sudo fdisk -l
...
Disk /dev/nvme0n1: 476.94 GiB, 512110190592 bytes, 1000215216 sectors
Disk model: BC711 NVMe SK hynix 512GB               
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 90AC9BEA-BE65-4C42-8C6D-4CE4C6349709

Device             Start        End   Sectors   Size Type
/dev/nvme0n1p1      2048     514047    512000   250M EFI System
/dev/nvme0n1p2   1562624    1824767    262144   128M Microsoft reserved
/dev/nvme0n1p3   1824768  483047423 481222656 229.5G Microsoft basic data
/dev/nvme0n1p4 995047424  997257215   2209792   1.1G Windows recovery environment
/dev/nvme0n1p5 997261312 1000187903   2926592   1.4G Windows recovery environment
/dev/nvme0n1p6 483047424  547047423  64000000  30.5G Linux swap
/dev/nvme0n1p7 547047424  995047423 448000000 213.6G Linux filesystem

Partition table entries are not in disk order.
...
```

**/etc/fstab** can show Linux partitions  
```
$  cat /etc/fstab 
# /etc/fstab: static file system information.
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/nvme0n1p7 during installation
UUID=d56a27d6-0a3c-40a1-b85f-b4fa53bff123 /               ext4    errors=remount-ro 0       1
# /boot/efi was on /dev/nvme0n1p1 during installation
UUID=4CF2-479A  /boot/efi       vfat    umask=0077      0       1
# swap was on /dev/nvme0n1p6 during installation
UUID=cceb039a-dbe7-4441-800c-a0548fe2fb45 none            swap    sw              0       0
```

**mount** or **df** can show file systems mounted. 
```
$ df -Th
Filesystem     Type      Size  Used Avail Use% Mounted on
tmpfs          tmpfs     1.6G  2.7M  1.6G   1% /run
/dev/nvme0n1p7 ext4      210G  116G   84G  58% /
tmpfs          tmpfs     7.6G  560M  7.0G   8% /dev/shm
tmpfs          tmpfs     5.0M  8.0K  5.0M   1% /run/lock
efivarfs       efivarfs  374K  259K  111K  71% /sys/firmware/efi/efivars
/dev/nvme0n1p1 vfat      246M  130M  117M  53% /boot/efi
tmpfs          tmpfs     1.6G  160K  1.6G   1% /run/user/1000
```

A simple `mount` command without options will show a lot of content.    

**lsblk** and exclude loop devices
```
$ lsblk -f | grep -v loop
NAME        FSTYPE   FSVER LABEL       UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1                                                                                    
├─nvme0n1p1 vfat     FAT32 ESP         4CF2-479A                             216.8M    53% /boot/efi
├─nvme0n1p2                                                                                
├─nvme0n1p3 ntfs           OS          B496F47996F12345                                    
├─nvme0n1p4 ntfs                       EA40D7DD40D78901                                    
├─nvme0n1p5 ntfs           DELLSUPPORT 1EFE4A7DFE412345                                    
├─nvme0n1p6 swap     1                 cceb039a-dbe7-4441-800c-a0548fe12345                [SWAP]
└─nvme0n1p7 ext4     1.0               d56a27d6-0a3c-40a1-b85f-b4fa53b67890   183.4G    55% /
```

References:      
https://www.fosslinux.com/126128/choosing-the-right-linux-file-system-your-ultimate-guide.htm     
https://www.geeksforgeeks.org/linux-file-system/    
https://www.baeldung.com/linux/find-system-type     

[File System Hierarchy Standard](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard)     

----

## Mount points   

In Unix or Linux, a mount point is a directory on a file system that is linked to another file system; logically, it is not a symlink. **proc** is a pseudo-filesystem (logical) acting as an interface to kernel data structures, and it is mounted (or made available) on **/proc** directory. Another example is HDD partition /dev/sda1 or SSD partition /dev/nvme0n1p7 mounted on / as ext3 or ext4 filesystem.    

```
$ mount | grep "ext" 
/dev/sda1      on / type ext4 (rw,relatime,errors=remount-ro)  <== HDD partition /dev/sda1 or something like that 
or 
/dev/nvme0n1p7 on / type ext4 (rw,relatime,errors=remount-ro)  <== SSD partition /dev/nvm0n1p7 or something like that 
```

Mount points are used to make the data on one logical filesystem, partition, or physical storage drive easily available in a directory structure to read or write. Think of data from an external device (physical) such as a CD-ROM, DVD, USB drive, another HDD/SSD/SCSI drive, phone, tablet, etc., to be available under /mnt/media directory.   

----

## Disk Usage   

We often want to know free space on disk, used space, etc.    

`df` - file system disk space used, available   
```
$ df -hk /
Filesystem     1K-blocks      Used Available Use% Mounted on
/dev/nvme0n1p7 219374600 116553980  91604236  56% /
```

```
$ df -ahT | grep -v "loop" | grep -v "snap"      <== exclude loop devices and snaps 
df: /run/user/1000/doc: Operation not permitted
Filesystem     Type             Size  Used Avail Use% Mounted on
sysfs          sysfs               0     0     0    - /sys
proc           proc                0     0     0    - /proc
udev           devtmpfs         7.5G     0  7.5G   0% /dev
devpts         devpts              0     0     0    - /dev/pts
tmpfs          tmpfs            1.6G  2.7M  1.6G   1% /run
/dev/nvme0n1p7 ext4             210G  112G   88G  56% /
securityfs     securityfs          0     0     0    - /sys/kernel/security
tmpfs          tmpfs            7.6G  290M  7.3G   4% /dev/shm
tmpfs          tmpfs            5.0M  8.0K  5.0M   1% /run/lock
cgroup2        cgroup2             0     0     0    - /sys/fs/cgroup
pstore         pstore              0     0     0    - /sys/fs/pstore
efivarfs       efivarfs         374K  219K  151K  60% /sys/firmware/efi/efivars
bpf            bpf                 0     0     0    - /sys/fs/bpf
systemd-1      -                   -     -     -    - /proc/sys/fs/binfmt_misc
mqueue         mqueue              0     0     0    - /dev/mqueue
hugetlbfs      hugetlbfs           0     0     0    - /dev/hugepages
debugfs        debugfs             0     0     0    - /sys/kernel/debug
tracefs        tracefs             0     0     0    - /sys/kernel/tracing
fusectl        fusectl             0     0     0    - /sys/fs/fuse/connections
configfs       configfs            0     0     0    - /sys/kernel/config
/dev/nvme0n1p1 vfat             246M  225M   22M  92% /boot/efi
binfmt_misc    binfmt_misc         0     0     0    - /proc/sys/fs/binfmt_misc
tmpfs          tmpfs            1.6G  176K  1.6G   1% /run/user/1000
gvfsd-fuse     fuse.gvfsd-fuse     0     0     0    - /run/user/1000/gvfs
```

Note the file system types we have on the system.   


`du` - estimated file system used    
```
$ du -hs ~/Downloads/
64G	/home/rps/Downloads/

$ du -hs ~/* | sort -hr
18G	/home/rks/Downloads
3.0G	/home/rps/snap
935M	/home/rps/lsav
120M	/home/rps/Desktop
29M		/home/rps/Pictures
4.0K	/home/rps/VirtualBox VMs
4.0K	/home/rps/Videos
4.0K	/home/rps/Templates
4.0K	/home/rps/Public
4.0K	/home/rps/Music
4.0K	/home/rps/Documents
```

```
du -ahkc ~/Downloads/tmp
....
7220	/home/rps/Downloads/tmp
7220	total
```

**ncdu** (NCurses Disk Usage) is a curses-based version of the well-known 'du' command, and provides a fast and colorful way to see what directories are using your disk space. You can issue ncdu in any directory. Use <Enter> on a directory to see further details and <back arrow key> to return.    

In the example below, /home/rps has a Downloads directory that occupies a significant amount of space in GBs. Furthermore, the Downloads directory contains some files.    
```
ncdu 1.19 ~ Use the arrow keys to navigate, press ? for help
--- /home/rps --------------------------------------------------------------
   64.3 GiB [#####################] /Downloads                      <== put cursor here and press <Enter> key 
   14.0 GiB [####                 ] /VirtualBox VMs
    3.7 GiB [#                    ] /Android
    3.2 GiB [#                    ] /.local
    3.0 GiB [                     ] /snap
    2.8 GiB [                     ] /.android
    2.4 GiB [                     ] /.cache
    2.0 GiB [                     ] /.gradle
    1.6 GiB [                     ] /.config
  594.9 MiB [                     ] /.pub-cache
  494.6 MiB [                     ] /.vscode
  405.4 MiB [                     ] /StudioProjects
  346.9 MiB [                     ] /.jdks
  155.7 MiB [                     ] /.zoom
  106.9 MiB [                     ] /my_project_env
```

```
--- /home/rps/Downloads ----------------------------------------------------
                                    /..
   55.3 GiB [#####################] /kali-linux-2023.1-virtualbox-amd64
  854.1 MiB [                     ] /research
  831.9 MiB [                     ] /Xampp3
  282.3 MiB [                     ] /service
  241.4 MiB [                     ] /sw
   88.4 MiB [                     ] /github
```

Q. Using ncdu, can you trace files deleted and visible under Trash folder?    
A. Yes, using ncdu check ~/.local/share/Trash/files    

ncdu can help to trace large and unused files on the system.   

----

## User account management 

### User management 

To add a new user: `useradd`   

To delete/remove an existing user: `userdel`   

To modify settings for an existing user: `usermod`   

### Group management 

To add/create a new group: `groupadd`   

To delete/remove an existing group: `groupdel`   

To modify settings for an existing group: `groupmod`   

To add a user to groups, separate by comma,  `usermod -aG`  
```
usermod -aG group_names user_name 
```

To view groups a user is in or added to: `groups` 
```
groups 
groups | tr ' ' '\n'      <== to see each group on a new line   
```

### User login and password 

To disable login for a user:  set user login shell to nologin :)    
```
man nologin 
usermod user_name -s /sbin/nologin 
```
Setting nologin, sends a message to the user upon trying to login: 
"This account is currently not available." 

To lock or unlock a user account:    
```
usermod -L username     <== check /etc/shadow, the second column will show a ! sign 
usermod -U username 
```

To view the user account password settings:   
```
$ sudo chage --list user_name
[sudo] password for user_name: 
Last password change					: Dec 01, 2022
Password expires					: never
Password inactive					: never
Account expires						: never
Minimum number of days between password change		: 0
Maximum number of days between password change		: 99999
Number of days of warning before password expires	: 7
```

To set a user's password to expire on a date:    
```
sudo chage -E 2025-12-31 user_name 
```

### User and group IDs 

Use the following to find about user and group IDs:    
```
id
```

----

## The One with File Permissions   

A Linux user is a regular user, a system user (without login), or a superuser, aka root.   

Notice the first column of /etc/passwd file is a linux user.   

```
$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
systemd-network:x:100:102:systemd Network Management,,,:/run/systemd/netif:/usr/sbin/nologin
syslog:x:102:106::/home/syslog:/usr/sbin/nologin
avahi:x:116:122:Avahi mDNS daemon,,,:/var/run/avahi-daemon:/usr/sbin/nologin
gdm:x:121:125:Gnome Display Manager:/var/lib/gdm3:/bin/false
rps:x:1000:1000:rps,,,:/home/rps:/bin/bash
mysql:x:122:129:MySQL Server,,,:/nonexistent:/bin/false
systemd-timesync:x:123:130:systemd Time Synchronization,,,:/run/systemd:/usr/sbin/nologin
tcpdump:x:125:133::/nonexistent:/usr/sbin/nologin
systemd-coredump:x:999:999:systemd Core Dumper:/:/usr/sbin/nologin
```

Linux users can belong to one or more groups. Group-level rights can be defined for users inside it. User and group are two different things; they can have the same name. A user can belong to multiple groups for defined access rights.   

Notice /etc/group file; the first column is a group name.   

```
$ cat /etc/group
root:x:0:
daemon:x:1:
bin:x:2:
sys:x:3:
adm:x:4:syslog,rps
tty:x:5:syslog
disk:x:6:
lp:x:7:
mail:x:8:
```

Recall the first command we learned, ls -lrt    
Now type this command in any directory to see the output.    
e.g. To see the content of the logged-in user's home directory:   
```
ls -lrt ~/
ls -lrt $HOME 
```
Remember that `ls -lrt` is the same as `ls -lrt . ` or `ls -lrt ./ `    
```
ls -lrt
ls -lrt .
ls -lrt ./
```
For a directory, use `ls -ld `   
```
ls -ld ~/Downloads/
```

The first column shows file permission mode, and columns 3 and 4 show owner and group names, respectively.   

File permission mode can be viewed as:   
=> first char is file type, - for a regular file, d for a directory, l for a symbolic link, c for a character device (/dev/null), b for a block device (/dev/loop1)   
=> Next, view 3 characters in pairs - the first three chars for the user or owner who owns a file, the next 3 chars for the group, and the last three for other than group users.   
=> These three chars pairs contain access permissions in order: r = read, w = write or x = execute   
=> There is a numeric weight associated with r, w, and x. r => 4, w => 2, and x = 1 and we can sum if any of r/w/x is present (see examples below)   
=> If a user is missing a certain access permission, that respective character is displayed as - or numerically adds up to 0   
=> These numeric values essentially come from the octal representation of r, w, and x permissions.    
```
rwx : 111 or 7    
rw- : 110 or 6    
r-x : 101 or 5    
r-- : 100 or 4    
-wx : 011 or 3    
-w- : 010 or 2    
--x : 001 or 1    
--- : 000 or 0    
```

Using r - regular file can be opened in read-only mode, and directory content can be listed (cd to the directory is not allowed by r)   
Using w - regular file can be modified and saved, directory can be created inside a directory, deleted, renamed, access can be modified as well.   
Using x - regular file can be executed if it is a script, the directory can be accessed, cd to the directory is allowed by x   

Note: Deletion and renaming of a file are controlled primarily by permissions on its parent directory, not by the file's own write permission.    

The following are some examples of file permissions.   

```
-rwx------ : regular file, (700), only the owner can read, write, and execute this file.   
-rw-r--r-- : regular file, (644), anyone can read, only the owner can modify or delete.   
drwxr-xr-x : directory, (755), owner can read, write, and access the directory, group and other users can read the contents and access it, cd is allowed   
-rwxr-xr-x : regular file, (755), only the owner can modify or delete; however, anyone can read or execute it   
```

Using chmod, you can modify file permissions. You can grant (+) or revoke (-) for one or more users.   
Grant r or w or x permission using +r or +w or +x    
Revoke r or w or x permission using -r or -w or -x    
Before + or -, specify groups without a space.    

chmod a+x : grant execute permission to all    
chmod g+w : grant write permission to the same group of users   
chmod go+r : grant read permission to group and other users, NOTE: Do not use numeric perms as we do not know other perms    
chmod 777 : grant rwx to owner, group, and non-group users. NOTE: Be very careful about why such a permission mode is being set    
chmod 744 : grant rwx to the user, read to the group, and others    

Note:    
- Three most important files related to permissions: /etc/passwd, /etc/group, /etc/shadow
- Three most important commands related to permissions: chmod (change permissions), chown (change ownership), chgrp (change group)
- File Permissions are one way to implement and visualize Discretionary Access Control (DAC) on Linux.   

**An unsolicited advice**: Read `info` pages on permissions (chapter 27). You will love them :)   

$ info   ==> Next, go to *File Permissions and press Enter. You will see Chapter 27 with a Menu. Go to each text link and hit Enter to read further.    
```
* Menu:

* Mode Structure::              Structure of file mode bits.
* Symbolic Modes::              Mnemonic representation of file mode bits.
* Numeric Modes::               File mode bits as octal numbers.
* Operator Numeric Modes::      ANDing, ORing, and setting modes octally.
* Directory Setuid and Setgid:: Set-user-ID and set-group-ID on directories.
```
From Mode Structure   
```
The “set-user-ID bit” (“setuid bit”).
     On execution, set the process’s effective user ID to that of the
     file.  For directories on a few systems, give files created in the
     directory the same owner as the directory, no matter who creates
     them, and set the set-user-ID bit of newly-created subdirectories.

The “set-group-ID bit” (“setgid bit”).
     On execution, set the process’s effective group ID to that of the
     file.  For directories on most systems, give files created in the
     directory the same group as the directory, no matter what group the
     user who creates them is in, and set the set-group-ID bit of
     newly-created subdirectories.

The “restricted deletion flag” or “sticky bit”.
     Prevent unprivileged users from removing or renaming a file in a
     directory unless they own the file or the directory; this is
     commonly found on world-writable directories like ‘/tmp’.  For
     regular files on some older systems, save the program’s text image
     on the swap device so it will load more quickly when run, so that
     the image is “sticky”.
```
From Numeric Modes:    
```
Here is how the bits are arranged, starting with the
highest valued bit:

     Value in  Corresponding
     Mode      Mode Bit

               Special mode bits:
     4000      Set user ID
     2000      Set group ID
     1000      Restricted deletion flag or sticky bit

               The file's owner:
      400      Read
      200      Write
      100      Execute/search

               Other users in the file's group:
       40      Read
       20      Write
       10      Execute/search

               Other users not in the file's group:
        4      Read
        2      Write
        1      Execute/search
```

This suggests that :    
- permissions for /tmp are not just 777, indeed they are 1777
- permissions for /usr/bin/passwd are not just 755, indeed they are 4755
- permissions for /run/lock are not just 777, indeed they are 1777
- permissions for /run/uuidd are not just 775, indeed they are 2775 


[A file management reading](https://computing.stat.berkeley.edu/tutorial-using-bash/file-management.html)    

Recall /bin/sh is a shell.    

```
$ ls -lrt /bin/sh
lrwxrwxrwx 1 root root 4 Mar 23 19:19 /bin/sh -> dash
```

Using buffer overflow, if a remote user can get a shell /bin/sh executing some [shellcode](https://cocomelonc.github.io/tutorial/2021/10/09/linux-shellcoding-1.html), then what he can do - try to visualize using permissions of /bin/sh - specifically see the owner and all permissions.   

**Changing default permissions using `umask`**     
* umask is used to set default permissions for new files or directories to be created.
* umask digits specify what permissions are to be revoked from new files or directories.
* Maximum permissions for a file are 666 and for a directory 777.
* Now using a umask of 022, default permissions for a file are 644 (-rw-r--r--) and for a directory 755 (drwxr-xr-x).
* Similarly, umask 002 will grant files 664 (-rw-rw-r--) and to directories 775 (drwxrwxr-x) permissions.
* Type `umask` on bash prompt to get current umask value, ignore leading zeros except rightmost 3 digits   
* umask can be set in /etc/profile for all users or in ~/.bashrc for a user by adding one line umask value. After this, open a new terminal or run the bashrc script to apply the changes in the current shell environment.    
```
umask 022
```

Q. Venky wishes to create all new files and directories having all permissions for user vikings and no permissions for users in the same group or others. What umask should he set? The new files should show as -rwx------, and directories as drwx------     
A. Venky should add `umask ....` in ~/.bashrc file, where .... is replaced by the umask value. Explore if umask can grant execute permission for newly created files or any additional steps required.   

----

### Access Control Lists (ACL)   

Other than standard file permissions rwx, there are Access Control Lists (ACL) to manage user and group level granular access restrictions without changing user or group permission settings.    

Ever noticed, a + symbol after permission string in the output of ls -lrt, that is due to ACL configuration.    
```
$ sudo ls -lrt /dev/ | grep "+"
crw-rw----+  1 root video     511,     0 Nov 24 16:55 media0
crw-rw-r--+  1 root root       10,   242 Nov 24 16:55 rfkill
crw-rw----+  1 root kvm        10,   259 Nov 24 16:55 udmabuf
crw-rw----+  1 root video      81,     1 Nov 24 16:55 video1
crw-rw----+  1 root video      81,     0 Nov 24 16:55 video0
crw-rw----+  1 root kvm        10,   232 Nov 25 13:09 kvm

$ sudo ls -lRt /run/ | grep "+"
......
dr-xr-x---+ 2 root root 40 Nov 24 16:54 systemd-resolved.service
drwxr-sr-x+ 2 root systemd-journal 40 Nov 24 16:54 journal
drwxrwsr-x+ 2 tss tss 40 Nov 24 16:54 eventlog
```

Using getfacl and setfacl, Access Control Lists can be managed.    

```
$ getfacl /usr/bin/passwd
# file: usr/bin/passwd
# owner: root
# group: root
# flags: s--
user::rwx
group::r-x
other::r-x

$ getfacl /tmp
# file: tmp
# owner: root
# group: root
# flags: --t
user::rwx
group::rwx
other::rwx
```

----

Let us discuss a few interesting questions using ps, ls, and permissions.    

Q1. If a program is owned by a root or another user, how a non-root user can run it?       Hint: setUserId() bit.     

A. Follow the commands below and understand the output.   
```
$ ps -eo euser,ruser,suser,fuser,f,comm,label                   <== check a few effective user and real user entries in the listing   
EUSER    RUSER    SUSER    FUSER    F COMMAND         LABEL
root     root     root     root     4 systemd         unconfined
........ 
root     rps      root     root     4 fusermount3     unconfined
.......

$ which fusermount3                                            <== get path of fusermount3   
/usr/bin/fusermount3

$ ls -lrt /usr/bin/fusermount3                                 <== ask ls for permissions on fusermount3  
-rwsr-xr-x 1 root root 35200 Dec 23  2020 /usr/bin/fusermount3    <== notice  s  after -rw, this is SUID bit.   

```
If the SUID bit is set for a program/executable, while running the program, the effective user ID gets updated to the user ID of the owner of the program.   

Now, check the SUID bit for passwd :)    

```
$ ls -lrt /usr/bin/passwd
-rwsr-xr-x 1 root root 59976 Nov 24 17:35 /usr/bin/passwd
```
That's why a non-root user can change a password on Linux, even if passwd is owned by root.    

man says from chmod
```
       For  directories  chmod  preserves set-user-ID and set-group-ID bits unless you
       explicitly specify otherwise.  You can set or  clear  the  bits  with  symbolic
       modes  like  u+s  and  g-s.  To clear these bits for directories with a numeric
       mode requires an additional leading zero like 00755, leading minus like  -6000,
       or leading equals like =755.
```
Note: There are other such programs as well, check using find / -perm /4000  or find /usr -perm -4000   

```
$ find /usr -perm -4000 
/usr/bin/pkexec
/usr/bin/chsh
/usr/bin/passwd
/usr/bin/umount
/usr/bin/chfn
/usr/bin/at
/usr/bin/newgrp
/usr/bin/su
/usr/bin/sudo
/usr/bin/fusermount3
/usr/bin/gpasswd
/usr/bin/mount
/usr/share/code/chrome-sandbox
/usr/lib/polkit-1/polkit-agent-helper-1
/usr/lib/virtualbox/VBoxHeadless
/usr/lib/virtualbox/VBoxSDL
/usr/lib/virtualbox/VBoxNetDHCP
/usr/lib/virtualbox/VBoxNetNAT
/usr/lib/virtualbox/VBoxNetAdpCtl
/usr/lib/virtualbox/VirtualBoxVM
/usr/lib/xorg/Xorg.wrap
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/lib/openssh/ssh-keysign
/usr/sbin/pppd
```

Q2. Can a user see (read) or delete files created by other users under the /tmp directory?         Hint: sticky bit. 

A. Try to understand the output of the commands below:
```
$ ls -ld /tmp
drwxrwxrwt 23 root root 4096 Nov 24 12:19 /tmp                  <== notice  t  instead of x or - this t is for sticky bit 

$ ls -ld /run/lock
drwxrwxrwt 4 root root 100 May 11 18:02 /run/lock
```
If the sticky bit is set for a directory, all files inside this directory can be deleted or moved by the owner of the files, directory owner, or root.    

See if there are other such files or directories like tmp using find / -perm /1000 

```
$ find / -perm /1000 2> /dev/null             <== 2> /dev/null keeps the output quiet and error message free 
/dev/shm
/dev/shm/snap.discord
/dev/mqueue
/var/metrics
/var/crash
/var/lib/BrlAPI
/var/lib/samba/usershares
/var/spool/cron/crontabs
/var/spool/cron/atjobs
/var/spool/cron/atspool
/var/snap/cups/****/tmp
/var/tmp
/usr/share/ppd/custom
/run/lock
/snap/core**/****/run/lock
/snap/core**/****/tmp
/tmp
/tmp/.ICE-unix
/tmp/.font-unix
/tmp/.XIM-unix
/tmp/.X11-unix
/sys/fs/bpf
```

A Red Hat article on [Linux permissions: SUID, SGID and sticky bits](https://www.redhat.com/sysadmin/suid-sgid-sticky-bit).    

Q. Is there a way to avoid accidental file overwrite?    
A. There you go with chattr +a filename and check using lsattr. chattr +a sets the file attribute to append only, no write/overwrite.   
Try protecting your system config files, which do not get auto-updated, using chattr.    

### Linux Capabilities   

Unprivileged or non-root processes can be enabled or disabled for specific tasks or for access to certain resources. They are pretty much permissions for a process.    

You can check the capabilities for a process using    
```
$ getpcaps PID   
```

man capabilities gets this :)     
```
  For  the purpose of performing permission checks, traditional UNIX implementations distinguish two categories of processes:   
  privileged processes (whose effective user ID is 0, referred to as superuser or root), and unprivileged processes (whose
  effective UID is nonzero).  Privileged processes bypass all kernel permission checks,  while  unprivileged processes are
  subject to full permission checking based on the process's credentials (usually: effective UID, effective GID, and
  supplementary group list).   
   
  Starting  with  Linux  2.2, Linux divides the privileges traditionally associated with superusers into distinct units,
  known as capabilities, which can be independently enabled and disabled.  Capabilities are a per-thread attribute.   
```

----

## su and sudo    

su = substitute user, su <user> starts another shell with permissions of <user> specified.      
sudo = superuser do, sudo permits executing command as another user who invoked sudo for any privileged command.     
sudo is for the same user to obtain higher privileges while su is to assume identity of another user.    

Q. Do I really need to have a root password set on Linux? And then, how do I manage things without sharing it with others?     
A. On Ubuntu (and Debian-based systems), you can live without a root password and manage most things using sudo. Instead of sharing the root password with every user (in the lab or office) for admin tasks such as installations and running privileged utilities, sudo is a better alternative. This may not apply to Red-Hat-like systems.      


Q. Is my root password set?    
A. `sudo -i` can be used to acquire the root environment (privileged administrator). On Ubuntu and other Debian-based systems, the root password may not be set or may be locked.    
To check if the root password is set:    
```
rps@eg:~$ sudo -i                 <== get me root environment, if user rps is allowed/configured to do so      
root@eg:~# passwd -S              <== know password status: **P** = usable Password is set, **NP** = Password field is empty, **L** = password is Locked (cannot login).     
root NP 2022-12-08 0 99999 7 -1   <== Password field is empty for root; This is dangerous because an empty password can permit password-less authentication in some contexts.     
root@eg:~# exit
logout

```
Command `passwd -l <user>` can be used to lock the password and `passwd -d <user>` to delete the password. Check entries in /etc/passwd and /etc/shadow around this. Take care while locking or deleting passwords for privileged users.     

Q. On a new debian/Linux installation, I am not able to execute a sudo?    
A. Check if the current user is a member of the sudo group. File /etc/group    


Q. When should I use sudo?    
A. Consider using sudo - while you are executing a privileged operation, on encountering permission denied errors, or on missing or hidden output of some commands. For example:    
```
$ apt remove dnsrecon 
Error: Could not open lock file /var/lib/dpkg/lock-frontend - open (13: Permission denied)
Error: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), are you root?
```

Q. Should I use "su" or "su -" as administrator?     
A. Always use "su -" for a clean substitution to the intended user identity.    
"su -" substitutes the root/target user and creates a login shell and resets much of the environment. It's a complete user substitution.    
"su" existing shell environment is more or less retained and substitutes the user. It's like mimicking a new user environment.    
After su or "su -", you can check `pwd` or `ls -lrt ~/`  and exit after any such operations.    

**Tip**:     
On Ubuntu, you can live without a root password and manage most things using sudo. Instead of sharing the root password with every user (in the lab or office) for admin tasks such as installations and running privileged utilities, sudo is a better alternative.      

** Always ask man => man passwd, man shadow, man sudo, man sudoers, man su, man crypt before making changes**    

As a root user, double-check for any recursive operation.     
This behavior can vary across Linux distributions and versions over the years.    

Related posts:    
[su or sudo](https://askubuntu.com/questions/70534/what-are-the-differences-between-su-sudo-s-sudo-i-sudo-su)    
[su or su -](https://unix.stackexchange.com/questions/7013/why-do-we-use-su-and-not-just-su)    

### Password caching in sudo   

Often, we type the password for commands that require sudo. And then, the same or similar command does not require the password. This suggests that there is some caching of the sudo password or a time limit before the password for sudo is asked again.    

There is one timeout period per user. The start timestamp of the timeout is stored in /var/lib/sudo/ts or /var/run/sudo/ts directory.    

In Ubuntu, it may be 15 minutes. [Referenced discussion](https://unix.stackexchange.com/questions/457995/when-does-it-start-to-count-the-time-limit-set-for-password-caching-in-sudo) and [here is how you can change it](https://www.maketecheasier.com/change-the-sudo-password-timeout-in-ubuntu/).    

One way to check if a sudo password is required is to use sudo -nv, and no output suggests you do not need to enter the password for sudo:   
```
$ sudo -nv
sudo: a password is required
```

----

## Package Manager  

Q. How do I install software on a Linux/Ubuntu/Debian system?    
A. You need a package manager and sufficient privileges to install software. e.g. apt, dpkg, Synaptic, rpm, yum, etc.    

A package manager or software installer helps to install packages or utilities (with binaries or source). Some popular package managers are listed below:     

Ubuntu/Debian/Linux Mint: apt, dpkg    

```
$ apt
apt 3.2.0 (amd64)
Usage: apt [options] command

apt is a commandline package manager and provides commands for
searching and managing as well as querying information about packages.
It provides the same functionality as the specialized APT tools,
like apt-get and apt-cache, but enables options more suitable for
interactive use by default.

Most used commands:
  list - list packages based on package names            <== 
  search - search in package descriptions
  show - show package details                            <== 
  install - install packages                             <== 
  reinstall - reinstall packages
  remove - remove packages                               <== 
  autoremove - automatically remove all unused packages  <== 
  update - update list of available packages             <== 
  upgrade - upgrade the system by installing/upgrading packages    <==
  full-upgrade - upgrade the system by removing/installing/upgrading packages
  history-list - show list of history
  history-info - show info on specific transactions
  history-redo - redo transactions
  history-undo - undo transactions
  history-rollback - rollback transactions
  edit-sources - edit the source information file
  modernize-sources - modernize .list files to .sources files
  satisfy - satisfy dependency strings
  why - produce a reason trace for the current state of the package
  why-not - produce a reason trace for the current state of the package

See apt(8) for more information about the available commands.
Configuration options and syntax is detailed in apt.conf(5).
Information about how to configure sources can be found in sources.list(5).
Package and version choices can be expressed via apt_preferences(5).
Security details are available in apt-secure(8).
                                        This APT has Super Cow Powers.

```
e.g. 
```
sudo apt install locate
```
```
sudo dpkg -i package.deb   <== Debian package archive file    
```

Redhat / Fedora / CentOS / AlmaLinux: dnf    

Arch Linux / Manjaro: pacman     

GUI-based package managers: Synaptic Package Manager, Ubuntu App Center     

----

## Simple web server 

Python provides a one-line HTTP web server and this is one simple way to show files from a directory or local share.   

Note: a) the directory you execute the command from and its sub directories and files are visible, and b) there is no authentication to access this page. Only IP address and web server port are needed.    

```
$ python3 -m http.server 
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
127.0.0.1 - - [03/Feb/2021 23:33:21] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [03/Feb/2021 23:33:31] "GET /myvideos/ HTTP/1.1" 200 -
127.0.0.1 - - [03/Feb/2021 23:33:36] "GET /Downloads/ HTTP/1.1" 200 -
^C 
Keyboard interrupt received, exiting.
```

The web server started above can be opened in a web browser: http://0.0.0.0:8000/ (on the same system) or ip_address:8000 on other systems as well. This page can be opened before you close the server using Ctrl+C.   

Note: In case you are struggling to connect to this web server to access files from another system, check your wired/wireless network or the VLAN you are on. It is likely that in a segmented network, users may not access the resources shared by this http web server.   

----

## Remote login using ssh    

One can log in to a Linux system using   
- local login on a desktop/laptop/server using a username and password. Most convenient :) 
- local login using a bootable USB drive for install/repair.
- remote login using a GUI on VM/server using a username and password. This is slow and rare. 
- remote login using a console/terminal on VM/server. Most preferred. 

To log in to a server or virtual machine remotely from your own Linux system, you can use ssh:    
```
ssh remote_username@remote_server_ip_or_name
```

SSH using a pem file:    
```
ssh -i filename.pem remote_username@remote_server_ip_or_name   
```

SSH ignores a private key file (.pem file) if it is accessible to others. You may need to change the permissions of the pem file (600 or 400) to remove access for other users and to remove the error: "Permissions 0664 for 'filename.pem' are too open."    
```
chmod 400 filename.pem  
```

The default port number to use SSH is 22; this port number can be changed at server side in /etc/ssh/sshd_config for Port config.   

----

## Transfer files using Secure Copy scp   

Using Secure Copy or scp, we can transfer files to and from local to remote systems. Underneath, scp uses the SFTP protocol over an ssh connection for data transfer, and authentication and provides the same security as a login session.    

```
scp SOURCE DESTINATION    

scp  path-of-local-file-or-dir  user@remote-system:/path-to-remote-file-or-dir     <== local to remote 

scp  user@remote-system:/path-of-remote-file-dir  path-of-local-file-or-dir        <== remote to local 

scp -i filename.pem path-of-local-file-or-dir  user@remote-system:/path-to-remote-file-or-dir

scp -i filename.pem user@remote-system:/path-of-remote-file-dir  path-of-local-file-or-dir
```

While writing to the target location, make sure there is no file with the same name. It may get overwritten.   

scp -p  ==> **p**reserves modification times, access times, and file mode bits from the source file.   
scp -P  ==> **P**ort to connect to on the remote host.   

----

## Get files using wget 

You can download files or documentation with many files using **wget**. This is very much like your own web-doc-ripper!   

```
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent https://permissiondeveloper.android.com/reference/packages   
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent https://permission.site    
```

----

PART-2    

## Processes   

### `ps`

Use the `ps` command with options -aef or -aux and grep for user or other strings.    

ps -aef shows the USER running the process, the PID of the process, the parent process ID, the timestamp of starting the process, and the command used to start the process.    

```
ps
ps -aef 
ps -aef | grep $USER 
```

Take a closer look at the ps output, notice the process ID (PID) and parent process ID (PPID).    
PID 0 (swapper) is not listed under the ps output. You see PPID 1 (init/systemd) and 2 (kthreadd) a lot more often.    
```
$ ps -aef 
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 Oct30 ?        00:00:40 /sbin/init splash
root           2       0  0 Oct30 ?        00:00:00 [kthreadd]
root           3       2  0 Oct30 ?        00:00:00 [pool_workqueue_release]
systemd+    1054       1  0 Oct30 ?        00:00:56 /usr/lib/systemd/systemd-oomd
root           4       2  0 Oct30 ?        00:00:00 [kworker/R-rcu_g]
root           5       2  0 Oct30 ?        00:00:00 [kworker/R-rcu_p]
root           6       2  0 Oct30 ?        00:00:00 [kworker/R-slub_]
root           7       2  0 Oct30 ?        00:00:00 [kworker/R-netns]
root           9       2  0 Oct30 ?        00:00:00 [kworker/0:0H-events_highpri]
root          12       2  0 Oct30 ?        00:00:00 [kworker/R-mm_pe]
..............
systemd+    1055       1  0 Oct30 ?        00:00:28 /usr/lib/systemd/systemd-resolved
root        1056       1  0 Oct30 ?        00:00:01 /sbin/auditd
systemd+    1059       1  0 Oct30 ?        00:00:00 /usr/lib/systemd/systemd-timesyncd
root        1283       1  0 Oct30 ?        00:00:05 /usr/libexec/accounts-daemon
avahi       1295       1  0 Oct30 ?        00:00:06 avahi-daemon: running [eg.local]
root        1296       1  0 Oct30 ?        00:00:00 /usr/sbin/cron -f -P
```

PID 0 is known as the swapper (also referred to by the nicknames sched and idle). It is not a normal user-mode process; it is rather part of the kernel.    

[Advanced] Using bpftrace, we can see that swapper exists, in fact, one per logical CPU.    
```
$ sudo bpftrace -e 'kfunc:hrtimer_wakeup { printf("%s:%d\n",curtask->comm,curtask->pid); }'
[sudo] password for rps: 
Attaching 1 probe...
swapper/2:0
swapper/0:0
swapper/7:0
swapper/6:0
swapper/5:0
swapper/3:0
swapper/2:0
swapper/6:0
```
See the [referenced post](https://medium.com/@boutnaru/the-linux-process-journey-pid-0-swapper-7868d1131316).    

### `top`

The `top` command:    
- For a real-time view of a running Linux system, use the `top` command to display Linux processes with PID, CPU, and memory usage, accumulated CPU time since starting the processes, etc. It is interactive, and the output gets updated dynamically.
- To get a point-in-time view from the top at any instant, use `top -bn1`, and this is helpful in quiet scripts.    
- To sort output from the top (by %MEM, %CPU, TIME+) using -o and the required sort option. 

```
$ top -bn1 -o %MEM | head -n 15                       <== Find memory hungry processes 

top - 10:04:04 up 7 days, 17:07,  1 user,  load average: 1.79, 0.90, 0.58
Tasks: 382 total,   1 running, 381 sleeping,   0 stopped,   0 zombie
%Cpu(s):  1.1 us,  1.1 sy,  0.0 ni, 97.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st 
MiB Mem :  15395.3 total,   1763.7 free,   7009.4 used,   7635.7 buff/cache     
MiB Swap:  31250.0 total,  31168.0 free,     82.0 used.   8385.9 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  66308 rps       20   0 1408.4g 866944 150488 S   0.0   5.5  24:36.72 chrome      <== 
   6520 rps       20   0   33.0g 579860 317184 S   0.0   3.7  91:25.91 chrome      <== 
   5285 rps       20   0 2484732 537208  53760 S   0.0   3.4   1:55.39 xdg-des+    <== 
 102794 rps       20   0 1414.9g 460224 143296 S   0.0   2.9   5:24.43 chrome
 100520 rps       20   0 1408.4g 446384 156256 S   0.0   2.8   8:53.99 chrome
  38034 rps       20   0 1408.4g 411792 155632 S   0.0   2.6  13:46.40 chrome
  27310 rps       20   0 1408.5g 400288 164524 S   0.0   2.5  40:17.65 chrome
   4657 rps       20   0 4880596 349860  76108 S   0.0   2.2  70:46.71 gnome-s+
```

```
$ top -bn1 -o %CPU | head -n 15                       <== Find CPU hungry processes

top - 10:06:29 up 7 days, 17:09,  1 user,  load average: 0.40, 0.70, 0.55
Tasks: 379 total,   1 running, 378 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  1.2 sy,  0.0 ni, 98.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st 
MiB Mem :  15395.3 total,   1743.1 free,   7029.3 used,   7619.6 buff/cache     
MiB Swap:  31250.0 total,  31168.0 free,     82.0 used.   8365.9 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  38118 rps       20   0 1408.4g 182600 125344 S  10.0   1.2  15:32.72 chrome     <==
 192799 rps       20   0   14496   5632   3584 R  10.0   0.0   0:00.01 top        <== top itself can hog CPU 
      1 root      20   0   25104  16040   9460 S   0.0   0.1   0:19.79 systemd
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.28 kthreadd
      3 root      20   0       0      0      0 S   0.0   0.0   0:00.00 pool_wo+
      4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
      5 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
      6 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker+
```
Tip: top itself can hog CPU time; that's why you should avoid using top on production Linux systems, same as WRKACTJOB on iSeries.    

```
$ top -bn1 -o TIME+ | head -n 15                       <== Find CPU Time consumed processes since last reboot 

top - 10:04:14 up 7 days, 17:07,  1 user,  load average: 1.51, 0.87, 0.58
Tasks: 382 total,   1 running, 381 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2.4 us,  1.2 sy,  0.0 ni, 96.4 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st 
MiB Mem :  15395.3 total,   1780.1 free,   6993.0 used,   7635.6 buff/cache     
MiB Swap:  31250.0 total,  31168.0 free,     82.0 used.   8402.3 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   6520 rps       20   0   33.0g 579452 317184 S   0.0   3.7  91:25.93 chrome       <== 
   6568 rps       20   0   33.2g 232116 108576 S   0.0   1.5  88:09.67 chrome       <== 
   4657 rps       20   0 4880580 349860  76108 S   0.0   2.2  70:46.85 gnome-s+     <== 
   4469 rps       20   0  751420  78640  23176 S   0.0   0.5  47:04.41 Xorg
  27310 rps       20   0 1408.5g 400288 164524 S   0.0   2.5  40:17.66 chrome
  66308 rps       20   0 1408.4g 866944 150488 S   0.0   5.5  24:36.72 chrome
  38118 rps       20   0 1408.4g 182600 125344 S  10.0   1.2  15:28.51 chrome
    330 root     -51   0       0      0      0 S   0.0   0.0  15:21.82 irq/182+
```
Interesting: Try pressing any arrow key while the top is on.   

### htop  

`htop` is an interactive process viewer. In comparison with top, `htop` allows to scroll freely and use column based filters to sort the process view. Because it is an ncurses-based utility, its [screen text output](https://github.com/rks101/eglinux/blob/main/docs/htop.png) cannot be pasted here.    


----

## Process Memory Layout 

Process Memory and Virtual Memory are very interesting topics in the OS lab. They help to visualize virtual memory, process layout, shared libraries, and other objects.    

In Linux, /proc pseudo-filesystem can be used as an interface to kernel data structures to see process address space, memory mappings, the stack of a process, etc. Do spend some time with `man proc` to read about proc interface.    

Regarding pseudo-filesystem, try to check the storage space consumed by /proc using du -hs command.    
```
du -hs /proc  2> /dev/null    
```

To see all files related to a process with PID = $$  
``` 
ls -lrt /proc/$$ 
```

Now, check process virtual memory mappings:   
```    
cat /proc/$$/maps 
```

And the symbolic trace of the process's kernel stack for process $$:  
```
cat /proc/$$/stack
```

You can check cmdline, status, limits files for a process using proc.    

Using the output of the above commands, convince yourself that you can visualise the kernel stack, heap, and text segment of a process using virtual addresses and the output. Also, see /lib/x86_64-linux-gnu/lib*  files and other shared libraries.  
In the above example, replace $$ with a process ID you are interested in.  

Next you should try out:   
```
cat /proc/self/maps
```
Here is a link to [understand the output](https://www.baeldung.com/linux/proc-id-maps), almost line by line.   


What shared objects/libraries are used by a program? 

```
$ ldd <program>
$ ldd /bin/bash
$ ldd /bin/ls
$ ldd /usr/bin/python3.8 
```

Q. In the process memory layout seen using maps, code, heap, stack, and shared libraries, all these memory regions are fine. What are these two vdso and vsyscall memory regions?     
A. [vdso and vsyscall](https://www.baeldung.com/linux/vdso-vsyscall-memory-regions)     

Q. Where and how to learn more about /proc?   

A. One of the best ways to understand virtual memory and process memory layout: [Cheese on /proc](https://www.kernel.org/doc/Documentation/filesystems/proc.txt)   

[procmap](https://github.com/kaiwan/procmap)     

[Kernel docs on VM map with 5-level page table](https://www.kernel.org/doc/Documentation/x86/x86_64/mm.txt)     

Q. What is the maximum memory (RAM) supported on a 64-bit system?    
A. The answer lies in the OS, architecture (32-bit vs 64-bit), and paging levels.    
Helpful readings: [1](https://www.compuram.de/blog/en/how-much-ram-can-be-addressed-under-the-current-32-bit-and-64-bit-operating-systems/)    

Q. Why is kcore file so large on my system? even larger than disk space?    
A. /proc/kcore is a virtual map and nothing physical about it. This is infact true for many things in /proc. [See also](https://stackoverflow.com/questions/21170795/proc-kcore-file-is-huge)    

One can set or display kernel parameters for the currently booted kernel. You would like to know what values you set before you set them :)    

```
$ cat /proc/cmdline 
BOOT_IMAGE=/boot/vmlinuz-6.2.0-39-generic root=UUID=d56a27d6-0a3c-40a1-b85f-b4fa53bff998 ro quiet splash vt.handoff=7
```

---- 

## Process Creation  

TODO: Introduce fork(), vfork() for process creation and execl() for execution.    

TODO: Introduce orphan and zombies processes.    

There is a lot more to learn about process:    
- process state
- address space
- PID, PPID
- parent/child relationship
- process credentials
- open file descriptors
- scheduling
- virtual memory
- kernel/user transition

---- 

## Process Termination 

The command `kill` can be used to send a signal, including the termination signal (TERM).     

```
$ kill -9 pid     <== kill will send a signal SIGKILL (9) to pid     
```
-9, -SIGKILL, -KILL serve the same purpose.    

```
$ kill -9 -1
```
Note: In Linux, a negative PID has special process-group semantics, while -1 means sending the signal to processes the caller is permitted to signal, with kernel exclusions.     

To list all signals that kill can send:   
```
$ kill -l
 1) SIGHUP	 2) SIGINT	 3) SIGQUIT	 4) SIGILL	 5) SIGTRAP
 6) SIGABRT	 7) SIGBUS	 8) SIGFPE	 9) SIGKILL	10) SIGUSR1
11) SIGSEGV	12) SIGUSR2	13) SIGPIPE	14) SIGALRM	15) SIGTERM
16) SIGSTKFLT	17) SIGCHLD	18) SIGCONT	19) SIGSTOP	20) SIGTSTP
21) SIGTTIN	22) SIGTTOU	23) SIGURG	24) SIGXCPU	25) SIGXFSZ
26) SIGVTALRM	27) SIGPROF	28) SIGWINCH	29) SIGIO	30) SIGPWR
31) SIGSYS	34) SIGRTMIN	35) SIGRTMIN+1	36) SIGRTMIN+2	37) SIGRTMIN+3
38) SIGRTMIN+4	39) SIGRTMIN+5	40) SIGRTMIN+6	41) SIGRTMIN+7	42) SIGRTMIN+8
43) SIGRTMIN+9	44) SIGRTMIN+10	45) SIGRTMIN+11	46) SIGRTMIN+12	47) SIGRTMIN+13
48) SIGRTMIN+14	49) SIGRTMIN+15	50) SIGRTMAX-14	51) SIGRTMAX-13	52) SIGRTMAX-12
53) SIGRTMAX-11	54) SIGRTMAX-10	55) SIGRTMAX-9	56) SIGRTMAX-8	57) SIGRTMAX-7
58) SIGRTMAX-6	59) SIGRTMAX-5	60) SIGRTMAX-4	61) SIGRTMAX-3	62) SIGRTMAX-2
63) SIGRTMAX-1	64) SIGRTMAX	
```

Q. What are the signals that cannot be caught, blocked, or ignored in user space?   
A. SIGKILL and SIGSTOP. Because the kernel is configured to do it.    
[Related post](https://stackoverflow.com/questions/35569659/the-signals-sigkill-and-sigstop-cannot-be-caught-blocked-or-ignored-why)    
 
Q. What happens when you type Ctrl+C, or Ctrl+Z on the bash terminal?     
A. Ctrl+C sends SIGINT to terminate the foreground process while Ctrl+Z sends SIGTSTP signal to suspend or stop the process. [A longer answer](https://medium.com/@jayeshsaini820/what-happens-when-you-press-ctrl-c-and-ctrl-z-60003c0f435c).    

Note:- Ctrl+D is not a signal. Ctrl+D is an end-of-file (EOF) marker for standard input when you reading input.    

Q. [Interesting] Is Divide-by-Zero (DBZ or DIV0) a hardware or software interrupt?     
A. This question is interesting, and you may find different answers. First, mathematics does not define division by zero. Think about zero partitions of a 12.4-meter pipe. Can you have zero partitions and then create a whole from these zero partitions?    

Programming languages like C/C++ do not explicitly define the outcome of such arithmetic. In the C++ specification, it is left as Undefined behaviour.   

In the Linux kernel for the x86 architecture, there is a trap handler function to send the SIGFPE signal for such a division.    

A few opinions on DBZ: [1](https://stackoverflow.com/questions/21852270/number-divide-by-zero-is-hardware-exception) , [2](https://www.sysnet.ucsd.edu/~voelker/class/cse120/signals.html) , [3](https://stackoverflow.com/questions/23878400/how-processor-handles-case-of-division-by-zero) , [4](https://stackoverflow.com/questions/13563688/divide-by-zero-exception-handling-in-linux) , [5](https://ee.usc.edu/stochastic-nets/docs/divide-by-zero.pdf). 

Results or penalties of a DBZ scenario can be catastrophic. Therefore, researchers emphasize the verification of DBZ properties, arithmetic overflows, and like.    

Also, check this answer on gen AI tools and repeat on different days.     

----

## Operators on commands 

&   <== run a process in background, do not wait for it to finish     
&&  <== run command1 AND command2, command2 is executed if, and only if, command1 returns an exit status of zero (success).    
||  <== run command1 OR command2, command2 is executed if, and only if, command1 returns a non-zero exit status.    
bg  <== run a process in background    
fg  <== bring the process in foreground that was back-grounded, or suspended using ^Z    

A command or sequence of commands in shell, can be terminated by ';', '&', or newline <Enter key>.   

If a command is terminated by the control operator ‘&’, the shell executes the command asynchronously in a subshell. This is known as executing the command in the background, and these are referred to as asynchronous commands. The shell does not wait for the command to finish, and the return status is 0 (true).   

Commands separated by a ‘;’ are executed sequentially; the shell waits for each command to terminate in turn. The return status is the exit status of the last command executed.   

AND and OR lists are sequences of one or more pipelines separated by the control operators ‘&&’ and ‘||’, respectively. AND and OR lists are executed with left associativity.

e.g. 
code &   <== run code IDE in the background, and continue the bash, do not wait for it    
sudo apt update && apt upgrade    <== run both apt update and apt upgrade, if apt update succeeds    

---- 

## Scheduling jobs 

Cron jobs come to the rescue when scheduling jobs, taking backups, or running scripts at a defined frequency.     

Relevant file: /etc/crontab is a system-wide configuration file used to schedule every minute, hourly, daily, monthly, and weekly jobs to be run by a user and scripts to execute.    

To make an entry, you should be familiar with the columns in the crontab file. The first five columns define job frequency, followed by the user name and the command to be executed.    

```
$ cat /etc/crontab 
# /etc/crontab: system-wide crontab          <== This is for system-wide cron jobs 

SHELL=/bin/sh
# You can also override PATH, but by default, newer versions inherit it from the environment
#PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name command to be executed
17 *	* * *	root	cd / && run-parts --report /etc/cron.hourly
25 6	* * *	root	test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.daily; }
47 6	* * 7	root	test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.weekly; }
52 6	1 * *	root	test -x /usr/sbin/anacron || { cd / && run-parts --report /etc/cron.monthly; }
#
0,10,20,30,40,50 *    * * *	rps	cd /home/rps/lsav && touch a.out            <== every 0,10,20,30,40,50th minute, update timestamp of /home/rps/lsav/a.out, initially create it, if it does not exist.    
00 7,13,19    * * *	root	cd /home/eg/backup && ./run_backup.sh             <== every day 7:00 am, 1:00 pm, 7:00 pm, execute script /home/eg/backup/run_backup.sh to take backup      
```

Note: /etc/crontab is a global system-wide cron job scheduler. It contains a user option in the entry. Remember syntax as:    
Min Hr DoM Mth DoW user command     
00 00 01 01 * root { cd / && echo "Happy New Year!" > greetings.txt }     

Note: There is another option to schedule jobs using `crontab -e`, which is available by default for the current logged-in user. Option -u can be used to specify another user's crontab subject to privileges.   
```
crontab -e -u rps
```

Also refer: [Cron periodic config](https://docs.freebsd.org/en/books/handbook/config/#cron-periodic)     

### nohup for unattended or uninterrupted execution  

When running a command in the terminal, it stops upon closing the terminal or disconnecting the remote session (SSH). Suppose the command was executed interactively (sudo apt update, sudo apt upgrade); now the exit status may be unknown.    

`nohup` (no hang up) causes the invoked command to ignore SIGHUP signal and handles terminal output appropriately, thereby helping in interactive command execution. e.g.    

To run a bash script to back up resources:   
```
nohup bash backup.sh    
```
To run a system update that can run longer, uninterrupted, and may remain unattended   
```
nohup sudo apt upgrade   
```

----

## getent    

Using `getent`, user can get entries for users (/etc/passwd file), groups (/etc/group file), hosts, networks, protocols, rpc, services, etc.    

```
getent passwd 
getent group 
getent ahosts 
getent networks
getent protocols
getent rpc
getent services
```

----

## vi editor    

On your system/distribution, vi or vim (vi improved) may be installed. You can invoke this powerful editor either by vi or vim.   

The vi editor has two modes:    
1. Command mode (for navigating and issuing commands) and 
2. Insert mode (for editing files in a buffer).

In insert/edit mode:    
- vi filename.txt, then use **i** to insert at any place in the buffer, and **a** to append next to the current place of the cursor. 
- In insert mode, type anything to add content to the buffer and liberally use **Escape** key to toggle between insert and command mode. 
- Syntax highlighting is available for many programming languages. 

Navigation in command mode:    
-  w → jump forward by a word or punctuation 
-  b → jump backward by a word or punctuation 
-  0 → jump to start of the line 
-  $ → jump to the end of the line
-  Left or Right arrow key takes you left or right by one character
-  Up or Down arrow key takes you up or down by one line   
-  :1 → go to the first line or beginning/top of the file (1,1 position)  
-  G (shift+ **g**) → go to the last line or to the bottom of the file, be careful for very large files 
-  :n → go to the nth line in the file/buffer  
-  ctrl+f → Forward one screen 
-  ctrl+b → Backward one screen 
-  dw → delete a word
-  d$ → delete from the cursor to the end of the line
-  d0 → delete from the cursor to the beginning of the line
-  Note: changes done to the buffer in the command mode are not yet saved. You need to explicitly save or discard the buffer. 


Save, Search, or Replace text in command mode:          
- :w to save, :wq to save and exit, :q! to exit without saving the file (discard the changes to the buffer)    
- search using **/** followed by a search string, then use ctrl+f to go forward (page down) and ctrl+b to go backward (like page up).     
- :%s/SRC/TGT/g to search SRC and replace all occurrences with TGT    
- :%s/SRC/TGT/gc to search SRC and confirm to replace an occurrence of SRC with TGT    

Copy, Paste, or Delete lines in command mode:    
- nYY - copy/yank n lines from the current line    
- p - paste after the current line    
- P (shift + p) to paste above the current line     
- nDD - delete n lines from the current line   

Interesting:    
- . (dot) to repeat the immediate previous command
- u - undo the previous task    
- Ctrl + r → redo    
- cw in command mode to change a word, note that this takes you into insert mode   

Q. How to copy a block of text and paste it elsewhere? Refer to the block copy in the vi editor.     
A. This is actually an assignment.    

Q. How to remove ^M (a single control character) in a file at the end of each line? When files are transmitted across operating systems, this may happen.    
A. In command mode inside the vi/vim editor, :%s/^M//g          <== To type ^M there, ctrl+v followed by ctrl+m or any other such character. This is cool.   

[vim adventures game](https://vim-adventures.com/)     

[Little history and an opinion on vi](https://medium.com/@eddiec76/i-have-opinions-3a2c0af1e1ad)     

Emacs is another great editor of choice and involves some learning curve.    

----

## Input Output redirection     

Let us get some clarity over:    
a) what is difference in usage of echo and cat?    

b) what is difference between pipe and input/output redirection?    


**Gyan**: There are three standard file descriptors (or streams): standard input (stdin, 0), standard output (stdout, 1), and standard error (stderr, 2).   

Generally, everything we type is read from standard input (stdin), typically from the keyboard. Input can also be generated through other input devices, such as a mouse or trackpad. Both standard output (stdout) and standard error (stderr) are generally displayed on the console/terminal.    

In Linux, these standard file descriptors can be accessed through /dev/std*, which are symbolic links to the corresponding file descriptors under /proc/self/fd/.   

```
$ ls -lrt /dev/std* 
lrwxrwxrwx 1 root root 15 Aug  1 15:25 /dev/stdin -> /proc/self/fd/0  
lrwxrwxrwx 1 root root 15 Aug  1 15:25 /dev/stdout -> /proc/self/fd/1 
lrwxrwxrwx 1 root root 15 Aug  1 15:25 /dev/stderr -> /proc/self/fd/2 
```

We can redirect output or input as below (using double quotes because of markup syntax side-effect) :    

- ">"  redirect output     
- ">>"  append to redirected output     

- "2>" redirect error     
- "2>>" append to redirected error (not required)    

- "<" redirect input    
- "<<" used as a "here-document" in shell syntax and consumed by cat command     
e.g., `cat << END`  (read the following text till you type the delimiter END)     

- "2>&1" redirects stderr and stdout to the same destination     

When desired to suppress the noise of command output, stdout and stderr can be merged:     
```
locate canary > output.txt 2>&1          <== locate command may generate many permission errors, and this redirection makes it quiet. 
```

Shell scripts use an even quieter way to discard stdout and stderr:    
```
command_goes_here > /dev/null 2>&1        <== /dev/null eats everything; super cool and quiet. Always test it once and then go quiet.    
```

Note: Using error and output redirection 2>&1 informs bash to have standard output (file descriptor 1, that is, to the terminal or a file) redirected to the same place to which standard error (file descriptor 2) is being sent.   

Caution: stdout and stderr can both be redirected or piped using 2>&1; however, there is a difference in how they are used.    
```
command > file.txt 2>&1         <== works fine, you can use /dev/null in the end    
command 2>&1 | another_command  <== works fine   
command 2>&1 > file.txt         <== this does not work, hence take caution   
```

Caution: Output redirection can permanently delete content. Therefore, be cautious when using '>' to redirect output. Now, what about this command? cat file.txt > file.txt.  As a best practice, you should not attempt to read from and redirect to the same file, even if it is syntactically possible.   

Tip: Storage is almost full (due to content or excessive logging after an error), and even rm is not working. Now, how to empty a large file when rm is not working?    
```
>large_file.tar    
```
This will empty large_file.tar; please note that you should know the path of the large file. This option is more handy than any type of cat, echo, or rm, and is less bulky than buffer operations.    

----

## View file content 

### `cat` 

`cat` command is used to concatenate or display file content.    
```
cat file1 file2 file3        <== view multiple files, content is appended one after the other    
cat -n program.c             <== view file with all lines numbered    
cat -ns program.c            <== view file with all lines numbered, remove multiple empty lines     
cat -bn program.c            <== view file with all non-empty lines numbered     
cat file1 file2 >> newfile   <== merge two files into a new file using output redirection    
```

Q. `history` command prints the command history saved. Why `cat history` does not work? It errors out with file not found!    
A. Okay, `cat` works with files. So, `cat history` looks for a file called history in the current directory. This is true for any other commands as well. Remember cat works with files.     

Instead try these:    
```
history > ab_tak_history.txt    <== dump or redirect `history` output into a file    
cat ~/.bash_history             <== show output of saved history inside file ~/.bash_history    
cat -n ~/.bash_history          <== show output with lines numbered, similar to `history` command 
```

Q. What about `tac filename` ?    
A. Accidentally, stumbled upon this tac command, and surprising it is a valid command. It does print contents of a file from the last line, one line at a time. So, it is a kind of reverse cat :)    

**About large files**    
Try: Open a terminal and type `cat some_large_filename` , make sure file size in tens of MBs or more. Now see top output in another terminal. What do you see under %CPU, %MEM columns? With cat, it appears a bulky operation.     

Tip: `cat filename` outputs everything on the screen (which can be too much for large files). Take care while using cat command output in scripts for processing large files.     

When dealing with large files (logs, backups, datasets, language models), it may be necessary to view specific portions of the files.    


### `more` and `less`  

`more` and `less` can be used to view portions of file content. They are often used with pipe (|).    

```
`more`     <== show file contents on the terminal, can search and navigate forward (ctrl+f) and backward (ctrl+b)    
`less`     <== file contents, does not echo on terminal, faster to load for large files    
           <== use /pattern to search a pattern, Page Up/Down, or spacebar to move in the file,   
           <== view multiple files, use :n to next file and :p to go to the previous file     
           <== use v to open file in default editor nano/vim, exit from editor will take you back to the less session     
           <== use q to come out of the less session.    
```

e.g. 
```
ls -lR ~/ | more
ls -lR ~/ | less
cat data.csv | less 
```

Actually, less is more (powerful), with options available.    


### `head` and `tail`   

`head`     <== show starting lines of a file, default 10 lines from the start     
`tail`     <== show last part/lines of a file, default 10 lines from the end    

`tail -n +15 file`  <== show file content from line number 15 to the end    

`tail -f`  <== show last part/lines of a file that is getting updated, like logs, e.g.,   
```
tail -f /var/log/syslog     
```

Q. A file has n lines. How can one view (show on the terminal) lines from n1 to n2, while n1 < n2 <= n ? Hint: Use head and tail commands.    
A. Remember head prints from the top while tail from the bottom and tail has a option to output from a specific line.    
```
head -95 id_name.txt | tail -n +91      <== without counting the line difference :) 
```
or
```
tail -n +91 id_name.txt | head -5       <== by counting the line difference :( 
``` 

----

## xargs 

`xargs` reads items from the standard input or output from other commands, delimited by blanks or newlines, and executes the command (default is echo).   

```
seq 1 10 | xargs  
```

xargs is often used with find.   

```
$ sudo find /var/log/ -type f -name "*.log" | xargs grep -l "Network"
grep: /var/log/boot.log: Permission denied
grep: /var/log/osquery/osqueryd.results.log: Permission denied
/var/log/dist-upgrade/apt-term.log
grep: /var/log/ntopng/ntopng.log: Permission denied
/var/log/teamviewer15/TeamViewer15_Logfile.log
/var/log/teamviewer15/TeamViewer15_Logfile_OLD.log
```
Note: In the above example, `sudo` applies to `find`, not automatically to the `grep` process launched by `xargs`    

Note on filenames with xargs: If a filename contains spaces, newlines, quotes, or backslashes, the default xargs parsing can split it incorrectly. Modern robust practice is:    
```
find ... -print0 | xargs -0 ...
```

Repetition with seq   
```
seq 5 | xargs -I {} curl -s https://mywebsite.ac.in 

seq 3 | xargs -I {} xdg-open https://mywebsite.ac.in
```
[A few more ways to use seq](https://www.howtogeek.com/practical-ways-to-use-the-linux-seq-command/)    

----

## File archival and compression     

zip, unzip, gzip, gunzip - are used to create and extract zip archives.   

tar - can be used create an archive and then invoke compression such as gzip, bzip2, or xz.   

```
zip -r archive.zip archive         <== compress and create a package   
unzip archive.zip                  <== list (-lv) and extract the compressed file created by zip  

zipinfo  json.zip                  <== compressed, uncompressed size, compression ratio, files inside zip

gzip                               <== gzip uses DEFLATE, which combines LZ77-style compression with Huffman coding.  
gunzip                             <== list (-lv) and extract the compressed file created by zip, gzip 

zcat -l compressed_file.zip        <== shows compressed, uncompressed size, and compression ratio 

tar -cvf logs.tar logs             <== create tar ball (file) 
tar -tvf logs.tar                  <== list (-tv) contents of tar ball (file) 
tar -xvf logs.tar                  <== extract tar ball (file)  

tar -zcvf logs.tar.gz logs         <== create tar ball in .tar.gz format or .tgz 
tar -ztvf logs.tar.gz              <== list (-tv) contents of tar ball in .tar.gz format
tar -zxvf logs.tar.gz              <== extract tar ball in .tar.gz format

tar -jcvf logs.tar.bz2 logs        <== create tar ball in .tar.bz2 format (bzip2 compression) 
tar -jtvf logs.tar.bz2             <== list (-tv) contents of tar ball in .tar.bz2 format
tar -jxvf logs.tar.bz2             <== extract tar ball in .tar.bz2 format

tar -Jcvf logs.tar.xz logs        <== create tar ball in .tar.xz format (LZMA compression)   
tar -Jtvf logs.tar.xz             <== list (-tv) contents of tar ball in .tar.xz format
tar -Jxvf logs.tar.xz             <== extract tar ball in .tar.xz format

xz -k logs                       <== xz is a general utility to compress, list, and decompress archives
xz -lv logs.xz                   <== list contents of .xz file 
xz -dk logs.xz                   <== decompress .xz file, and keep opriginal 
```
v - verbose output    
f - archive file    
z/j/J - to define compression     
The options above may change, though it gets easier to remember them this way.    

Note: Linux kernel (kernel.org) uses .tar.xz format to archive kernel releases and compress using XZ.    

----

## Git 

Install `git`, one of the best version control system for source code, documentation, etc. Other change management systems or version control systems used are: cvs, svn, mercurial, Aldon CMS (on iSeries), etc.     

```
$ git
usage: git [-v | --version] [-h | --help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--no-lazy-fetch]
           [--no-optional-locks] [--no-advice] [--bare] [--git-dir=<path>]
           [--work-tree=<path>] [--namespace=<name>] [--config-env=<name>=<envvar>]
           <command> [<args>]

These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   restore    Restore working tree files
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   diff       Show changes between commits, commit and working tree, etc
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   backfill   Download missing objects in a partial clone
   branch     List, create, or delete branches
   commit     Record changes to the repository
   merge      Join two or more development histories together
   rebase     Reapply commits on top of another base tip
   reset      Set `HEAD` or the index to a known state
   switch     Switch branches
   tag        Create, list, delete or verify tags

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
See 'git help git' for an overview of the system.

```

----

## Shell Scripting    

Shell scripting provides a convenient way to automate system administration, software development, and routine tasks on Unix-like operating systems. Bash is one of the most widely used Unix shells and scripting languages.   

Create a simple script:   
```
#!/usr/bin/env bash

echo -e "Hello! \nA simple script to output Hello...\n"
```

Grant executable permissions to a script:   
```
chmod a+x hello.sh     
```
Note: Granting executable permissions using `chmod 755 hello.sh` is not same as `chmod a+x hello.sh`.   

Execute a bash script:    
```
./hello.sh        <== execute a script in a child process or sub-shell 
```

Q. Do you want to read what these mean?  :() {  : | :&  }; :   
A. See the [bash page](bash/README.md)     

Here are some good scripts:     
/usr/share/bash-completion/bash_completion     

----

## regex     

Regular expressions can be used with bash:    
- on the command line using "grep -E " or egrep 
- inside a bash script using conditional expressions [[ ]] and =~ for match
- grep inside if conditions using: if grep -E "regex_pattern" "variable_value" ; then _____ fi 
- using sed '/pattern/action' 
- using awk
- inside vi editor in command mode, e.g.  :%s/SRC/TGT/g   

[Regular Expressions](https://computing.stat.berkeley.edu/tutorial-using-bash/regex.html)    
[regex with grep](https://www.cyberciti.biz/faq/grep-regular-expressions/)    
[Regular Expressions specs from Open Group](https://pubs.opengroup.org/onlinepubs/9799919799/nframe.html)    

Do not miss:    
```
man regex    
info regex    
```

There is a nice reading on: globbing pathnames using `man 7 glob`    

Familiarize with wildcard matching, character classes, ranges, and complement for exclusion and ranges. With regex, this gets a lot clearer.   

Regex vocabulary     
- Wildcards:
	- \*  -  any number of characters or occurrences
	- \+  -  one or more occurences 
	- ?  -  exactly one character
 	- . -  one character, outside character classes 
	-  \[  \]  - constrain search to defined characters    
	- \[^ \]  - constrain search to exclude characters, not this will not work in a regex
 	- Note: To literally match special characters, or those part of regex syntax, escape with a backslash, e.g. \\*, \\. 
    
- Anchors:
	- ^ - match begins with 
 	- $ - match ends with

- Character classes: 
	- \d or [0-9] for Arabic digits 
 	- \D or [^0-9] for non-digits 
  	- \w - alphanumeric characters (letters and digits) and underscore 
  	- \W - non-alphanumeric characters and underscore 
  	- \s - white-spaces (space, tab, newline, all non-printable escape sequences) 
  	- \S - non-white-space characters 

- Frequency or repetitions:
	- {n} - match repeat n times
 	- {m, } - match at least (minimum) m times
	- { ,n} - match at most (maximum) n times
 	- {m,n} - match at least (minimum) m and at most (maximum) n times, both included


During learning and practice, use [regex101](https://regex101.com/) to check for regex matching the patterns.    

----

## xdg-open 

You may have come across the xdg-open message when starting or joining a conference call/meeting from a browser link to a specific meeting application. It can be visible when you click a link on the website menu and that menu does not have an actual target link.    

From the man page of xdg-open:   
xdg-open is a Linux command to open a file or URL in the user's preferred application. xdg-open supports file, ftp, http, and https URLs.   

e.g. open a web page    
```
$ xdg-open 'http://www.freedesktop.org/'
$ Gtk-Message: 11:56:17.079: Not loading module "atk-bridge": The functionality is provided by GTK natively. Please try not to load it.
Opening in existing browser session.
```
TODO: add image of browser pop-up showing xdg-open message   

----

## File conversion 

### File format conversion   
Image file format conversion can be done using convert (ImageMagick).    

#### Resizing image files:   
Identify and resize an image file by pixel resolution or % reduction using convert    

```
$ identify T1_sig.jpeg 
T1_sig.jpeg JPEG 1600x574 1600x574+0+0 8-bit sRGB 45273B 0.000u 0:00.000

$ convert -resize 25% T1_sig.jpeg T1_sig_25p.jpeg                 <== reduce to 25% (this is different from by 25%)  

$ identify T1_sig_25p.jpeg 
T1_sig_25p.jpeg JPEG 400x144 400x144+0+0 8-bit sRGB 3737B 0.000u 0:00.000
```

#### Resizing PDF files    
Use pdfinfo to know the PDF file attributes.    

For PDFs, Ghost Script provides one of the best compression outputs using the ebook (150 dpi) setting    
```
$ gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/ebook -dNOPAUSE -dQUIET -dBATCH -sOutputFile=JUGGLED_Text_screen.pdf JUGGLED_Text.pdf
```
or screen (72 dpi) that is even smaller    
```
$ gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/screen -dNOPAUSE -dQUIET -dBATCH -sOutputFile=JUGGLED_Text_screen.pdf JUGGLED_Text.pdf
```

See below, a 17.9 MB PDF file is converted to 1.5 MB PDF file.    
```
$ pdfinfo CanvasLMSOverview.pdf 
Title:           WORD ONLY_Canvas LMS Overview_K-12_US.docx-ENG
Author:          Sally Langford
Creator:         Word
Producer:        macOS Version 14.4.1 (Build 23E224) Quartz PDFContext
CreationDate:    Thu Apr  4 09:55:21 2024 IST
ModDate:         Thu Apr  4 09:55:21 2024 IST
Custom Metadata: no
Metadata Stream: no
Tagged:          no
UserProperties:  no
Suspects:        no
Form:            none
JavaScript:      no
Pages:           51
Encrypted:       no
Page size:       595 x 842 pts (A4)           <== 51 A4 pages
Page rot:        0
File size:       17902878 bytes               <== 17.9 MB 
Optimized:       no
PDF version:     1.4

$ gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/screen -dNOPAUSE -dQUIET -dBATCH -sOutputFile=CanvasLMSOverview_screen.pdf CanvasLMSOverview.pdf 

$ pdfinfo CanvasLMSOverview_screen.pdf 
Title:           WORD ONLY_Canvas LMS Overview_K-12_US.docx-ENG
Author:          Sally Langford
Creator:         Word
Producer:        GPL Ghostscript 10.02.1                 <== gs created 
CreationDate:    Sat Mar 30 19:52:09 2025 IST
ModDate:         Sat Mar 30 19:52:09 2025 IST
Custom Metadata: no
Metadata Stream: yes
Tagged:          no
UserProperties:  no
Suspects:        no
Form:            none
JavaScript:      no
Pages:           51
Encrypted:       no
Page size:       595 x 842 pts (A4)
Page rot:        0
File size:       1524977 bytes                     <== 1.5 MB
Optimized:       no
PDF version:     1.4
```

### File metadata 

[`exiftool` can be used to read and write file metadata](https://metaremover.com/image-exif/exiftool-remove-all-metadata). [Another link to manage file metadata](https://renamer.io/blog/exiftool-how-to-remove-all-metadata-from-files-safely-completely/)    

```
exiftool
```

Also, do not forget to ask your good old `man` about these commands, options, and arguments when you are using them for the first time.   

### Learning from documents    

Ever wondered about learning and extracting data from PDF files, scanned documents (with or without OCR), word processors, spreadsheets, or presentations!    

TODO: Data extraction from PDF documents, e.g. newspaper, books.    

----

## Debugging and Troubleshooting 

Topics discussed above help in building debugging and troubleshooting skills while getting help on the system itself. Starting from getting to know about system details, compute, memory, network, and storage details, permissions, sharing and transferring files, leading to running processes, proc interface, viewing file content, scripting and regex to simplify automation and other utilities.     

For debugging issues, the following can help with processes and system resources.    


Use **dstat** - a tool for generating system resource statistics such as cpu usage, disk read/write, network data received/sent, etc. To exit, type Ctrl+C.    
```
$ dstat
You did not select any stats, using -cdngy by default.
--total-cpu-usage-- -dsk/total- -net/total- ---paging-- ---system--
usr sys idl wai stl| read  writ| recv  send|  in   out | int   csw 
 27   8  64   0   0|5502B   24k|   0     0 |   0     0 | 649  1159 
  2   1  96   1   0|   0    60k| 226B  234B|   0     0 |2176  3796 
  3   1  96   0   0|   0     0 | 303B  405B|   0     0 |2150  3753 
  3   1  95   0   0|   0     0 |1266B 1246B|   0     0 |2272  3889 
  3   1  96   0   0|   0     0 | 984B  786B|   0     0 |2378  3952 ^C
```

----
How can I find out whether a service or daemon is running or not? 
```
service <service_or_daemon_name> status 
service mysql status 
service apache2 status 
```
See the output; if the Active field shows "active (running)", it is running, good to go. 
If the Active field shows failed, there was a problem running the service, and it needs to be fixed. 


Where do I see the logs and errors? 
```
dmesg 
ls -lrt /var/log/ 
```
In /var/log/ directory, see the most recent logs, like dmesg, syslog, dpkg log, etc., to debug the problem.  

----

PART-3

## Windowing System for GUI   

X11 or X is a Windowing System for Unix/Linux distributions. While Linux came essentially as a kernel in August 1991, it remained a terminal-based OS for some time, for graphics or GUI on servers/desktops, X developed at MIT in the 80s has dominated. The last updated protocol version 11 of X gives it the name X11. In X11, there is no encryption between client and X server. [Wayland](https://wayland.freedesktop.org/architecture.html) has emerged as an alternative windowing system. Here is a [nice reading on X11](https://www.baeldung.com/linux/x11) and [GUI in Linux](https://www.baeldung.com/linux/gui).    

**Switching between X11 and Wayland**   
The Zoom app has an interesting bug for screen sharing in Linux systems (desktop/laptop) using the default Wayland windowing system. Only Whiteboard sharing is enabled, and there is no option to share desktop/laptop screens. It appears Zoom may have decided not to fix this bug.    

To enable screen sharing on Linux Desktop/Laptop with Zoom, disable Wayland in the Graphical Display Manager (GDM) config and switch to Xorg/X11 windowing system.   

```
$ sudo vi /etc/gdm3/custom.conf    <== edit gdm custom.conf using editor   
# Uncomment the line below to force the login screen to use Xorg   
#WaylandEnable=false               <== Uncomment this and restart the system   
```

Now, after this workaround, Zoom will show Desktop sharing alongside Whiteboard sharing.    

Update: Ubuntu 26.04     
0. You may struggle to share screen in Zoom on Ubuntu 26.04 with Wayland as windowing system unless zoom or wayland fixes it.   
See [the post from CMU](https://www.math.cmu.edu/~gautam/sj/blog/20220326-zoom-wayland.html) on zoom and wayland love story.   

1. Install [Zoom Desktop Client](https://zoom.us/download?os=linux) using GDebi package manager
```
sudo gdebi zoom_amd64.deb
```
3. Install vendor neutral Open GL
```
sudo apt update && sudo apt install libopengl0 -y 
```
5. Now use the command below to launch Zoom
```
 QT_QPA_PLATFORM=xcb zoom
...
ZoomLauncher started.
Zoom path is: /opt/zoom
cmd line: 
Start subprocess: /opt/zoom/zoom successfully,  process pid: 70860 
Can't load/home/rps/.config/zoomus.conf
no pactl and  pacmd found at this system.                             Class      App      Lib Possible Culprit Flags
                resip::Connection      696      696 
                      resip::Data       36       36 
                 resip::DnsResult     1080     1080 
                   resip::Headers        1        1 
          resip::MsgHeaderScanner       40       40 
                resip::SipMessage     5224     5224 
         resip::TransportSelector      896      896 
                     resip::Tuple      128      128 
              resip::UdpTransport     1144     1144 
          resip::GenericIPAddress       28       28 

zoom started.
...
loadZoomWebviewHostProcess newPath is /opt/zoom/ZoomWebviewHost
loadZoomWebviewHostProcess libpath is /opt/zoom/Qt/lib:/opt/zoom/cef:/opt/zoom,webview channelname is webview:{a01d434d-86b6-4f3b-8f7d-bff236ff2e80}
Start subprocess: /opt/zoom/ZoomWebviewHost successfully,  process pid: 70921 
Interface wlp0s20f3 is a wireless interface
Interface: ipv4 wlp0s20f3, IP Address: 192.168.1.5
[08:02:13.831][70921:70921]ZoomCollabHost started,isSupportCef=1
Received webviewipcchannelname: webview:{a01d434d-86b6-4f3b-8f7d-bff236ff2e80}
CCefManager::initializeCef ExeDir is /opt/zoom
isScreenReaderEnabled,flag is 0.
read value form zoomusconf,IsNeedUseOsrMode = 0
[08:02:13.839][70921:70921]CefInitialize init --
isScreenReaderEnabled,flag is 0.
read value form zoomusconf,IsNeedUseOsrMode = 0
no pactl and  pacmd found at this system error!no pactl and  pacmd found at this system error![08:02:13.896][70948:70948]ZoomCollabHost started,isSupportCef=1
[08:02:13.903][1:1]ZoomCollabHost started,isSupportCef=1
qt.scenegraph.general: threaded render loop
qt.scenegraph.general: Using sg animation driver
qt.scenegraph.general: Animation Driver: using vsync: 16.67 ms
[08:02:14.528][71106:71106]ZoomCollabHost started,isSupportCef=1
[08:02:14.529][70921:71123]webviewHostIpcChannel:onChannelConnected
webviewClientIpcChannel:onChannelConnected
getServiceHub
Linux Client Version is 7.0.5 (3034)
QSG_RENDER_LOOP is 
XDG_CURRENT_DESKTOP = ubuntu:GNOME;  DESKTOP_SESSION = ubuntu; XDG_SESSION_TYPE = wayland
[xdg-desktop-portal info]:
   xdg-desktop-portal: xdg-desktop-portal 1.21.1
   find 'xdg-desktop-portal-gnome'
   can not find 'xdg-desktop-portal-kde' command
   find 'xdg-desktop-portal-gtk'
   can not find 'xdg-desktop-portal-hyprland' command
   can not find 'xdg-desktop-portal-lxqt' command
   can not find 'xdg-desktop-portal-wlr' command
   can not find 'xdg-desktop-portal-xapp' command
[portal info] :
   gnome-keyring.portal
   gnome.portal
   gtk.portal
[pipewire info] :
   pipewire
   Compiled with libpipewire 1.6.2
   Linked with libpipewire 1.6.2
...
qt.rhi.general: Created OpenGL context QSurfaceFormat(version 4.6, options QFlags<QSurfaceFormat::FormatOption>(DeprecatedFunctions), depthBufferSize 24, redBufferSize 8, greenBufferSize 8, blueBufferSize 8, alphaBufferSize 8, stencilBufferSize 8, samples -1, swapBehavior QSurfaceFormat::DoubleBuffer, swapInterval 1, colorSpace QColorSpace(), profile  QSurfaceFormat::CompatibilityProfile)
qt.rhi.general: OpenGL VENDOR: Intel RENDERER: Mesa Intel(R) Iris(R) Xe Graphics (TGL GT2) VERSION: 4.6 (Compatibility Profile) Mesa 26.0.3-1ubuntu1
qt.scenegraph.general: Created QRhi 0x76f2ad40f320 for window 0x76f28478ac00
qt.scenegraph.general: MSAA sample count for the swapchain is 1. Alpha channel requested = yes.
qt.scenegraph.general: rhi texture atlas dimensions: 1024x1024
qt.scenegraph.general: Total time spent on pipeline creation during the lifetime of the QRhi 0x76f2ad40f320 was 2 ms
qt.scenegraph.general: Writing pipeline cache contents (30023 bytes) for QRhi 0x76f2ad40f320 to '/home/rks/.cache/zoom/qtpipelinecache-x86_64-little_endian-lp64/qqpc_opengl'

```
If you are lucky, you will see Zoom launcher 
6. Start/Join a meeting and test screen sharing. Good Luck!   

or try Pipewire mode:    
Enable Pipewire Mode in Zoom (Desktop Client)    
- Open the Zoom desktop app.
- Click on the Gear icon (Settings) in the top-right corner.
- Select the Share Screen tab, then click on the Advanced button.
- Locate the Screen capture mode on Wayland setting and change it to Pipewire Mode.
- Restart Zoom for the changes to take effect.


TODO: add QT (not fully FOSS) and GTK (FOSS)    

Links for further reading [x.org](https://x.org/wiki/), compiz, unity, GNOME, wayland     

---- 

## Systemd versus init based systems     

[Systemd-based versus init-based Linux systems](https://itsfoss.com/systemd-init/)     

[Systemd-free Linux Distributions](https://itsfoss.com/systemd-free-distros/)     

Systemd brought parallelization of processes in the booting process and configuration-file-driven service management.    

```
rps@eg:~$ systemctl get-default                 <== default target to boot into 
graphical.target

rps@eg:~$ systemctl get-default --version       <== also tells what the target has been booted into with 
systemd 255 (255.4-1ubuntu8.5)
+PAM +AUDIT +SELINUX +APPARMOR +IMA +SMACK +SECCOMP +GCRYPT -GNUTLS +OPENSSL +ACL +BLKID +CURL +ELFUTILS +FIDO2 +IDN2 -IDN +IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY +P11KIT +QRENCODE +TPM2 +BZIP2 +LZ4 +XZ +ZLIB +ZSTD -BPF_FRAMEWORK -XKBCOMMON +UTMP +SYSVINIT default-hierarchy=unified
```

Check systemctl start <cmd>.target and systemctl isolate <cmd>.target under man systemctl :)     

Other examples on systemd-based services are:    

### `hostnamectl` - display and change hostname   

```
$ hostnamectl 
 Static hostname: eg
       Icon name: computer-laptop
         Chassis: laptop 💻
      Machine ID: a1bf123456789ba8ba123456b1bc12f1qwerty
         Boot ID: d12c1edcc12e1ee1bba1daa123ba1d1cqwerty
Operating System: Ubuntu 24.04.1 LTS              
          Kernel: Linux 6.8.0-40-generic
    Architecture: x86-64
 Hardware Vendor: Dell Inc.
  Hardware Model: Latitude 54321
Firmware Version: 1.40.0
   Firmware Date: Tue 2024-09-09
    Firmware Age: 6month 3w
```
To change hostname to saral: `hostnamectl hostname saral`    

### `networkctl` - query and print the status of network interfaces  

```
$ networkctl status wlp0s20f1
systemd-networkd is not running, output might be incomplete.
Failed to query link bit rates: Unit dbus-org.freedesktop.network1.service not found.
Failed to query link DHCP leases: Unit dbus-org.freedesktop.network1.service not found.
● 3: wlp0s20f1
                   Link File: /usr/lib/systemd/network/99-default.link
                Network File: n/a
                       State: n/a (unmanaged)
                Online state: unknown
                        Type: wlan
                        Path: pci-0000:00:14.3
                      Driver: iwlwifi
                      Vendor: Intel Corporation
                       Model: Wi-Fi 6 AX201
            Hardware Address: 50:84:92:44:55:66 (Intel Corporate)
                         MTU: 1500 (min: 256, max: 2304)
                       QDisc: noqueue
IPv6 Address Generation Mode: none
          Wi-Fi access point: LMN_PQR (11:a1:aa:01:aa:01)
    Number of Queues (Tx/Rx): 1/1
                     Address: 172.16.8.254
                              fe80::437c:dd6a:b7f2:7850
                     Gateway: 172.18.0.1
```

----

## `timedatectl` 

Since Legal Metrology IST Rules 2026 made IST an enforceable reference for official and commercial use, users may [maintain Real-Time Clock (RTC) in Local Time](https://www.baeldung.com/linux/real-time-clock-rtc-local-time). The core idea is Real Time Clock should be coming from a traceable IST, maintained by CSIR-NPL and ISRO's NavIC, so that there is no lag and no dependency on external timescale, internet or GPS.    

Check timedatectl and set RTC to use the local time    
```
$ timedatectl status 
               Local time: Thu 2026-09-03 15:00:02 IST
           Universal time: Thu 2026-09-03 09:30:02 UTC
                 RTC time: Thu 2026-09-03 09:30:02          <== comes from UTC by default 
                Time zone: Asia/Kolkata (IST, +0530)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no								<== set this to yes (1), with adjust system clock 

$ sudo timedatectl set-local-rtc 1 --adjust-system-clock 
[sudo: authenticate] Password:        
Warning: The system is now being configured to read the RTC time in the local time zone  <== yes, there is a warning 
         This mode cannot be fully supported. It will create various problems
         with time zone changes and daylight saving time adjustments. The RTC
         time is never updated, it relies on external facilities to maintain it.
         If at all possible, use RTC in UTC

$ timedatectl status
               Local time: Thu 2026-09-03 15:02:29 IST
           Universal time: Thu 2026-09-03 09:32:29 UTC
                 RTC time: Thu 2026-09-03 15:02:30          <== comes from IST now 
                Time zone: Asia/Kolkata (IST, +0530)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: yes								<== RTC set to local timezone 
 
Warning: The system is configured to read the RTC time in the local time zone.  <== yes, there is a warning 
         This mode cannot be fully supported. It will create various problems
         with time zone changes and daylight saving time adjustments. The RTC
         time is never updated, it relies on external facilities to maintain it.
         If at all possible, use RTC in UTC by calling
         'timedatectl set-local-rtc 0'.
```

Check systemd-timedated.service and start/restart it, if needed.   
```
$ sudo systemctl status systemd-timedated.service 
○ systemd-timedated.service - Time & Date Service
     Loaded: loaded (/usr/lib/systemd/system/systemd-timedated.service; static)
     Active: inactive (dead)                         <== let's start this 
       Docs: man:systemd-timedated.service(8)
             man:localtime(5)
             man:org.freedesktop.timedate1(5)

$ sudo systemctl start systemd-timedated.service 

$ sudo systemctl status systemd-timedated.service 
● systemd-timedated.service - Time & Date Service
     Loaded: loaded (/usr/lib/systemd/system/systemd-timedated.service; static)
     Active: active (running) since Thu 2026-09-03 15:05:00 IST; 2s ago   <== started 
 Invocation: 4266e4fdfc6c4099abf1f4761e41886c
       Docs: man:systemd-timedated.service(8)
             man:localtime(5)
             man:org.freedesktop.timedate1(5)
   Main PID: 166563 (systemd-timedat)
     Status: "Processing requests..."
      Tasks: 1 (limit: 17490)
     Memory: 1.3M (peak: 2.4M)
        CPU: 49ms
     CGroup: /system.slice/systemd-timedated.service
             └─166563 /usr/lib/systemd/systemd-timedated

Sep 03 15:05:00 eg systemd[1]: Starting systemd-timedated.service - Time & Date Service...
Sep 03 15:05:00 eg systemd[1]: Started systemd-timedated.service - Time & Date Service.
```

----

## Monitoring Performance   

### `perf`   

Use perf to see how much CPU every function is using.  
```
$ sudo perf top 
```

Use perf to gather statistics on CPU context switches, page faults, L1/TLB cache misses, etc.   

```
$ sudo perf stat -ddd ls -R /              <== May take some time to complete, you can ctrl+c to stop midway 
...............
 Performance counter stats for 'ls -R /':

          3,807.22 msec task-clock                       #    0.740 CPUs utilized             
            19,023      context-switches                 #    4.997 K/sec                     
                37      cpu-migrations                   #    9.718 /sec                      
             1,456      page-faults                      #  382.431 /sec                      
    5,71,75,96,616      cycles                           #    1.502 GHz                         (33.56%)
    9,86,70,16,940      instructions                     #    1.73  insn per cycle              (39.97%)
    1,81,89,19,207      branches                         #  477.755 M/sec                       (46.54%)
       1,91,59,643      branch-misses                    #    1.05% of all branches             (53.02%)
                        TopdownL1                 #      1.1 %  tma_backend_bound      
                                                  #     79.5 %  tma_bad_speculation    
                                                  #      8.8 %  tma_frontend_bound     
                                                  #     10.5 %  tma_retiring             (59.82%)
    2,30,88,08,972      L1-dcache-loads                  #  606.429 M/sec                       (66.12%)
       7,27,03,595      L1-dcache-load-misses            #    3.15% of all L1-dcache accesses   (66.21%)
         65,14,803      LLC-loads                        #    1.711 M/sec                       (66.06%)
         13,95,991      LLC-load-misses                  #   21.43% of all LL-cache accesses    (66.44%)
   <not supported>      L1-icache-loads                                                       
      18,78,34,314      L1-icache-load-misses                                                   (27.09%)
    2,32,04,99,082      dTLB-loads                       #  609.500 M/sec                       (27.20%)
          1,45,988      dTLB-load-misses                 #    0.01% of all dTLB cache accesses  (27.11%)
   <not supported>      iTLB-loads                                                            
         22,68,399      iTLB-load-misses                                                        (26.98%)
   <not supported>      L1-dcache-prefetches                                                  
   <not supported>      L1-dcache-prefetch-misses                                             

       5.148173075 seconds time elapsed

       1.242195000 seconds user
       2.590174000 seconds sys
```

```
$ sudo perf stat -ddd ls -R /home 
/home:
..........
 Performance counter stats for 'ls -R /home':

            806.22 msec task-clock                       #    0.993 CPUs utilized             
                 4      context-switches                 #    4.961 /sec                      
                 0      cpu-migrations                   #    0.000 /sec                      
             1,451      page-faults                      #    1.800 K/sec                     
    1,30,21,25,732      cycles                           #    1.615 GHz                         (32.98%)
    2,35,44,93,820      instructions                     #    1.81  insn per cycle              (39.67%)
      45,08,16,552      branches                         #  559.172 M/sec                       (46.36%)
         52,40,721      branch-misses                    #    1.16% of all branches             (53.05%)
                        TopdownL1                 #      6.1 %  tma_backend_bound      
                                                  #     54.7 %  tma_bad_speculation    
                                                  #     13.5 %  tma_frontend_bound     
                                                  #     25.7 %  tma_retiring             (59.76%)
      54,78,89,499      L1-dcache-loads                  #  679.577 M/sec                       (66.70%)
       1,19,18,231      L1-dcache-load-misses            #    2.18% of all L1-dcache accesses   (66.82%)
         18,32,683      LLC-loads                        #    2.273 M/sec                       (66.95%)
          2,40,908      LLC-load-misses                  #   13.15% of all LL-cache accesses    (67.02%)
   <not supported>      L1-icache-loads                                                       
       3,26,98,168      L1-icache-load-misses                                                   (26.72%)
      57,37,25,470      dTLB-loads                       #  711.623 M/sec                       (26.60%)
            27,241      dTLB-load-misses                 #    0.00% of all dTLB cache accesses  (26.48%)
   <not supported>      iTLB-loads                                                            
          7,34,089      iTLB-load-misses                                                        (26.30%)
   <not supported>      L1-dcache-prefetches                                                  
   <not supported>      L1-dcache-prefetch-misses                                             

       0.811706247 seconds time elapsed

       0.340501000 seconds user
       0.466687000 seconds sys
```


### `iptraf` IP Traffic Monitor   

```
$ sudo iptraf

iptraf-ng 1.2.1

                                    ┌─────────────────────────────────┐
                                    │ IP traffic monitor              │
                                    │ General interface statistics    │
                                    │ Detailed interface statistics   │
                                    │ Statistical breakdowns...       │
                                    │ LAN station monitor             │
                                    │─────────────────────────────────│
                                    │ Filters...                      │
                                    │─────────────────────────────────│
                                    │ Configure...                    │
                                    │─────────────────────────────────│
                                    │ About...                        │
                                    │─────────────────────────────────│
                                    │ Exit                            │
                                    └─────────────────────────────────┘

 Displays current IP traffic information
 Up/Down-Move selector  Enter-execute
```

### `wavemon` 

Wavemon is NCurses-based Wireless network monitor and shows output updated in realtime.    

[screengrab of wavemon in action]()

----

## Managing server logs 

Over time, just like software caches, server logs may increase and occupy a significant amount of disk space.    

`logrotate` can be used with a scheduled cron job to rotate, compress, and archive large log files.    

man says:   

```
logrotate is designed to ease the administration of systems that generate large 
numbers  of log files. It allows automatic rotation, compression, removal, and 
mailing of log files. Each log file may be handled daily, weekly, monthly, or 
when it grows too large.
```

logrotate config files are:   
```
/etc/logrotate.conf
/etc/logrotate.d/*
```

Sample logrotate configuration   
```
# logrotate file for apt
/var/log/apt/term.log {
  rotate 12
  monthly
  compress
  missingok
  notifempty
}

/var/log/apt/history.log {
  rotate 12
  monthly
  compress
  missingok
  notifempty
}

# logrotate file for dpkg
/var/log/dpkg.log {
        monthly
        rotate 12
        compress
        delaycompress
        missingok
        notifempty
        create 644 root root
}

# logrotate file for rsyslog (/var/log) 
/var/log/syslog
/var/log/mail.log
/var/log/kern.log
/var/log/auth.log
/var/log/user.log
/var/log/cron.log
{
        rotate 4
        weekly
        missingok
        notifempty
        compress
        delaycompress
        sharedscripts
        postrotate
                /usr/lib/rsyslog/rsyslog-rotate
        endscript
}

# logrotate file for cups-daemon
/var/log/cups/*log {
        daily
        missingok
        rotate 7
        sharedscripts
        postrotate
                invoke-rc.d --quiet cups restart > /dev/null
        endscript
        compress
        delaycompress
        notifempty
        create
}

# logrotate file for iptraf-ng
/var/log/iptraf/*.log {
        compress
        delaycompress
        missingok
        notifempty
        rotate 4
        create 0600 root root
}
```

----

## Audit System Logs 

AuditD can be used to generate audit summary of system logs.   

```
$ sudo aureport 

Summary Report
======================
Range of time in logs: 29/03/25 17:40:20.860 - 29/03/25 17:40:36.317
Selected time for report: 29/03/25 17:40:20 - 29/03/25 17:40:36.317
Number of changes in configuration: 3
Number of changes to accounts, groups, or roles: 0
Number of logins: 0
Number of failed logins: 0
Number of authentications: 0
Number of failed authentications: 0
Number of users: 2
Number of terminals: 4
Number of host names: 1
Number of executables: 3
Number of commands: 2
Number of files: 0
Number of AVC's: 0
Number of MAC events: 0
Number of failed syscalls: 0
Number of anomaly events: 0
Number of responses to anomaly events: 0
Number of crypto events: 0
Number of integrity events: 0
Number of virt events: 0
Number of keys: 0
Number of process IDs: 5
Number of events: 12
```
[Sample audit rules](https://github.com/Neo23x0/auditd/blob/master/audit.rules)    

----

## Installed packages

Q. How do I find out installed software packages with version installed?    
A. Use apt list or dpkg query.    

```
sudo apt list 
sudo dpkg-query --list 
sudo dpkg --get-selections
```
This is equivalent to rpm -qa in case of RHEL/Fedora/CentOS. 

----

## Remove old Linux kernel images 
How do we remove old Linux kernel images and headers?  

At times, one can find some old Linux images / Linux headers / Linux modules that are occupying storage on the system. If you want to remove these old Linux kernel images and headers (5.0* / 5.3*), while you have upgraded to higher versions (5.4*):  

- first, query using uname -a and dpkg --list | egrep "linux-image|linux-headers|linux-modules|linux-image-generic" | awk '{print $2 " " $3}'  
- next, use apt purge linux-image-5.0* or apt purge linux-image-5.4.2*  
- Take precaution, you should not remove the current and the immediate previous images/headers.  

```
$ uname -a
Linux Latitude-3490 5.4.0-65-generic #73-Ubuntu SMP Mon Jan 18 17:25:17 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux

$ dpkg --list | egrep "linux-image|linux-headers|linux-modules|linux-image-generic" | awk '{print $2 " " $3}'
linux-headers-5.4.0-64 5.4.0-64.72
linux-headers-5.4.0-64-generic 5.4.0-64.72
linux-headers-5.4.0-65 5.4.0-65.73
linux-headers-5.4.0-65-generic 5.4.0-65.73
linux-headers-generic 5.4.0.65.68
linux-image-5.4.0-26-generic 5.4.0-26.30
linux-image-5.4.0-28-generic 5.4.0-28.32
...
linux-image-5.4.0-64-generic 5.4.0-64.72
linux-image-5.4.0-65-generic 5.4.0-65.73
linux-image-generic 5.4.0.65.68
linux-modules-5.0.0-23-generic 5.0.0-23.24~18.04.1
linux-modules-5.0.0-32-generic 5.0.0-32.34~18.04.2
...
linux-modules-5.4.0-64-generic 5.4.0-64.72
linux-modules-5.4.0-65-generic 5.4.0-65.73
linux-modules-extra-5.0.0-23-generic 5.0.0-23.24~18.04.1
linux-modules-extra-5.0.0-32-generic 5.0.0-32.34~18.04.2
...
linux-modules-extra-5.4.0-64-generic 5.4.0-64.72
linux-modules-extra-5.4.0-65-generic 5.4.0-65.73
```

```
$ sudo apt purge linux-image-5.0*

Reading package lists... Done
Building dependency tree       
Reading state information... Done
Note, selecting 'linux-image-5.0.0-37-generic' for glob 'linux-image-5.0*'
Note, selecting 'linux-image-5.0.0-36-generic' for glob 'linux-image-5.0*'
Note, selecting 'linux-image-5.0.0-23-generic' for glob 'linux-image-5.0*'
Note, selecting 'linux-image-5.0.0-32-generic' for glob 'linux-image-5.0*'
The following packages will be REMOVED:
  linux-image-5.0.0-23-generic* linux-image-5.0.0-32-generic* linux-image-5.0.0-36-generic* 
  linux-image-5.0.0-37-generic*
0 upgraded, 0 newly installed, 4 to remove and 0 not upgraded.
After this operation, 0 B of additional disk space will be used.
Do you want to continue? [Y/n] Y
(Reading database ... 428921 files and directories currently installed.)
Purging configuration files for linux-image-5.0.0-23-generic (5.0.0-23.24~18.04.1) ...
Purging configuration files for linux-image-5.0.0-36-generic (5.0.0-36.39~18.04.1) ...
Purging configuration files for linux-image-5.0.0-37-generic (5.0.0-37.40~18.04.1) ...
Purging configuration files for linux-image-5.0.0-32-generic (5.0.0-32.34~18.04.2) ...
```

```
$ sudo apt purge linux-image-5.3*

Reading package lists... Done
Building dependency tree       
Reading state information... Done
Note, selecting 'linux-image-5.3.0-40-generic' for glob 'linux-image-5.3*'
Note, selecting 'linux-image-5.3.0-26-generic' for glob 'linux-image-5.3*'
Note, selecting 'linux-image-5.3.0-42-generic' for glob 'linux-image-5.3*'
Note, selecting 'linux-image-5.3.0-46-generic' for glob 'linux-image-5.3*'
Note, selecting 'linux-image-5.3.0-28-generic' for glob 'linux-image-5.3*'
The following packages will be REMOVED:
  linux-image-5.3.0-26-generic* linux-image-5.3.0-28-generic* linux-image-5.3.0-40-generic* 
  linux-image-5.3.0-42-generic* linux-image-5.3.0-46-generic*
0 upgraded, 0 newly installed, 5 to remove and 0 not upgraded.
After this operation, 0 B of additional disk space will be used.
Do you want to continue? [Y/n] Y
(Reading database ... 428921 files and directories currently installed.)
Purging configuration files for linux-image-5.3.0-46-generic (5.3.0-46.38~18.04.1) ...
Purging configuration files for linux-image-5.3.0-42-generic (5.3.0-42.34~18.04.1) ...
Purging configuration files for linux-image-5.3.0-26-generic (5.3.0-26.28~18.04.1) ...
Purging configuration files for linux-image-5.3.0-28-generic (5.3.0-28.30~18.04.1) ...
Purging configuration files for linux-image-5.3.0-40-generic (5.3.0-40.32~18.04.1) ...
```
----

## Free space on Ubuntu system

Find thumbnail images and remove them. 
```
$ du -sh ~/.cache/thumbnails 
$ sudo rm -rf ~/.cache/thumbnails/* 
```

APT-related cleanup of unused packages. 
```
$ sudo apt autoremove --purge
```

Remove old kernel files manually. Caution: Know what you are deleting! Do not delete the current and previous kernel image/headers and  module files. 
```
$ sudo dpkg --list 'linux-*'
$ sudo apt remove linux-image-5.0*
$ sudo apt remove linux-headers-5.0*
$ sudo apt remove linux-modules-5.0*
$ sudo apt remove linux-modules-extra-5.0*
```

Find the APT cache and clean it up. 
```
$ sudo du -sh /var/cache/apt
$ sudo apt clean
```

Clean journal log files. Caution: Know what you are deleting! 
```
$ journalctl --disk-usage
$ sudo journalctl --vacuum-time=14d   <= older than 14 days 
```

Clean up the audio/video/movie files and duplicate photos on the system.  

Just in case you run out of space, check dmesg and try to clean up the last activity that caused it. It may be excessive logs generated.   

----

## The One with mysql admin password

Sometimes, you may forget your MySQL admin password, and you want to reset it.  

Log in to mysql using sudo and issue the following command: 
```
alter user 'root'@'localhost' identified with mysql_native_password by 'nopassisgoodpass';
```

**To backup mysql db**  
```
mysqldump --databases testdb --user=root --password > backupdb.sql
```

If required on the target system, set the password using the alter user command as above.  

**To restore mysql db**  
```
mysql -u root -p < backupdb.sql
```

Note on - **MySQL authentication** error   

There is an issue with the authentication plugin while upgrading or migrating the MySQL database (from 5.7) to 8.0.   
The error message on the screen is not very informative about it - ERROR 1698 - Access Denied for user 'root'@'localhost'.   

The default authentication type in MySQL 8.0 is **caching_sha2_password**, and this newer plugin may not load or is not available.   
One way to get around is to alter the database user to use an earlier authentication type, such as mysql_native_password (as in mysql-5.7), or better, migrate to caching_sha2_password for the future.    

Relevant posts on this authentication type conundrum:    
- [A Tale of Two Password Authentication plugins](https://dev.mysql.com/blog-archive/a-tale-of-two-password-authentication-plugins/)    
- [change authentication methods](https://ostechnix.com/change-authentication-method-for-mysql-root-user-in-ubuntu/)    
- [alter user with mysql_native_password](https://medium.com/@crmcmullen/how-to-run-mysql-8-0-with-native-password-authentication-502de5bac661)    

---- 

PART-4     

## Linux toolchain   

Cool compilers/interpreters for development:   

<table>
 <tr>
	 <td>clang</td>
	 <td>Front end for LLVM, for C/C++/Objective C/C++</td>
	 <td>&check;</td>
 </tr>
 <tr>
	 <td>gcc</td>
	 <td>GNU Compiler Collection compiler driver, for C/C++ programs on Linux</td>
	 <td>&check;</td>
 </tr>
 <tr>
	 <td>g++</td>
	 <td>GCC compiler driver for C++ programs on Linux</td>
	 <td>&check;</td>
 </tr>
 <tr>
	 <td>java</td>
	 <td>Java application launcher/JVM launcher from Sun/Oracle/IBM</td>
	 <td>&check;</td>
 </tr>
 <tr>
	 <td>python3</td>
	 <td>Python for quick prototypes and Data Science/ML libraries</td>
	 <td>&check;</td>
 </tr>
 <tr>
	 <td>Haskell</td>
	 <td><a href="https://www.haskell.org/ghc/">GHC</a>, <a href="https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html">GHCi</a></td>
	 <td>&check;</td>
 </tr>
</table>

To check if Java runtime environment (JRE) is installed: $ java --version   
To see if Java SDK is installed: $ javac   

For functional programming, start with Scheme and then consider Haskell.    

For web development: check the LAMP (Linux, Apache, MySQL, PHP) stack with HTML5 and Tailwind or MEAN/MERN/MEVN with Node.js or TypeScript.    
TODO: add bootcamp link.    

For GUI: check GTK (fully FOSS) and Qt (not fully FOSS).    
TODO: add prototype link, project Srijan, LDAPViewer.    

The choice of the toolchain can be based on the need, stability, toolchain maintainers, and availability of manpower.    

----

## Linux for Networking 

[egnet](https://github.com/rks101/egnet)  

----

## Linux for Security    

* Linux was designed as a multi-user operating system. Reasonable user-level isolation and security provisions exist on Linux.   
* Linux offers a better separation between privileged admin users and unprivileged users. This makes it a bit harder for intruders, and it also makes it a bit harder for a normal user to accidentally or intentionally infect a Linux machine with something nasty. 
* Linux distributions come with built-in mechanisms, such as SELinux, and AppArmor, that help prevent intruders from taking control of a system.
* Linux source code is available for inspection and audit.  

Linux is just like everything else that has been created by mankind. That is, it is not perfect.    

[LinEnum - Linux Enumeration and Privilege Escalation/Exploration Script](https://github.com/rebootuser/LinEnum)    

[Linux privilege escalation and exploration](https://sushant747.gitbooks.io/total-oscp-guide/content/privilege_escalation_-_linux.html)    

Try **OWASP Juice-Shop** - it's a vulnerable portal to learn the tricks of the trade. TryHackMe has a nice room for [Juice Shop](https://tryhackme.com/room/owaspjuiceshop).    
[github.com/juice-shop](https://github.com/juice-shop/juice-shop/releases/tag/v20.0.0)    
[bkimminich/juice-shop](https://hub.docker.com/r/bkimminich/juice-shop) - see Docker Container    

----

## HTTPS and Certificates 

Both HTTP (Hypertext Transfer Protocol) and HTTPS (Hypertext Transfer Protocol Secure) protocols are used for transferring data over the internet. The key difference between them lies in the security features provided by HTTPS. HTTP (port 80) sends data in plaintext, making it vulnerable to interception, while HTTPS (port 443) encrypts data using TLS/SSL to protect it during transfer.    

For HTTPS (HTTP over TLS), a server generally uses a certificate and a corresponding private key with file extension such as .crt, .cer, .pem, etc. The main difference between .crt, .cer, and .pem files lies in their file extensions and encoding formats. While all three can contain the same X.509 certificate data, .crt and .cer are often used interchangeably, with .crt being more common on Linux systems and .cer in Windows, whereas .pem files are typically Base64 encoded text files that can include certificates, private keys, or both.   

[Public key certificate and private key file](https://www.baeldung.com/linux/crt-key-files)    

[Licensed Certifying Authority (CA) in India](https://cca.gov.in/licensed_ca.html)    

[Controller of Certifying Authority (CCA) in India](https://cca.gov.in/root_ca_india.html) - Root CA of India uses a self-signed certificate in the signing hierarchy.     

[Online demo of PKI and digital certificate](https://learn.pkiindia.in/)     

[OCSP, Certificate Revocation List](https://knowledge.digicert.com/general-information/ocsp-crl-revoked-ssl-certificates)      

[Original RFC 5280 on Internet X.509 PKI Certificate and CRL Profile](https://www.rfc-editor.org/info/rfc5280/)    

Note: The [FIPS](https://en.wikipedia.org/wiki/FIPS_140) 140 series, issued by the National Institute of Standards and Technology (NIST), defines standards for both hardware and software cryptographic modules. This is relevant for country-specific CCA and DSC vendors to comply with global trust.   

----

## Software archives and signing  

Software archives or packages may be **signed** to verify the origin and authenticity of the publisher, while the public signing key is distributed separately through a trusted mechanism such as a keyring or repository configuration. Signing software is a **trust-building measure** between the software repository maintainer and the end user, that is like saying: "Hey folks, this is a genuine archive, and we take ownership of this archive shipped from us."    

The signing key may be a GPG file.    

For the first time, we see [Kali lose access to the signing key and republish it](https://www.kali.org/blog/new-kali-archive-signing-key/); they did so, and with a genuine apology. Transparency, at its best! That's the spirit and trust of an open-source community with great maintainers.    

All you need is: replace the existing GPG key with the new one, update the repo info, and upgrade.    
```
sudo wget https://archive.kali.org/archive-keyring.gpg -O /usr/share/keyrings/kali-archive-keyring.gpg
sudo apt-get update --fix-missing
sudo apt-get upgrade 
```

----

## The Architecture of Open Source Applications 

[The Architecture of Open Source Applications](https://aosabook.org/en/index.html)    
This page has some interesting ideas for projects.    

---- 

## Linux Kernel   

[Linux Kernel Home](https://www.kernel.org/) for stable kernel releases.    

[Core API Documentation](https://www.kernel.org/doc/html/latest/core-api/index.html)    

Examples for logging [printk](https://www.kernel.org/doc/html/latest/core-api/printk-basics.html)    

[Linux Kernel Scheduler's journey from CFS to EEVDF](https://docs.kernel.org/scheduler/sched-eevdf.html) starting kernel 6.6     

[Linux Kernel releases](https://www.kernel.org/category/releases.html): The mainline Linux kernel releases every 9 to 10 weeks, with a 2-week merge window followed by 7 weeks of bug-fixing and stabilization phase. The Linux kernel source crossed 40 million lines in 2025 that is more than double its 2015 size of approximately 19 million lines. Mainline kernels are released by Linus Torvalds, while long-term support (LTS) kernels receive extended updates based on industry demand, release maintainers (GKH and SL) and ~1800 developers.    

[The Life Cycle of a Linux Kernel Update](https://www.thelinuxvault.net/linux-kernel-basics/the-life-cycle-of-a-linux-kernel-update/)    

---- 

## Virtualization    

### Compute, Memory, and Storage virtualization 



### Virtual Machine 



### QEMU 
[Virtualization and QEMU](https://docs.saferwall.com/blog/virtualization-internals-part-4-qemu/)    


### Linux Containers 



### Docker 



### Java Virtual Machine (JVM)  



### Python virtual environment 

At times, non-Debian Python packages may require a virtual environment. If you wish to install a non-Debian-packaged Python package (e.g. streamlit),    
1. Create a virtual environment using 
```
python3 -m venv /home/qtemp/myenv
```
2. Activate virtual environment using 
```
source /home/qtemp/myenv/bin/activate
```
3. Install packages using 
```
/home/qtemp/myenv/bin/pip install that-package
```
[Reference documentation on Python venv](https://docs.python.org/3/tutorial/venv.html)     

----

## Online Resources  

[Test drive Linux distributions online](https://distrosea.com/).    
Now, you can view and refer to some online resources (Remember man, info, and command-specific help):    
[Baeldung](https://www.baeldung.com/linux/)     
[It's FOSS](https://itsfoss.com/)     
[Linuxconfig](https://linuxconfig.org/)    

[The Linux Command Line for Beginners](https://ubuntu.com/desktop/docs/en/latest/tutorial/the-linux-command-line-for-beginners/)     

[Linux Software](https://github.com/luong-komorebi/Awesome-Linux-Software)    

[Writing mathematical equations in Libre Office Writer](https://www.ubuntubuzz.com/2016/09/libreoffice-writer-equation-editor-writing-mathematical-formulas.html)     

TODO: Add link to LaTeX page.    

[Linux Weekly News](https://lwn.net/)    

[Linux Journey](https://labex.io/linuxjourney)    

@Blindos    
Windows Subsystem for Linux (WSL) allows a minimal shell like support of Linux commands within Windows OS.    
Wine used to support execution of lightweight .exe executables in Linux without porting.    
Mingcw compiler allowed gcc support in Windows OS.    

[State of Developing iOS apps in Linux](https://linuxvox.com/blog/what-s-the-state-of-developing-ios-apps-in-linux/)     

Online Channels/Communities:    
Marcel Dempers     


----

PART-5

## The One with UNIX or Linux History   

Q. What is the meaning of free in open source software?     
A. Free refers to freedom to choose, freedom to get code and modify.   
- An open-source OS is free to obtain, may be downloadable from an online repo, free to use, or modify. Free refers to freedom of choice! There may be media packaging, shipping, or commercial support/services costs.    
- A closed-source OS is someone's proprietary binary source files, and the user cannot modify the source. Usually, this OS comes with a license fee, or the cost is added to the price of the accompanying device.
- The distinction between open or closed-source OS is fundamentally about the rights granted by the accompanied license.   

Some early UNIX flavors:   
[BSD](https://en.wikipedia.org/wiki/Berkeley_Software_Distribution) UNIX: Berkeley Software Distribution had three flavors or variants, including [FreeBSD](https://en.wikipedia.org/wiki/FreeBSD), OpenBSD, and NetBSD. These are open-source BSD operating systems.     
SCO UNIX was based on FreeBSD, managed by Santa Cruz Operations, and was later sold to the OpenServer maintainer.    
Solaris: UNIX from Sun Microsystems.    
AIX: IBM's UNIX operating system    
HP-UX: HP's UNIX operating system     
Macintosh/Darwin: Inherited early code base from FreeBSD    

Some open-source Linux distributions/distros/flavors/variants:   
Debian:    
Ubuntu: shipped by Canonical, Ubuntu is Debian-based Linux distribution.   
Red Hat: Red Hat Enterprise Linux (RHEL)     
Fedora: Red Hat supported    
Open SUSE:   
CentOS:    
Tails: anti-surveillance Linux OS, Debian-based, uses Tor to route traffic     

Q. Does a mainframe or AS400 run UNIX/Linux?   
A. AIX is IBM's UNIX operating system primarily associated with IBM Power systems.   
IBM AS/400 and its successors run IBM i. Linux can also run on supported IBM Power systems, including in an LPAR.   

Some reading material: [1](http://www.linfo.org/flavors.html) and [2](https://www.lifewire.com/unix-flavors-list-4094248)   

---- 

## The One with Linus

[The talk with not so visionary, not so people-person, a simple, happy engineer](https://www.youtube.com/watch?v=o8NPllzkFhE) Linus Torvalds, who changed the world at least twice with Linux and Git. He started both projects as a hobby and to solve the problems he was facing.     

Linus Torvalds did not monetize Linux, instead shared the Linux kernel (heart of the OS) to the community to develop, and kept it out of corporate capitalism with GPL. This Linux philosophy is also a reason why Linux flourished initially among enthusiasts and hobbyist developers.    

Linus Torvalds began developing the Linux kernel at age 21. During the origin of his personal project:    

No co-founder.    
No VC backing.    
No fancy office.    
No team.    
No Gen AI.   
No Claude.    

Just a personal project he was curious enough to build. On August 25, 1991, he posted this on Usenet:     

|“I’m doing a (free) operating system (just a hobby, won’t be big and professional like gnu) for 386(486) AT clones.”    

He had no idea how far that “just a hobby” would go. Linux now runs over 95% of the world’s servers, powers Android for mobile devices, underpins much of the public cloud, and runs on everything from supercomputers to systems in space.     

Just a small project on one person’s computer became foundational infrastructure for modern computing. And he called it “just a hobby” that is alive and thriving after 35 years. Linus also developed a culture of textbook style Linux kernel releases every 9 to 10 weeks.    

Then, again, with another project Git, Linus changed how we version and maintain source code releases.    

|I have been using Linux as a primary desktop/laptop OS for over 23 years, well before getting my first desktop/laptop. One can always count on community support and forums; there are so many instances where you can get help on online forums and mailing lists. Ever wondered what gets them going?    

Pick up an open source project from the maintainer's website, join the mailing list, and start contributing one change at a time. You can be anonymous.    

---- 

## D-Windows 

[Governments around the world are switching to Linux](https://lowtechlinux.com/2025/07/07/governments-around-the-world-are-switching-to-linux/). This switch to Linux includes the OS, LibreOffice suite, email solutions, the Thunderbird email client, and other open-source tools. The switch is aimed at reducing licensing costs due to budgetary constraints, and promoting digital sovereignty.     

France - [2026 update](https://www.zdnet.com/article/france-leaves-windows-for-linux-desktop/), [link2](https://www.techradar.com/computing/windows/france-has-ditched-windows-11-for-linux-on-2-5-million-government-pcs-heres-why-microsoft-should-worry-that-millions-more-could-follow-by-the-end-of-2026) and [link3](https://newsgroup.site/france-government-linux-migration-windows-2026/). These references show French govt began switching government PCs to Linux.   

India (Defense and some Ministries) - 2025    


Denmark - 2025   

Germany - 2024    

France - 2008    

<!--China, Russia, South Korea, Brazil -->    

Disclaimer: This section has listed some facts, with zero interest to defame any organization or product. It is what it is.    
<!--
![Tux, the Linux mascot](/docs/tux.png)
-->


---- 

PART-6     

## Course and Projects

A substantial part of the content above has been covered throughout the four instances of an undergraduate course, "Linux System and Virtualization (LSAV)".    

Learning:   
- Students find a 2-hour session of topics-along-with-hands-on exhausting in the evening from 6 to 8 pm, partly due to regular late nights. Still they preferred this mode over sessions of one hour each, three times. In the fourth iteration, timing is early morning with one hour session.     
- 40% of the students showed great enthusiasm towards projects, posters, and building something new on their own! This did reflect in their above-average grades, three times.  
- Students do not appear to go back to discuss and review examinations, more so after a mid semester or an end semester examination! Students did not discuss examinations with previous batches either!  
<!-- - The number of questions asked remain low. Doubt clearing post the sessions remained low and that speaks about the interest.   -->
<!-- - Feedback remained encouraging with not many ideas to improve the next offerings.   -->
- [Professional and personal ethics are important at every level](https://www.youtube.com/watch?v=nyYQniTYwrA). Succinct articulation, connecting, relating, extracting maximum out of opportunities - these are more important than the technical acumen itself. Time management, taking notes online or offline, respecting deadlines, commitment, ownership, integrity, especially when no one is watching, humility, hard work, uncompromising attitude toward no-shortcuts-approach, learning to say no and when, giving your time and advice, reading paper books, spending (time and money) wisely, courtesy, these are worth emulating. Listen often to [talk-1](https://www.youtube.com/watch?v=nyYQniTYwrA), [talk-2](https://www.youtube.com/watch?v=eUebtM-uS3w). 
- [Link to sample answers to quizzes, mid and end-of-semester examination](https://github.com/rks101/eglinux/tree/main/docs) 
<!--- 
- [Link to projects by students]() 
- [Meaningfully contributing to open source]() 
--> 
---- 

## Reproducible Research Projects 

* Reproducible Research Projects:    

---- 
