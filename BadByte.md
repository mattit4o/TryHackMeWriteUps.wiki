# TryHackMe room BadByte writeup

This is a free walkthrough room by electronforce and Raccoonijna 

You have to Infiltrate BadByte and help us to take over root, each task teaches you a little more.  Some really good and hard tasks to get you thinking.

## Task1 - Deploy the Machine

Standard deployment - also time to start your attack box.

## Task2 - Reconnaissance

Nmap of the machine.  

Most of us will use our standard nmap options - I use `-sC` and `-sV` normally.  This is a little reminder that there are lots of options and you have to use a couple to progress.

running `nmap -p- -vv <machine ip>` scans all the ports and gives verbose output.  You can keep an eye on the output so you spot the open ports.

Once you have the ports you can then use `nmap -A -p port1, port2, port3 <machine ip>` to get from information about the services that are running.

## Task 3 - Foothold

John the ripper

## Task 4 - Port Forwarding

SSH using -i id_rsa and create proxy
Dynamic port forwarding and proxychains

then single port local forward

## Task 5 - Web Exploitation

run nmap --script scan or another scan to find the CMS system and any vulnerable plug ins

Bit of googling to check CVE numbers for the plugins and downloading rb files and updating Metasploit to test POC proof of concept

## Task 6 - Privilege Escalation

Once connected using Metasploit, locating files via basic linux enumeration.  
And guessing what the user has changed their password to.

Once you have it then the flag is yours








