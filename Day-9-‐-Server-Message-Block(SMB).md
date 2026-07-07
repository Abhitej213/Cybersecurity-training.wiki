# PORT EXPLOITATION VIA SMB
This process is no different from the previous port exploitation. Here, we are gaining access from exploiting samba. The below are the steps for exploiting samba;
* Run msfconsole.
* Execute command "Search samba". This command searches for every activities that involves the key word 'samba'.
* Search for usermap_script that has been used. This is our entry point.
* Check the appropriate serial number and run "use [sl_no]".
* Run "show options".
* Now configure RHOSTS ip address to target ip address.
* After configuring, execute "run"
* Now we have access to the target directories, files, etc.
