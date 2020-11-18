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
LOGOFF

4. Changing Your Password 
    4> PASSWORD BASKET 
    THE PASSWORD FOR USER (006,066) HAS BEEN CHANGED


### A Successful Logon

Good Morning. Welcome to \MELTACL (T9205D10 - 08JUN92), 
Operating System D10COPYRIGHT TANDEM COMPUTERS INCORPORATED 1985, 1987, 1988, 1989, 1991, 1992
CPU 1, backup process in CPU 2February 20, 1992 9:15:23

(Invoking $SYSTEM.SYSTEM.TACLLOCL)(Invoking $GERT.STEIN.TACLCSTM)1> 


### Displaying Your Information
10> WHO
> Home terminal: $TJ3.#33TACL 
> process: \MEL.$TJ33
> Primary CPU: 5 (VLX)  
> Backup CPU:     4 (VLX)
> Default Segment File: $STEIN.#6539  
> Pages allocated: 8  
> Pages Maximum: 1024  Bytes 
> Used: 13364 (0%)  
> Bytes Maximum: 2097152
> Current volume: $GERT.STEIN
> Saved volume: $GERT.STEIN
> Userid: 6,66  
> Username: SUPPORT.STEIN  
> Security: "UUUU"


### Displaying Information About Other Users
13> USERS 6,*
13> USERS *
14> USERS PAYROLL.*

### Using Your Command History
The exclamation point (!) command recalls a specific command like the ? command does, and immediately executes the command

16> HISTORY 
7> STATS *, USER8> STATUS *, USR
9> STATUS10> WHO
11> USERS SUPPORT.STEIN
12> USERS 6,66
13> USERS 6,*
14> USERS PAYROLL.*
15> USERS *
16> HISTORY
17> HISTORY 4 
14> USERS PAYROLL.*
15> USERS *
16> HISTORY17> HISTORY 4

***

12> HISTORY
12> HISTORY 4

18> ! 14
18> USERS PAYROLL.*

18> ? PAS
18> PASSWORD 

18> ! 14
18> USERS PAYROLL.* 
19> ! -8
19> USERS SUPPORT.STEIN 
20> ! US
20> USERS * 




