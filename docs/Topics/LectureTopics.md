Day 1:

- Syllabus
- 3 OSes
- Your system's shell
    - Powershell (Windows)
    - bash (Linux)
    - zsh (Mac)
- Navigation
    - `pwd`, `cd`, `ls`
    - all shells support these, may be aliases to the program / command
- Practice
    - Using your shell (Powershell for Windows users), try to use commands (pwd, cd, and ls) to navigate to places like Downloads, a specific document, and where an app is installed (like Discord). Be curious!

Day 2:

- Windows and OneDrive
    - If you created your system account by providing an email with OneDrive, your files (Documents, Downloads, etc) may be in your user folder in the OneDrive directory. Local account will have Docs, Downloads, etc in their user directory.
- playing with pathing - absolute vs relative
    - Absolute / full paths start with the top of the filesystem - `C` or volume letter in Windows, `\` in Linux / Mac
    - Relative paths *assume* parts. Examples: just giving directory or file name, using `../filename`, using `~` in the path
    - `~` (tilde) refers to the currently signed in user's home directory
        - `C:\Users\username` in Windows
        - `\home\username` in Linux / Mac
- User / system identification
    - `whoami` (currently signed in user), `hostname` (pc name of current system)
- files and directories
    - `touch`, `vim` - Linux / Mac
    - `ni`, `notepad.exe` - Windows
    - `mkdir`
    - `rmdir` (if directory is empty), `rm` for just files
- *Bonus* for Windows users - install WSL2 and Ubuntu
    - Powershell as Administrator - `wsl --install`
    - (Might need) Open Windows Features, check and Apply / OK "Windows Subsystem for Linux"
    - reboot
    - Open Microsoft Store, install Ubuntu
    - create username (all lowercase, no symbols)
    - create password (field will not show characters as you type)
- git
    - Installer for git - https://git-scm.com/
    - GitHub is a web host for git repositories
    - (recommended) install VSCode - https://code.visualstudio.com/
    - (recommended) open shell, run these two commands to set authorship of your `commit` messages
        - `git config --global user.name "Your Name"`
        - `git config --global user.email "your.email@example.com"`
    - Open VSCode in new window
    - Source Control extension (along left sidebar) should show if git is installed
    - Select *Clone Repository* then select *Clone from GitHub*. Authenticate to GitHub. Should now show your repositories. Select a repo to `clone`
    - Key words / actions
        - `clone` repo from GitHub to git copy on system
        - *stage changes* to files by using `add` button next to changed / new files
        - write a message summarizing your changes and make a `commit`
        - synchronize commits to GitHub via a `push`
        - `pull` to synchronize changes in GitHub with your system's copy
- Practice
    - clone your repo (probably your profile repo for now) and play with making `commit`s and synchronizing changes
    - navigate to your cloned repo on the command line. Open / create files and make edits. Use VSCode to commit and synchronize changes
    - the GitHub repository for your course work will be live Friday

Day 3:

- navigate to github repo (course one). Use command line to make file. Talk through
    - `git` core: `clone`, `status`, `add`, `commit`, `push`, `pull`
    - git commit authorship (once per system / account)
    - `git config --global user.name "Your Name"`
    - `git config --global user.email "your.email@example.com"`
    - `clone` - don't forget auth

Day 4:

- Sandbox env
- permissions
    - Windows
    - Linux
    - Mac?
    - user, group, other
        - `chown`, `chgrp`
        - `id`, `groups`, `getent passwd`, `getent group`
        - `adduser`, `addgrp`
    - read (`r`), write (`w`), execute (`x`) - Numeric (Octal) notation and Character (Symbolic) notation
        - `chmod`, `ls -la`, `stat`
    - system files - `/etc/passwd`, `/etc/shadow`, `/etc/group`
- `man`

Day 5:

- `ssh` stage 1:
    - `ssh` = secure shell
    - public key authentication method
    - private key & permissions
    - public key (adding to account settings (ie GitHub) or viewing in `~/.ssh/authorized_keys`)
    - creating a key pair with `ssh-keygen`
    - Common flags / uses:
        - `ssh -i priv_key_file account@hostname_or_ip` = create a secure shell connection to a remote system account
            - NOTE: if no private key is specified, `ssh` will look for a key to try in `~/.ssh`
        - `ssh -T account@hostname_or_ip` = "test" authentication to remote system account
            - NOTE: since no private key is specified, `ssh` will looks for a key to try in `~/.ssh` - `id_ed25519`
- `git clone git@github.com:repo_owner/repo_name.git`
    - clone with ssh as the public key authentication method - make sure `SSH` is selected after using the Code dropdown
- `sudo`, `root` (the user, not `\` of the filesystem), permissions "review"
    - `usermod -aG groupname username`
- `history` and use of `!!`


Day 6: 

- bash script intro
    - Why use `.sh` as file extension
    - (If no execute permissions) - `bash scriptname`
    - (If execute permissions) - `./scriptname` (if in current dir) or `path/scriptname` (if elsewhere)
- globbing
- wildcards
    - `*.txt` matches all names / strings with `.txt` pattern after *something*
    - `l?.txt` matches all names / strings with `l_.txt` where the blank is a single character
    - additional ref: https://linuxize.com/post/linux-wildcards-and-globbing/
- file streams
    - standard input (0), output (1), and error (2)
    - output redirection - `>`, `>>`
    - input redirection - `<`
    - piping -  `|` - standard output of one command as standard input of another
- data processing programs (basic level)
    - `grep`
    - `wc`
    - `sort`
    - `uniq`
    - `diff`
- Practice exercises: https://github.com/pattonsgirl/CEG2350/tree/main/fileio
    - You can ignore `&>` and `tee` - they are just in the "neat to know bucket"

Day 7:

- The point of `PATH`
    - list of directories system uses to search for executables, in order of listing
- variables
    - `printenv` show environment variables
    - set one - `var_name=val`
    - view / use value in one - `$var_name`
    - read from user and store - `read -p "user prompt" var_name`
    - use args from the command line
        - `$1` refers to first arg, `$2` is second arg, and so on
        - `$@` = all args (list)
        - `$#` = number of args
- quotes:
    - double quote = expansion
    - single quote = literal
    - backticks (or enclosing in `$()` ) = run as command
- `test` / `[ `
    - compare strings, numbers, etc
    - use man to see flags supported

Day 8: 

- where is main?
    - To use a main function in Bash, define it like a regular function and explicitly call it at the very bottom of your script
    - Recommended: pass the script's command-line arguments (`$@`) to it - so `main $@`
- overview of bash structure (logic, loops, functions)
    - cheatsheet of convenience: https://linuxize.com/cheatsheet/bash/
    - played "fill in the template" based on script requirements: https://github.com/pattonsgirl/CEG2350/blob/75692eaca54bd5fb777bc2cad76b79cebdbbe946/scripts/file-create.sh 
- intro to regex
    - learn / reinforce regular expression symbols: https://regexone.com/

Day 9:

- regex cheatsheet
    - https://pattonsgirl.github.io/CEG2350/Topics/02-Bash/Regex.html
- tiny practice challenges:
    - https://github.com/pattonsgirl/CEG2350/blob/main/regex/tiny-challenges.md
- regex in the wild - wordle
    - https://gist.github.com/huytd/6a1a6a7b34a0d0abcac00b47e3d01513
- `grep` - search
    - https://pattonsgirl.github.io/CEG2350/Topics/02-Bash/TextTools.html
- `sed` - search and replace
    - https://pattonsgirl.github.io/CEG2350/Topics/02-Bash/TextTools.html

Some silly data demos:

```
let's make password
5nak3IceCream
1234swim!
p@55w0rd
password
---
filter rules
^.{8,15}$ - password length
[A-Z] - must have a capital letter
[a-z] - must have a lower case letter
\d.*\d - must have two or more digits - match anything between 2 digits
```

```
Loving the #sunsetvibes tonight, way better than #Monday. Also check out 
#TBT202
#MON093
#TBT234
#093MON
----
# - match all cases of hashtag
#[A-Z]{3}[\d]{3} - require capital letters, repeat three times; require digits, repeat three times
```

Day 10:

- `awk` - data processing for FORMATTED data
    - https://pattonsgirl.github.io/CEG2350/Topics/02-Bash/TextTools.html
- Using tools in combo - challenge series
    - https://github.com/pattonsgirl/CEG2350/tree/main/regex

Day 11:

- getopts
    - https://pattonsgirl.github.io/CEG2350/Topics/02-Bash/Scripting.html

Day 12:

- user dotfiles
    - generically, dotfiles are a set of scripts and files that configure the user environment or system.
    - .ssh
        - When you generate an SSH key pair using a tool like ssh-keygen, the keys are stored here by default. They usually appear in pairs with names corresponding to the encryption algorithm used - ex. id_ed25519 & id_ed25519.pub
        - `authorized_keys` (server side) - contains a list of trusted public keys belonging to clients who are allowed to log into your account without a password
        - `known_hosts` (client side) - The first time you connect to a new remote server, SSH asks if you trust the host. Once you accept, the server's unique fingerprint is saved in the known_hosts file. On future connections, SSH checks this file to ensure the server hasn't been intercepted or tampered with (preventing man-in-the-middle attacks)
        - `config` (client side - optional) - allows you to create nicknames and shortcuts for servers you connect to frequently. Instead of typing ssh user@192.168.1.50 -p 2222 -i ~/.ssh/custom_key, you can define those parameters in the config file and simply type ssh myserver
    - .gitconfig
        - stores settings, preferences, and custom commands that alter how Git behaves on your system
        - [user]: Stores your identity. Git attaches this information to every commit you make
            - `git config --global user.name` && `git config --global user.email`
    - .profile
        - configures the user's shell environment upon logging in.
            - Key Characteristics
            - Location: Stored directly in the user's home directory as ~/.profile (the leading dot makes it a hidden file).
            - Execution: Automatically run by Bourne-compatible login shells (like sh, ksh, or bash if specific override files are absent) the moment a user logs in.
            - Shell-Agnostic: Designed to use standard POSIX syntax so that settings carry across different shell interpreters
    - .bashrc
        - customizes your Bash terminal environment every time you open a new interactive, non-login window
        - Key Purposes
            - Aliases: Create short shortcuts for long commands (like alias ll='ls -la').
            - Environment Variables: Set paths and variables using export commands.
            - Shell Functions: Define custom reusable functions for the command line.
            - Prompt Customization: Change the colors and layout of your terminal prompt.
    - .bash_history
        - stores a sequential record of command-line commands previously executed in the Bash shell
- Exam 1 - all topics covered: https://pattonsgirl.github.io/CEG2350/ExamReviews/exam1-review.html
- Exam 1 - TA review guide: https://github.com/aidenc17/CEG2350-Exam1-Review
- Study recommendations:
    - review questions from Check In
    - Use Claude / Gemini to create an interactive quiz about a set of topics.
        - Try asking a challenging questions - not just true / false or multiple choice!
    - Practice answering queries like `login.log` - https://github.com/pattonsgirl/CEG2350/tree/main/regex#using-loginlog---most-similar-to-exam-1-questions-


Day 13:

- Exam 1

Day 14:

- PC hardware overview
    - CPU socket decides your motherboard
    - motherboard decides your RAM type (DDR4 or DDR5) and size class
    - the case has to fit the board, GPU length, and cooler height
    - the PSU has to cover the total power draw and have the right GPU connector
    - https://pattonsgirl.github.io/CEG2350/Topics/03-PC/PC-Hardware
- Went to Microcenter's website, walked through selections for
    - Motherboard
    - CPU
    - RAM
    - GPU
    - Storage (m.2 / nvme, ssd, hdd)
    - Power supply unit
    - Case (size)

Day 15:

- Virtual machines
    - HOST has the hardware
    - Virtual Machine Manager 
    - Hypervisor segments the hardware
        - Type 1 - physical hardware / bare metal. The OS is only the hypervisor
        - Type 2 - (your laptop / desktop) You have a host OS. You install / enable a hypervisor (such as VirtualBox / VM Ware), it includes a hypervisor, you run virtual machines 
- Know your board! 
    - Look up your motherboard make and model.  The manual informs where all components go and all technical specs for what hardware is supported.
    - https://download.asrock.com/Manual/B850%20Rock%20WiFi%207.pdf
- The Boot process
    - Case has power button
    - Power button sends on instruction to ship of motherboard
        - PC Power On - way down in the weeds: https://www.youtube.com/watch?v=ecageR2bM5s&t=11s
    - BIOS / UEFI
    - POST
        - Beep codes, PSU testers: https://www.youtube.com/watch?v=QvIVtmFq2cw 
        - PC not POSTing? https://www.youtube.com/watch?v=DezOScYweiY
    - Boot loader - seek bootable partition(s) on disk(s)
        - Interlude: If you have no on-board bootable disks, you may need to create a bootable device with installation media
            - Ventoy - https://www.ventoy.net/en/index.html
        - HDD vs SSD vs NVMe
            - https://www.techspot.com/news/67222-storage-real-world-performance-nvme-vs-sata-vs-hdd.html
    - Partition points to kernel (first process)
    - Initializes system & drivers

    - User space available

Day 16:

- Booting to Disk
    - BIOS / UEFI seeks *partitioned* disks
        - https://www.freecodecamp.org/news/uefi-vs-bios/
        - https://www.agcross.com/2017/11/making-sense-efi-partitions-dual-booting/
    - BIOS = MBR partitioned disks, less than 2 TB storage capacity, no backup partition table
        - typically keyboard only support
    - UEFI = GPT partitioned disks, more than 2 TB storage capacity, backup partition table
        - mouse, keyboard, and network support
        - UEFI can read MBR partition tables if Legacy Mode is enabled in BIOS (usually have to turn off Secure Boot)
    - https://bitgrounds.tech/posts/attempting-to-explain-bios-vs-uefi/
- Kernels
    - Wiki - The job: https://en.wikipedia.org/wiki/Kernel_(operating_system)
    - Wiki - The features: https://en.wikipedia.org/wiki/Comparison_of_operating_system_kernels
- Userspace
    - Wiki - user space / user mode: https://en.wikipedia.org/wiki/User_space_and_kernel_space
- Interlude: other tests
    - MemTest (RAM sectors): https://www.youtube.com/watch?v=7T4X7wK8q50
    - Filesystem health
        - Windows - fskdsk: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk?tabs=hdd%2Cevent-viewer
        - Linux - fsck: https://linuxize.com/post/fsck-command-in-linux/
    - Defragmenting (HDDs)
        - https://www.seagate.com/blog/hard-drive-defragmenting/
    - Trimming (SSDs)
        - https://www.corsair.com/us/en/explorer/diy-builder/storage/what-is-trim-for-ssds/
- Drivers:
    - Hardware drivers
        - Easy mode: In Windows, see Device Manager
        - Motherboard - BIOS, wifi, graphics, etc
            - https://www.asrock.com/mb/AMD/B850%20Rock%20WiFi%207/index.asp#Download 
    - Software suites and companion drivers
        - Many devices will have a plug and play compatibility (communicate with a core driver set of basic features)
        - Peripherals *may* have proprietary drivers to enable more advanced communications
            - https://www.logitech.com/en-us/software


Day 17: 

- lsblk, df, du
- Data size / units of storage - https://www.ionos.com/digitalguide/websites/web-development/units-of-storage-in-computers/
- device / drive labels - `/dev/`
    - `sd`, `xvd`, `hd`, following by drive letter, followed by numeric partition identifier
    - **block devices** - b - a special file that represents a hardware or virtual storage device allowing random access to data organized in fixed-size blocks
    - **character device** - c - in Linux is a hardware or pseudo-device that communicates with the system by transferring data sequentially byte by byte (as a stream of characters) rather than in fixed-size blocks
- Partitions tables
    - MBR vs GPT
    - fdisk, gdisk, parted, gparted

| Feature | fdisk | gdisk | parted |
|---|---|---|---|
| Primary Partition Format | MBR (Master Boot Record) | GPT (GUID Partition Table) | Both MBR and GPT |
| Max Disk Size Supported | Historically 2 TB (though newer versions support GPT) | 9.4 Zettabytes (ZB) | 9.4 Zettabytes (ZB) |
| Interface Style | Interactive CLI menu | Interactive CLI menu | Command-line & Interactive CLI |
| Execution | Safe (Changes staging until you type `w`) | Safe (Changes staging until you type `w`) | Immediate execution (Commands apply instantly) |
| Scripting / Automation | Difficult (designed for manual interaction) | Limited | Excellent (supports non-interactive single commands) |

- Partitions
    - MBR max partitions - 4
        - virtual MBR partitions are a thing. Ignore for this class
    - GPT max partitions - 128
    - Partitions on a disk allow for multi-booting or just creating a different organization structure
        - Multi booting: https://en.wikipedia.org/wiki/Multi-booting
        - Swap space (older concept, sometimes considered) https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-swapspace
        
- Filesystems
    - File systems - comparing metadata: https://en.wikipedia.org/wiki/Comparison_of_file_systems
        - Windows: NTFS, FAT32 / exFAT
        - Linux: ext4
    - `mkfs`
        - make a filesystem on a partition / block device
    - `blkid`
        - See label, UUID, filesystem type
    - `mount` and `/mnt`
        - `/mnt` is a standard folder for creating mount points
        - Persistent `home` directory: https://www.reddit.com/r/linuxquestions/comments/13z3eug/can_i_use_same_home_partition_on_multiple_systems/
        - `mount` partition / block device of filesystem to directory in linux tree
            - can be `/mnt` or `/share`... it's where you want to access the filesystem from
        - safely EJECT -> umount (unmount) filesystems
    - `dumpe2fs -h /dev/sda1`
        - dump filesystem information
        - Filesystem magic numbers are unique byte sequences embedded in a file, superblock, or file system header to verify format and structure
    - When do you "run out?"
        - File too large - takes up disk space / remaining available blocks
        - Too many files - each file takes up an inode and a block
        - inodes & blocks to write to are finite based on the partition size

Day 18:

- Overview: all the system directories in `/`: https://www.linuxfoundation.org/blog/blog/classic-sysadmin-the-linux-filesystem-explained
- `/boot`
    - The /boot directory contains files required for starting your system. Do I have to say this? Okay, I’ll say it: DO NOT TOUCH!. If you mess up one of the files in here, you may not be able to run your Linux and it is a pain to repair. On the other hand, don’t worry too much about destroying your system by accident: you have to have superuser privileges to do that.
    - Rabbit hole: `/etc/default/grub`
- kernel
    - Linux kernel: https://github.com/torvalds/linux
- init / systemd
- service files / processes that start on boot - daemons
    - Simply put, a service is a "background process" that is started or stopped based on certain circumstances. You are not required to manually start and/or stop it. A 'systemd service file' is a file that is written in a format such that systemd is able to parse and understand it, and later on do what you told it to do.
        - https://linuxhandbook.com/create-systemd-services/
    - A daemon (pronounced DEE-muhn) is a background process that starts automatically or runs silently in the background without any user interaction. Its job is to wait for specific system events or handle routine tasks quietly and consistently.
        - https://www.tecmint.com/linux-services-and-daemons/
- System calls: https://linuxhandbook.com/system-calls/
    - When running a computer, you interact with various programs that require system resources like network, filesystem, memory, and CPU. And here's where the concept of system calls kicks in! When a program requires a system resource, it sends a request for that resource to the kernel by making a system call.
- Rabbit hole: Cron jobs - special utility that allows time based scheduling of software / executable / script
    - https://cronitor.io/guides/cron-jobs
- Processes:
    - init process gets PID 1
    - all other processes have parent / child structure
    - process management commands: https://linuxhandbook.com/process-management-commands/
    - `/proc` is where kernel "manages" processes
        - /proc, like /dev is a virtual directory. It contains information about your computer, such as information about your CPU and the kernel your Linux system is running. As with /dev, the files and directories are generated when your computer starts, or on the fly, as your system is running and things change.
    - process priority: niceness
        - service files / processes that start on boot
    - zombie processes: child in memory, parent has not cleaned up
    - orphan process: parent completes, child still going; is adopted by init and cleaned up once complete


Day 19:

- compiled languages
    - translates before execution
    - hardware executes raw binary
    - platform dependent
    - syntax and type errors are caught during build
    - changes to source code must be recompiled
    - ex C, C++, Rust, Go
- interpreted languages
    - translates during execution
    - platform independent (assuming compatible interpreter available)
    - error detection happens at run time (hits line with breaking error)
    - code does not have to be rebuilt; changes to source code run at next hit
    - ex Python, Bash, Javascript, Ruby
- hybrid languages
    - Java has compiled bytecode; runs in JVM
- Compilation process (from the C / C++ perspective)
    - preprocessing (-E) - include headers, remove comments, expand macros
    - compilation (-S) - assembly
    - assembly (-c) - machine code (binary)
    - linking - merge object files and libs into single executable

- Side journeys
    - x64 vs x32 architecture
        - memory limit 
            - (x32 / x86) 4 GB RAM
            - x64 up to 16 exabytes
        - data processing
            - x32 handles data in 32-bit chunks w/ 32-bit registers
            - x64 has 64-bit registers
        - software compatibility
            - 64 bit processors & OSes are backward compatible
            - 32-bit OSes cannot run 64-bit software

Day 20:

- Exam 2

Day 21:

- (YouTube) Build all Linux Files utils in C by Hand - https://www.youtube.com/watch?v=gQRmSlcTq9c
    - Gut writes C source code to break down utils live `touch`, `cat`, `rm`, etc - pulls up man page refs for standard library functions
- Rabbit hole: many repos share the same name - be careful
    - https://github.com/search?q=minishell&type=repositories
- Level 1 - Single source code file, basic Makefile
    - https://github.com/antirez/kilo/tree/master
    - Clone repo. 
    - Review README - note no build instructions
    - Compile with `gcc` - `gcc -o kilo kilo.c`
    - Makefiles
        - set targets (invoked with `make`)
        - targets can have dependencies (if the .c file does not exist, why try to compile?)
        - when invoked, targets have steps that can be defined - mostly commonly is to compile or link libraries. Could be any valid command
        - Three common targets: `build`, `run`, `clean`
        - Format is:
            - `make` - first target runs by default
            - `make <TARGET>` - specify target to run
    - once compiled, inspect linked libraries
        - `ldd /path/to/kilo`
        - `ldd /bin/ls`
        - compare and note shared libraries
    - Clone on WINDOWS (assuming you have a C compiler there)
    - attempt to run `make`
    - note that WINDOWS does not have the same shared libraries
        - for each unfound lib, seek Windows equivalent
        - The header <termios.h> is a POSIX-specific API used for terminal I/O and does not exist natively on Windows.
        - Standard Windows environments (like MSVC or MinGW) utilize an entirely different console architecture (<windows.h> and winbase.h) to handle serial ports and terminal behaviors.
    - Stage 1 reverse engineering: `objdump program_name`
    - Makefiles can have OS queries - check out `ifeq` for comprehensive list
- Level 2 - Multi source file (no Makefile)
    - https://github.com/cesanta/slre/tree/master
    - `gcc -o slre unit_test.c slre.c`
- Additional `Makefile` / `make` resources
    - Repo that steps through Makefiles - easy to advanced: https://github.com/lifeissweetgood/makefile-tutorial/tree/master
    - Inspirational source of first resource. Simple html: https://www.cs.colby.edu/maxwell/courses/tutorials/maketutor/index.htm
- ELF vs EXE
    - ELF: 
        - Used in Linux, Android, and Unix-like systems.
        - Often has no file extension at all, or uses extensions like .elf, .bin, .so, or .o
    - EXE: 
        - Used in Microsoft Windows and ReactOS (based on the Portable Executable [PE] format)
        - Uses the .exe extension (along with related Windows formats like .dll or .sys)

Day 22:

- A good workflow
    - Breadboard project
    - Create Issues
        - Add comments to issues that are still in info gathering / idea phases
    - Assign team members to Issues
        - If dev sees need to break into sub Issues, create those
    - Team member creates a branch (preferably marked with which Issue it addresses)
    - Commits go on branch
    - Merge changes
        - via `git` by switching to the branch you are merging to, then `merge`
        - via Pull Request by selecting branch to merge to and branch to move from
            - PRs can require approvers
            - GitHub repos can have branch protection - no one pushes to main without a PR, for example
            - Professional terminology: LGTM stands for "Looks Good to Me".
    - In the workplace: Prune / delete branch, then Close Issue
    - In this course: Keep the branch, Close the Issue
    - Used department's GitHub Classroom project for demo
- One dev opinion: A successful git branching model: https://nvie.com/posts/a-successful-git-branching-model/
- Practice with git commands:
    - Learn git branching: https://learngitbranching.js.org/?locale=en_US
    - Visualizing git: https://git-school.github.io/visualizing-git/#free-remote
    - gitualize: https://gitualize.com/
- Visualize your branches: `git log --all --decorate --oneline --graph`

Day 23:

- Networking - Starting with the Server Side
- Servers serve
    - data
    - resources
    - services
    - applications
- Services
    - goal: run in background, start on system start at appropriate time (eg. after networking service is started)
    - Remember the service files are not the application / executable!  Just a definition for how to run the application
    - Executables can be complied programs or scripts - don't forget that execute permission!
    - Many compiled programs will point to / lookup a configuration file (or files) where user's can configure behavior
        - ports to bind to / settings / directories to reference
- Key examples: ssh, apache2 / nginx (web serving services)
    - installing apache2 in ubuntu installs dependencies, the program(s), the configuration files, service files, and enables and starts the service
    - apache configuration files set which port to listen on, where the site's files are, etc.
- Ports
    - 65,535 ports available - 0 through 1,028 usually have an intended service that listens
        - *intended* is the keyword here.  You can usually manipulate application configuration files to listen / bind to any port
        - Wiki - well known ports and the services using them: https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers


Day 24:

- Networking - Looking at the Client Side
- Clients request
    - select appropriate application for the protocol
    - protocols are defined in standards; client / server applications follow these standards to communicate
        -  A Request for Comments (RFC) is a publication in a series from the principal technical development and standards-setting bodies for the Internet, most prominently the Internet Engineering Task Force (IETF).
    - What service are you trying to use? What client application will allow communication with that protocol
    - HTTP / HTTPS
        - fetch content? wget
        - view / interact with web content? Chrome, Firefox, Opera, Zen
    - SSH (client side)
        - auth client
        - secure shell client
    - SFTP
        - transfer files?  sftp, Filezilla
- Example: 
    - I want to download and view a picture of a giraffe
    - Find a picture of a giraffe online. Look at the URL! It's being served via HTTPS!
        - https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSIF9PsQkFsK63n5jcfLAwqM-77PxpPIncRQkMstj22Iw&s
    - Download the picture using a client application - wget!
    - Side bar - what type of picture is is?  Remember the `file` command?
    - JPEG is a specific file type - it has its own standard - https://jpeg.org/jpeg/ - can't just `cat` it!
    - Install an application that can support JPEG viewing
        - Most photo viewers open a *window* - which means we need to be running a windowing service (X11 is pretty common in Linux)
        - The AWS instance is *only a Ubuntu server* - it is not running a Desktop application - it can't do windowing without additional work
        - Used `sftp` to download the file to my laptop
        - Ran a Linux photo viewer application - `feh` - opens window with image
- Making Networking Relatable - the Postal Service Analogy
    - Networking and the US Postal Service Analogy - https://www.youtube.com/watch?v=ieBsUvuSaAU    
    - When sending a LETTER (old school) you put TO and FROM address
        - FROM allows return to sender
        - TO states who to send to
        - Side bar: zip codes are critical to determining which buildings the letter routes to in transit: https://www.youtube.com/watch?v=1K5oDtVAYzk
    - Internet Protocol will require these same concepts: https://www.rfc-editor.org/info/rfc791/

Day 25 & 26:

- Networking - the Stuff in the Middle
- Everything is connected
    - Low Earth Orbit Visualization: https://platform.leolabs.space/visualization
        - GPS specifically: https://orbitalradar.com/?from=gps-satellite-tracker&ops=GPS
    - Undersea cables: https://www.submarinecablemap.com/
    - FCC (US) Broadband map: https://broadbandmap.fcc.gov/home?version=jun2026
    - Open Infrastructure Map: https://openinframap.org/#3.17/38.8/-91.06
        - Power, telecom, data centers, cell towers
- Network Mediums / Media Types: https://library.mosse-institute.com/articles/2023/09/network-media-types/network-media-types.html
    - Twisted-Pair Cable
        - CAT 5 / 6
    - Coaxial Cable
        - Features a central copper conductor surrounded by dielectric insulation, metallic shielding, and an outer jacket. Often used for cable TV and broadband cable internet connections.
    - Fiber-Optic Cable
        - Transmits data as pulses of light through glass or plastic strands using total internal reflection. Delivers high bandwidth, long transmission distances, and immunity to EMI.
    - Radio Waves (RF)
        - Propagate through the air (used by Wi-Fi, Bluetooth, and cellular/broadcast systems)
- Network interfaces - need an interface that will communicate on given medium / media
> Most laptops are going to have a wifi NIC.  Most devices are configured to use IPv4. You select a WiFi SSID (Service Set Identifier)
- Everything must follow the rules of the defined protocol
    - RFC list and titles: https://en.wikipedia.org/wiki/List_of_RFCs
    - Internet Engineering Task Force: https://en.wikipedia.org/wiki/Internet_Engineering_Task_Force
- IPv4 vs IPv6
    - Internet Protocols describe communication requirements - Protocol version, packet length, source IP, destination IP, checksum, next-level protocol (HTTP / 80, HTTPS / 443, SSH / 22)
    - IPv6 
        - RFC: https://datatracker.ietf.org/doc/html/rfc8200
        - Packet composition: https://en.wikipedia.org/wiki/IPv6_packet
    - IPv4 
        - RFC: https://www.rfc-editor.org/info/rfc791/
        - Packet composition: https://en.wikipedia.org/wiki/IPv4#/media/File:IPv4_Packet-en.svg
    - Why are we still mostly using IPv4?
        - Workarounds kept IPv4 alive: Technologies like Network Address Translation (NAT)
        - No direct IPv4 compatibility: IPv6 (128-bit) and IPv4 (32-bit) do not speak to each other directly, so organizations need translation or tunneling layers until everything supports IPv6
        - High cost and complexity: Upgrading routers, firewalls, and internal networks—and running both IPv4 and IPv6 ("dual-stack") during a transition—takes money, time, and specialized skills.
- Subnets & address blocks
    - IPv4 address blocks are already parsed out: https://en.wikipedia.org/wiki/List_of_assigned_/8_IPv4_address_blocks
    - There are specific reservations for private subnets: https://en.wikipedia.org/wiki/Private_network
> To communicate with IPv4, you need info to construct a packet
1. Connect to a wifi network
    - You get the following from a DHCP (Dynamic Host Control Protocol) server:
        - a lease time 
        - a private IPv4 address
        - a subnet mask of neighboring IPs (who you can talk to without a gateway)
        - a gateway address (where traffic goes if not in your network)
        - a DNS server address (query to translate domain names to IP addresses)
2. Open client application to make a request - let's say `https://pilot.wright.edu`
    - next level protocol = HTTPS = 443. 
    - Source address = your private IP
    - Destination address determined from DNS query
        - See this step with `nslookup pilot.wright.edu`
    - Destination address will be outside local subnet - ROUTE TABLE TIME!
    - Request is sent to gateway address
    - Usually network hops occur to get to destination
        - See this step with `traceroute pilot.wright.edu`
        - Network Address Translation (NAT) converts source IP with needed IP to keep communicating on different network scales
            - local to Wright State, on networks maintained by ISPs, then to the network the server is hosted on
            - this role is usually delegated to Border Gateways
3. Server gets request on next-level protocol port
    - Application listening on port processes request - in this case, for `pilot.wright.edu` - "fetch the homepage of Pilot"
    - Application returns content to source address
> Most networking apps are going to use one of three protocols - TCP, UDP, or ICMP
- TCP (Transmission Control Protocol) prioritizes reliable, ordered delivery over a connection
    - HTTP, HTTPS, SSH, SFTP - where accuracy and completeness matter
- UDP (User Datagram Protocol) prioritizes low latency and speed without delivery guarantees
    - Live video/audio streaming, online gaming, VoIP calls, and DNS queries where low delay matters more than losing occasional packets
- ICMP (Internet Message Control Protocol) network-layer protocol in the Internet protocol suite that network devices use to send error messages and operational status updates


Day 27: 

- Networking - How do you protect it?
    - https://www.youtube.com/shorts/AZzSgtLz5rs
- Firewalls can be virtual or physical devices (or configured on individual systems)

- How do websites get "known"
    1. Build a website (content)
    2. Pick an application server (Apache / Nginx / etc)
    3. Assign the server a public IP
    4. Purchase / lease a domain name
        - Top level domains: https://en.wikipedia.org/wiki/List_of_internet_top-level_domains / https://en.wikipedia.org/wiki/List_of_English-language_generic_internet_top-level_domains
    5. Associate the domain name with the public IP of the server
    6. Use a Certificate Authority to get a digital certificate for your domain name
        - https://www.digicert.com/blog/what-is-a-certificate-authority
    7. On server, add the certificate private / public files; configure application to use HTTPS & digital certificates
    8. When client browser connect to server, server sends *public* certificate
    9. Browser contacts certificate authority to validate
    10. Client generates a session key and encrypts it using the public key
    11. The server receives the encrypted session key and decrypts it with the private key
    12. Now that both the client and the server hold the same session key (symmetric encryption), the encrypted data is transmitted in a secure bi-directional channel
    - TLDR How HTTPS works: https://bytebytego.com/guides/how-does-https-work/
- Networking - Immersion Resources
    - Network Chuck: https://www.youtube.com/@NetworkChuck
- Networking - Troubleshooting / Testing
    - What is my ip: https://www.whatismyip.com/
        - Your device shows its private IP — the address your router assigned it inside your own network, usually starting 192.168. or 10.0. Websites never see that one. They see your public IP, the single address your ISP assigns to your whole connection, which every device in your home shares.
        - Your router translates between the two, so a phone, laptop, and TV can all browse at once while appearing externally as one address. Neither address is wrong; they answer different questions. Use the private address to reach a device on your own network, and the public one for anything outside it.
    - ICMP Internet Message Control Protocol - does not use TCP / UDP ports
        - network-layer protocol in the Internet protocol suite that network devices use to send error messages and operational status updates.
        - `ping` - ping utility to test host reachability and measure round-trip latency
        - destination unreachable / time exceeded
        - ICMP should be "protected" to secure against attacks: https://www.cloudflare.com/learning/ddos/glossary/internet-control-message-protocol-icmp/
    - Speed Test: https://www.speedtest.net/
        - Speed upload / download.  Useful for measuring if if things are "slow" and you want to check if it's the app or the whole network
    - DownDetector: https://downdetector.com/
        - open spot for reporting a service is having an issue.  Anyone can make a report - not the most reliable, but good spot to check if others are having troubles
- Useful side bars:
    - Product privacy reviews
        - Mozzila Foundation: https://www.mozillafoundation.org/en/nothing-personal/
        - Berkman Center Transparency: https://hub.transparency.berkmancenter.org/

Day 28:

- Final Exam review?
