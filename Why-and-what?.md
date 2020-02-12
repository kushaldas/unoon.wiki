## A desktop intrusion detection system

The idea is to have a simple enough desktop tool as Intrusion Detection System (IDS). It will monitor the system's behavior and information user (via notifications) for suspected events.

A major part will be to figure what about of notifications are okay to show, and what all are absolute must to inform the user. 

## What all things do we want to track?

### Any network connection made via a process

The tool will monitor for any network connection made via any process in the system. This also means it will create too many notifications (think about how many new connections your browser is doing all the time). There has to a simple way to mark an executable (for certain amount of time or for always) to disable the notification, but, it should log the information in the database anyway.

Think about a malware via a PDF file, or an executable downloaded from Internet, which connects to a servers and either allow attackers to access your system, or automatically get data out from your system. The IDS should be able to notify the user. 

There should be options to block from any of the notification dialog:

- [ ] Block the given IP address it is connecting. 
- [ ] Block the whole process from any kind of network access.

### Monitor special purpose file access

The user can mention a list of files, which the tool will monitor for any access. Say, you have your gpg private key on the same system or `ssh` private keys, and the tool will notify the user any time a process accesses those. 

For journalists or activists, they can monitor a whole directory containing special secret documents, or chat logs which should be accessed by any random process/command in the system.

### Changing user 

The system will monitor anytime a command will execute via a different user, think for every `sudo` or `su` calls. This also includes any user login.

### Monitor particular commands

There are a group of commands which are mostly not used in a daily desktop computer usage. But, they are (example: `nc`) used as standard tools to break in.


... to be updated more.