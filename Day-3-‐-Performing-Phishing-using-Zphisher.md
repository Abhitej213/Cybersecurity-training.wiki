# IMP KALI LINUX COMMANDS
* nmap --> network mapping
* nmap -p- [target_domain] --> To scan open ports.
* ping [domain_name] --> to check service alive or not(also use for finding ip adress).
* nmap -P -Pn --> Works as ping, but performed inside nmap.
* nmap -sV --> Service version of targeted one.

# PERFORMING PHISHING ATTACK
1. Find any zphisher tool from the github and install it on your linux.
ex: git clone --depth=1 https://github.com//[profile]. This downloads cloned directory of zphisher tool.
2. Execute the commands;

    cd zphisher --> This command changes the directory towards the installed zphisher tool.

    bash zphisher.sh --> This command performs bash automation for zphisher.

3. There loads many social media platform applications used in everyday life, like instagram, facebook, snapchat, etc. Select on which platform you want perform phishing.
4. If your target connects on the same network as you have connected, use 1st option, i.e localflare
5. If your target uses different network surrounding, use cloudflare option.
6. The tool generates the link, send the link to your targeted system. If the targeted user opens the link, and login the credentials with password, the information will be sent towards your system.
