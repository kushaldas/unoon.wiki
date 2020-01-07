Welcome to the unoon wiki!

# Idea

Want a system which will notify the user for any process which will open/create a network connection, either locally or to a remote system. This will help to detect any malware connecting back to the C2 or reverse shell or a web shell.

## Main window



This is window the users can see after starting the application. We have a table widget, and three tabs to showcase existing processes. The first tab is for '''Current process''' which are not in a whitelist, any new process creating a network connection will show up here.

We have the following headings, "Name", "Process ID", "Parent ID", "TTY", "User", "CWD". The first column will show the full command line arguments on hover.

The second tab is the similar looking, but, for the processes which have been marked as a whitelist process. 

NOTE: always mark processes with full paths for security reason in the whitelist.

The third tab contains the similar information, but, for all the processes (whitelist or not) while the application is running.

== Notification dialog ==

Here we are showing the same  "Process full command line", "Process ID", "Parent ID", "TTY", "User", "CWD" for the new processes. 

