# Introduction to Guardian System Operations
Most Compaq NonStop™ Kernel operating system users regularly interact with their systems in the Guardian environment. The Guardian environment contains many programs, tools, and utilities that perform most of the core tasks involved in operating a NonStop
 Kernel system, including:
* Basic file management
* Security management
* Working with the print spooler
* Tape operations
* Backups
* Event monitoring

## Part I. using TACL as the interface between you and your Compaq NonStop
 Kernel operating system:
* Section 2 Getting Started With TACL
* Section 3 Managing Files With TACL
* Section 4 Starting and Controlling Processes With TACL
* Section 5 Defining Function Keys and Writing Macros
* Section 6, Creating and Using DEFINEs

## Getting Started With TACL

TACL program is most often used interactively as a command interpreter:
 disk $SYSTEM.SYSnn.TACL, 

To access your system and establish communication with a TACL process, use the TACL LOGON command. To log on at a terminal controlled by Safeguard,

1. Blind Password Logon

LOGON SUPPORT.STEIN 
       TACL 1> LOGON SUPPORT.STEIN
       Password:

       TACL 1> LOGON 6,66
       TACL 1> LOGON SUPPORT.STEIN,ABT 

2. Full Logon
       TACL 1> LOGON 6,66,ABT
       *ERROR* Invalid user name or password

3. TACL Logging Off With TACL