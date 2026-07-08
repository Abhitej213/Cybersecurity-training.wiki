# JOHN THE RIPPER
John the ripper is a tool which is used to crack hash functioned files. Here we are going to crack zip/rar folders using john tool. But the problem is , the tool only cracks hash folders. 

# STEP BY STEP PROCEDURE OF CRACKING PASSWORDS
* First, we need to have a protected zip/rar file on kali linux terminal.
* On terminal, execute command "zip2john [file].zip >  [hash].txt". This command helps us to convert zip/rar file into hash file.
* Now, execute command "john --wordlist=/usr/share/wordlist/rockyou.txt [hash].txt". This command now performs brute force attack using john and wordlist tool.

OR

Execute command "john --incremental [hash].txt". Here, instead of wordlist, incremental is used
* The difference between wordlist and incremental command is that, the wordlist searches for random names and  cross matches it. But incremental command checks line-by-line in proper order.
* The password will be shown after brute force is done.
