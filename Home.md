Welcome to the cmd_line_fu wiki!

# Introduction
This project is completed by Steven Suh and Young Lee for ACIT 4421. We compiled commands we found impressive from the commandlinefu website and put them on github. 

# What commandlinufu.com is 
It is an website that hosts creative ways that people use command line to solve a problem.

On the top right there are four options 
* Latest
* All time greats
* Hot this month
* The wicked
* Random

Feel free to browse around this very nerdy website.

You will find a trivial and time (life) saving command

That will change your life :p 

# Steven's Commands
Steven has more in his files in different formats, but if he has to choose for the wiki,

## curl

**Find weather**
    
    curl wttr.in

**Find public address**
    
    curl ifconfig.me
    
## sed

** print a specific line **

    sed -n '4p' 
    sed '4!d'

## history 

** list commands that you use often **

    history | awk '{a[$2]++}END{for(i in a){print a[i] " " i}}' | sort -rn | head

** repeats last command **

    !!
    
** repeats the nth command in the history **

    !n

## ping

** ping all hosts on 192.168.1.0/24 **

    ping -b 192.168.0.255

# Young's Commands
## awk

    process and manipulate data and produce formatted reports

**Remove duplicate entries in a file without sorting.**

    awk '!x[$0]++' <file>

   - Finds duplicates in a file without soring, which reorders the contents
   - awk will not reorder the content, and still finds and removes duplicates which can be redirected into another file

## tar

    write files to or retrieve files from an archive storage</p>

**Simple tar command**

    tar -cvzf file.tar.gz path

    - Simple command to a tar path

## kali

**Make Kali Linux look less suspicious by making the desktop look more like a Windows machine**

    kali-undercover

    - To revert back to Kali's original desktop, redo the same command with no options

## netstat

    generates displays that show network status and protocol statistics

**Show tcp connections sorted by Host / Most connections**

    netstat -ntu|awk '{print $5}'|cut -d: -f1 -s|sort|uniq -c|sort -nk1 -r

## mkdir

    make directory

**Apply a command on files with different names**

    mkdir -p -v /home/user/tmp/{dir1,anotherdir,similardir}

# Conclusion
## Commands that Steven likes from Young's selection.
* awk '!x[$0]++' <file>
  * oooh I will use that also, I hate duplicates
* kali-undercover
  * I definitely want to try.

## Commands that Young likes from Steven's selection.
* watch -n 1 "netstat -tpanl | grep ESTABLISHED"
  * monitoring TCP connections sounds pretty handy
* history | awk '{a[$2]++}END{for(i in a){print a[i] " " i}}' | sort -rn | head
  * super

We had fun and nerded out doing this project. We will definitely keep and use one or two for our long careers ahead. See you :)