**NE-Assignent** <br>
**Overthewire bandit level 0-27**

**Jawadul Husni A.S**<br>
**IT13085940**
****
Bandit Level 0 → Level 1

The password for the next level is stored in a file called readme located in the home directory. Use this password to log into bandit1 using SSH. Whenever you find a password for a level, use SSH to log into that level and continue the game.

![](https://lh4.googleusercontent.com/DZeR4XuAzb5ND-MHEOKIoBIH77JKP6jwi3PXrDhg0mUxqjzhBPhqJsFB9oI0ftB4T8b4MHgJQMX-WDE=w1340-h485)

****

Bandit Level 1 → Level 2

The password for the next level is stored in a file called - located in the home directory
![](https://lh5.googleusercontent.com/SoTtdm_koYL2fx3h3GMTrw8W8xlkzT2yYSMky251l6vQrZv9QV85jxQoBXEs6I0lbvoH3GtJuehvG54=w1340-h485)
****
Bandit Level 2 → Level 3
Level Goal

The password for the next level is stored in a file called spaces in this filename located in the home directory
![](https://lh5.googleusercontent.com/jKitX0XqgQABJBGhIhl7yIdrqzkj6cyqaUnFyy8e4F4SqwXTa8672yLPsWkEf4tqA09gK9Y9PZVUwk0=w1340-h485)
****
Bandit Level 3 → Level 4
Level Goal

The password for the next level is stored in a hidden file in the inhere directory.
![](https://lh4.googleusercontent.com/GQfF-h02gsKxWUfXN0Bmtn6tFr1uo7MsIZ4LJn_Miha8_XkngpmuRpnNoQj78VX_xn2fyW_g1i1-3wc=w1340-h485)
****
Bandit Level 4 → Level 5
Level Goal

The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the “reset” command.
![]()https://lh6.googleusercontent.com/J_EzcF5N-oXEmG0DzN85X3rpnwXiVPsWp06qRGVLIrJxbeI4rZ9GVwghoutOjqf_jRKUMFQ-w0CS20Q=w1340-h485
****
Bandit Level 5 → Level 6
Level Goal

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties: - human-readable - 1033 bytes in size - not executable
![](https://lh6.googleusercontent.com/N8PAklfgnJPsu7aduYvR1IQ2V86SfOjxUKxmKT7sXI8GKFGCJqODjZoKXgh93iFgBRF1_ypwMcUN8PI=w1340-h485)
****
Bandit Level 6 → Level 7
Level Goal

The password for the next level is stored somewhere on the server and has all of the following properties: - owned by user bandit7 - owned by group bandit6 - 33 bytes in size
![](https://lh5.googleusercontent.com/GDYmH9-1VO0t2PEKbhL-8BeBvaOjk-INjkVZyDu2rEc4Ux_L24vNuMw_O2zXxpxoMWO_ASwuRipcHyc=w1340-h485)
****
Bandit Level 7 → Level 8
Level Goal

The password for the next level is stored in the file data.txt next to the word millionth
![](https://lh6.googleusercontent.com/V_64aERBY0WeNKota2_ik4CfIqsU2BmgciWImEbJO1VXtLSjDYkVdiSTTxup4QlQjlRUDdUsDx1gX5g=w1340-h485)
****
Bandit Level 8 → Level 9
Level Goal

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once
![](https://lh6.googleusercontent.com/RDW1HybFGaz7NXPB3Qw5a5hbKOQpTRTWVANNNYy6iAEl10ypHKlPbLJB5WEwoUQXkV9W4ViGZdQbprA=w1340-h485)
****
Bandit Level 9 → Level 10
Level Goal

The password for the next level is stored in the file data.txt in one of the few human-readable strings, beginning with several ‘=’ characters.
![](https://lh6.googleusercontent.com/we5Z70quhs8QYt06VKJ6QNOYk3vS7VK0kPcK-l1OQFDuO5JyMjZsBDKkUvSW16X29P78I_kqS0NSk2U=w1340-h485)
****
Bandit Level 10 → Level 11
Level Goal

The password for the next level is stored in the file data.txt, which contains base64 encoded data
![]()
****
Bandit Level 11 → Level 12
Level Goal

The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions
![]()
****
Bandit Level 12 → Level 13
Level Goal

The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work using mkdir. For example: mkdir /tmp/myname123. Then copy the datafile using cp, and rename it using mv (read the manpages!)
![]()
****
Bandit Level 13 → Level 14
Level Goal

The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level. Note: localhost is a hostname that refers to the machine you are working on
****
Bandit Level 14 → Level 15
Level Goal

The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.
![]()

****
Bandit Level 15 → Level 16
Level Goal

The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL encryption.

Helpful note: Getting “HEARTBEATING” and “Read R BLOCK”? Use -quiet and read the “CONNECTED COMMANDS” section in the manpage. Next to ‘R’ and ‘Q’, the ‘B’ command also works in this version of that command…
![]()
****
Bandit Level 16 → Level 17
Level Goal

The password for the next level can be retrieved by submitting the password of the current level to a port on localhost in the range 31000 to 32000. First find out which of these ports have a server listening on them. Then find out which of those speak SSL and which don’t. There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.
![]()
****
Bandit Level 17 → Level 18
Level Goal

There are 2 files in the homedirectory: passwords.old and passwords.new. The password for the next level is in passwords.new and is the only line that has been changed between passwords.old and passwords.new

NOTE: if you have solved this level and see ‘Byebye!’ when trying to log into bandit18, this is related to the next level, bandit19
![]()
****
Bandit Level 18 → Level 19
Level Goal

The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.
![]()
****
Bandit Level 19 → Level 20
Level Goal

To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used to setuid binary.
![]()
****
Bandit Level 20 → Level 21
Level Goal

There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost on the port you specify as a commandline argument. It then reads a line of text from the connection and compares it to the password in the previous level (bandit20). If the password is correct, it will transmit the password for the next level (bandit21).

NOTE: To beat this level, you need to login twice: once to run the setuid command, and once to start a network daemon to which the setuid will connect.

NOTE 2: Try connecting to your own network daemon to see if it works as you think
![]()
****
Bandit Level 21 → Level 22
Level Goal

A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.
![]()
****
Bandit Level 22 → Level 23
Level Goal

A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

NOTE: Looking at shell scripts written by other people is a very useful skill. The script for this level is intentionally made easy to read. If you are having problems understanding what it does, try executing it to see the debug information it prints.
![]()
****
Bandit Level 23 → Level 24
Level Goal

A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

NOTE: This level requires you to create your own first shell-script. This is a very big step and you should be proud of yourself when you beat this level!

NOTE 2: Keep in mind that your shell script is removed once executed, so you may want to keep a copy around…
![]()
****

Bandit Level 24 → Level 25
Level Goal

A daemon is listening on port 30002 and will give you the password for bandit25 if given the password for bandit24 and a secret numeric 4-digit pincode. There is no way to retrieve the pincode except by going through all of the 10000 combinaties, called brute-forcing.

****
Bandit Level 25 → Level 26
Level Goal

Logging in to bandit26 from bandit25 should be fairly easy… The shell for user bandit26 is not /bin/bash, but something else. Find out what it is, how it works and how to break out of it.
![]()
****
Bandit Level 26 → Level 27
![]()
****
****