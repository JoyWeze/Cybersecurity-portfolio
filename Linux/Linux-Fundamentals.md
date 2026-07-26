# Linux Fundamentals

> A summary of the Linux concepts learned through the Hack The Box Academy Linux Fundamentals module.

| Platform | Hack The Box Academy |
|----------|----------------------|
| Module | Linux Fundamentals |
| Status | In Progress |


# Overview

Linux is one of the most widely used operating systems in cybersecurity, cloud computing, and server administration. This module introduced the Linux operating system, its architecture, file system, command-line interface, package management, process management, and essential commands used for system administration.


# Topics Covered

## Linux Architecture

I learned how Linux is structured and how its components interact.

The architecture includes:

- Hardware
- Kernel
- Shell
- System Utilities

I also learned the role of each layer and how the kernel acts as the bridge between hardware and software.


## Linux File System

I studied the Linux File System Hierarchy Standard (FHS) and the purpose of important system directories.

Some of the directories covered include:

- `/`
- `/bin`
- `/boot`
- `/dev`
- `/etc`
- `/home`
- `/lib`
- `/media`
- `/mnt`
- `/opt`
- `/root`
- `/sbin`
- `/tmp`
- `/usr`
- `/var`

I also learned the difference between absolute and relative paths.


## Shell and Command Line

I gained an understanding of:

- Terminal emulators
- Command Line Interface (CLI)
- Shell prompts
- Shell variables
- Common escape characters

I also learned how to obtain help using:

- `man`
- `help`
- Command documentation


## Navigation and File Management

I practiced navigating the Linux file system using commands such as:

- `pwd`
- `ls`
- `ls -l`
- `ls -la`
- `cd`

These commands are essential for moving around and managing files within Linux.


## Vim Editor

I learned the basics of the Vim text editor, including its different modes:

- Normal Mode
- Insert Mode
- Visual Mode
- Command Mode

---

## Searching for Files

I explored different ways to locate files and directories using:

- `which`
- `find`
- `locate`

I also practiced using `find` with filters such as:

- File type
- Owner
- Size
- Modification date
- Executing commands on search results


## Remote Access with SSH

I learned how Secure Shell (SSH) enables secure remote access to Linux systems and how it is commonly used by system administrators.


## Input, Output and Redirection

I learned about Linux standard streams:

- Standard Input (stdin)
- Standard Output (stdout)
- Standard Error (stderr)

I also practiced redirecting input and output using operators such as:

- `>`
- `>>`
- `<`
- `2>`
- `2>>`


## Text Processing

I learned several commands for viewing and processing text files, including:

- `cat`
- `less`
- `more`
- `head`
- `tail`
- `sort`
- `grep`
- `cut`
- `awk`
- `column`
- `wc`

These tools are useful for analysing logs, extracting information, and automating tasks.


## Regular Expressions

I learned how regular expressions (Regex) can be used to search, match, and filter text efficiently.


## Package Management

I explored different package managers used across Linux distributions, including:

- `apt`
- `dpkg`
- `aptitude`
- `snap`
- `pip`
- `gem`

I also learned how software can be installed, updated, and removed from Linux systems.


## Git

I was introduced to Git as a version control system and learned the basics of managing projects and tracking changes.


## Services and Processes

I learned how Linux manages running programs and background services.

Topics included:

- Processes
- Daemons
- System Services
- Systemd
- SysV Init

Common commands practiced include:

- `ps aux`
- `grep`
- `systemctl`
- `systemctl list-units --type=service`


# Skills Gained

- Linux Command Line
- Linux File System
- File Navigation
- File Searching
- SSH
- Vim
- Standard Streams
- Text Processing
- Regular Expressions
- Package Management
- Process Management
- System Services
- Git Fundamentals


# Key Takeaways

- Developed confidence using the Linux command line.
- Understood the Linux file system and directory structure.
- Learned to search for, manipulate, and analyse files.
- Gained practical experience with package management and system services.
- Built a strong Linux foundation for cybersecurity and system administration.


# References

- Hack The Box Academy – Linux Fundamentals
- Linux Manual Pages (`man`)