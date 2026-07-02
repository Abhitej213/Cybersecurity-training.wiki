# TYPES OF NETWORKING
1.  **_TCP_** : It is a 3 way handshake. Mainly works on HTTP,HTTPS and DHCP. It is the most secured networking

**WORKING**
* Consider a user and aa server trying to establishing a handshake.
* The user sends Synchronization request, called as SYN, to the server.
* The server receives the SYN request and sends acknowledgement for syn, called as SYN-ACK.
* The user recieves the SYN-ACK and sends the total acknowledgement, called ACK, to the server to complete the handshake

2. **_UDP_** : It is a single-way handshake. Only works on DNS.

**WORKING**
* Consider a google website wants to fullfill user's request and want to acess to the server.
* The google website sends request to the DNS server
* Then that server assigns ip address and send it to the server, completing the handshake.

# WORKING OF DHCP VIA CISCO PACKET TRACER
The role of DHCP is to assign ip addresses to the connected systems. To have a brief idea on how DHCP works, follow the following commands;
* Install cisco packet tracer and open it.
* After logging in to your account, the white interface will be appeared. Go to end devices on bottom left.
* Select the no of devices you need to connect.
* Add a server on the other end of devices.
* Server only works on one port, so we need to use switches. Add aa switch in between them.
* Select server--->Go to desktop---> select ip configuration.
* Assign any ipv4 address of your choice.
* Go to services---> Select DHCP---> Turn on the services.
* Now add connection via wire option, having connections from the devices to switch and then switch to server.
* Select each device---> Choose desktop---> Select ip configuration---> Select DHCP (Instead of static).
* Now, if you observe the devices carefully, the ip addresses are automatically assigned.
<img width="772" height="562" alt="Screenshot 2026-06-27 084739" src="https://github.com/user-attachments/assets/9175e338-64fb-412c-95e9-4a11da8a2aee" />

# WORKING OF DNS VIA CISCO PACKET TRACER
The role of DNS is that, it converts any domain address into machine readable ip addresses. Follow the following commands to check DNS working;
* For exact setup like DHCP, take 2 servers, one for DNS and another for web server.
* For web server, assign ipv4 address of your choice.
* For DNS server, assign ipv4 address---> Go to services.
* Select DNS on left table---> On the name tab, give any name for your domain.
* On the address tab, give the ipv4 address of that server you have aassigned and then select 'add' button.
* Setup connections from devices to switch, then switch to DNS server and then switch to web server.
* Now on pc devices, assign ipv4 address of your choice and under the ipv4 address section there is a DNS address section. Assign ipv4 address of the DNS server to the DNS address.
* Select any pc on the architecture, go to desktop---> web browser.
* Now search for the domain name you have assigned at the DNS server. The pc will be able to read the domain name asigned on DNS server.
<img width="1171" height="613" alt="Screenshot 2026-06-27 093517" src="https://github.com/user-attachments/assets/30067b4b-4287-4f83-9168-113cb3f2eaea" />
