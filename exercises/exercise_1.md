# Exercise 1 - Sysadmin

In this exercise, you will go more into system administration such as user management, password management, processes and logging.

## 0. User management

Now you'll practice some basic user management in linux

a) Start with creating 3 users Anna, Bob and Carin

b) Give Anna and Bob a password

c) Check `/etc/shadow` file on all 3 users password informations. What do each field mean?

d) Check all of the users in `/etc/passwd`, what do each field mean?

e) Use Anna to SSH in and change the password as the user Anna

f) Anna has forgotten her password and asks you to help reset it.

g) Make Bob's account expire. Try login with Bob. Make the account active again and login with Bob.

h) Give Bob sudo privileges. Try to view a file that requires root privileges with Bob

i) Now use your account to logout Bob from his session and then delete Anna, Bob and Carin.

## 1. Processes

a) Use the ping command to ping duckduckgo.com. Is this process in the foreground or background?

b) Interrupt this process

c) Now run the ping in the foreground first and then stop it with ctrl+z and then move it to run in the background.

d) Kill the job by `kill %n`

d) Start 3 pings in the background

e) Then kill all of them using `pkill ping`

## 2. Log files

We'll firstly investigate `/var/log`

a) Go to /var/log - list and filter for boot.log and dnf.log. Which of these can your regular user read?

b) Print both of these files to the terminal

c) Use less with -R flag to open boot.log with correct color coding. If the file is empty, it means that it has just logrotated, so then you could pick a logrotated boot.log instead. Then inside of less and try these to navigate

| command              | explanation                                                       |
| -------------------- | ----------------------------------------------------------------- |
| j or ↓               | down 1 line                                                       |
| k or ↑               | up 1 line                                                         |
| f or ctrl+f or space | forward one window                                                |
| g                    | to top                                                            |
| G                    | to end                                                            |
| 30g                  | jump to line 30                                                   |
| 5j                   | 5 lines down                                                      |
| /error               | forward search for error                                          |
| ?error               | backward search                                                   |
| n                    | go next match                                                     |
| N                    | previous match                                                    |
| &error + enter       | filter only lines containing error, press &+enter to clear filter |
| -N                   | toggle line number                                                |
| -S                   | toggle line wrapping                                              |
| -i                   | toggle case-insensitive searching                                 |

You may not have error so just search for something else like boot.

d) Now use `less -R` to open dnf.log. Filter out all critical errors.

e) Same as d but filter out different log levels one by one. Here are the log levels and their meaning

| Level          | Severity   | Meaning                                      |
| :------------- | :--------- | :------------------------------------------- |
| **`DEBUG`**    | Lowest     | Detailed diagnostic info for troubleshooting |
| **`INFO`**     | Normal     | Routine events confirming normal operation   |
| **`WARNING`**  | Low/Medium | Unexpected issue, but the program continues  |
| **`ERROR`**    | High       | A specific task or command failed            |
| **`CRITICAL`** | Highest    | Fatal failure; program must stop             |

f) Search for all logrotated files in /var/log

<!-- As all logrotation files in RHEL is configured with dateext by default  -->

## 3. Logging with journalctl

a) Check in /run/log and /var/log to see if the journal logs are volatile or persistent.

b) Go find the journal directory and run `head -n 5` on system.journal. As you can see the format is in binaries and head is basically trying to translate it to text, which gives out gibberish. This is because system.journal encodes raw numbers, offsets, and compressed data rather than text characters.

d) Find out who opened a sudo session the last hour?

e) Check gdm or sshd since today 

f) View the newest 20 journal entries in reverse chronological order (newest at the top). 

g) journald forwards the messages to rsyslog that writes them to these log files
- /var/log/messages
- /var/log/secure
- /var/log/cron

Cross check to see if you can find the logs in journalctl also in the various log files.


## Glossary

Fill in this table either by copying this into your own markdown file or copy it into a spreadsheet if you feel that is easier to work with.

| terminology        | explanation |
| ------------------ | ----------- |
| log                |             |
|                    |             |
| process            |             |
| nohup              |             |
| thread             |             |
| jobs               |             |
| ctrl+z             |             |
| ctrl+c             |             |
| foreground process |             |
| background process |             |
| /proc              |             |
| ps                 |             |
| pstree             |             |
| kill               |             |
|                    |             |
|                    |             |
| lsof               |             |
|                    |             |
| nice               |             |
| signals            |             |
| SIGTERM            |             |
| SIGKILL            |             |
| SIGINT             |             |
| SIGHUP             |             |
| fork()             |             |
| exec()             |             |
| wait()             |             |
| exit()             |             |
| zombie process     |             |
|                    |             |
|                    |             |
