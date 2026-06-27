# HACKERS
A hacker is someone who uses technical knowledge to find or exploit weaknesses in computers, networks, or software.


# TYPES OF HACKERS
1. **_Black hat hacker_** --> Illegal
2. **_White hat hacker_** --> Legal
3. **_Purple hat hacker_** --> Works on both side


# BYPASSING THE PASSWORD TO OUR CHOICE
* Open cmd.
* Type net users -->To check username.
* net user [username] [new_password] --> To change into new password


# BYPASSING PASSWORD AT THE USER ENTRY LEVEL
If you want to gain targeted/victim access to the computer or any other system, try undergoing the following steps;
1. Go to advanced options. If you cannot find the advanced options, go to settings ---> search restart ---> select turn off for advaned options ---> select restart
2. When the advanced options interface appears, go to troubleshoot ---> command prompt.
3. The default X: drive will be chosen. Change the directory to C:(i.e using cd command)
4. Execute command ren utilman.exe utilman_backup.exe. This command is used for renaming the utilman.exe file to utilman_backup.exe
5. Execute command ren cmd.exe utilman.exe. This command is used to rename the cmd.exe file to utilman.exe
6. Select continue.
7. Now when the starting enter the password for user screen popups, select the acessories icon on bottom right side. Instead of accessories options command prompt pops up and you can change the password using net user command used above.

Here, after logging into the user, the cmd will not work because we have renamed the cmd as utilman to get the cmd on the acessories icon.

Now, to make sure every system becomes normal as default;
1. Run Windows Powershell as administrator
2. Execute command sfc /scannow. 
