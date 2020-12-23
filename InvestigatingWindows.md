# Investigating Windows - A TryHackMe Subscriber room

This room is a typical example of what an IT person would potentially find when they find a server that has been attacked.

The challenge has a few tasks to see if you can locate how and when the compromise has occurred. 
You connect to the machine using RDP through the TryHackMe website.

***
## Initial recon

When you start the Server there does not appear to be anything initially running.  However a popup soon appears.. saying that the .Net Framework 3.5 could not be install.

You can get to the cmd.exe prompt.
You can open Windows Explorer - you can see from the recent files there has been some activity in c:\tmp, c:\inetpub\wwwroot and c:\windows\system32\drivers\etc\hosts

## Tasks

#1 Whats the version and year of the windows machine?

Running "Ver" at the cmd prompt reports Microsoft Windows [Version 10.0.14393] 
And Checking Control panel -> System and Security > System (or properties on "This PC")  shows the version of the operating System

#2 Which user logged in last?

Check Security Event Logs using Event Viewer
Use Filters to reduce number of events


#3 When did John log onto the system last?
   Answer format: MM/DD/YYYY H:MM:SS AM/PM

#4 What IP does the system connect to when it first starts?


#5 What two accounts had administrative privileges (other than the Administrator user)?
   Answer format: username1, username2

#6 Whats the name of the scheduled task that is malicous.

#7 What file was the task trying to run daily?

#8 What port did this file listen locally for?

#9 When did Jenny last logon?

#10 At what date did the compromise take place?
Answer format: MM/DD/YYYY


#11 At what time did Windows first assign special privileges to a new logon?
Answer format: MM/DD/YYYY HH:MM:SS AM/PM

#12 What tool was used to get Windows passwords?

#13 What was the attackers external control and command servers IP?

#14 What was the extension name of the shell uploaded via the servers website?

#15 What was the last port the attacker opened?

#16 Check for DNS poisoning, what site was targeted?










