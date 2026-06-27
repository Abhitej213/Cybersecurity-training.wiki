# CYBER ATTACKS
Hacker performs many cyber attack for many objective reasons. Here, the common types of attacks includes;
1. **_Reverse shell_** : This attack defines have a reverse connection between an attacker and user. When user installs anonymous application created by the attacker, the attacker injects his public ip address into the aapplications and the connection establishes when user downloads it, forming a connection and having access to the user's system. 
2. **_Blind shell_** : It is completely based on websites. If an attacer wants the access to a targeted websites, instead of adding malicious code, he injects modified png files, like images.

# PERFORMING SOCIAL ENGINEERING USING STORMBREAKER TOOL
1. Open kali linux. Go to the browser and search for storm breaker tool via gitub. It will show following commands for the proper installtion process.
* git clone https://github.com/ultrasecurity/Storm-Breaker.
* cd Storm-Breaker
* sudo bash install.sh
* sudo python3 -m pip install -r requirements.txt
* sudo python3 st.py
2. After exzecutingf the commands, an interface appears with 2 adresses;
* http://localhost:2525 --> This contains private adress.
* ngrok:2525 --> This contains Public address.
3. We know that to establish a reverse connection to the user, we must have public address of our system and then send it to the target. Before opening the ngrok link, you must have install the ngrok command on your kali linux. So create an ngrok account via browser, then it shows 3 steps with commands to install the ngrok with key and credentials.
4. After installing ngrok command, pen the ngrok:2525 link. There it will show a link connection established to a localhost link,like url1-->http://localhost_url2. Copy Url1 link and open it on a browser.
5. There it shows username and password. Just type admin to both username and password.
6. After loggin in as admin, it shows 4-5 links with camera bypass, location bypass, etc. Just copy first link with cameraceess written on it and send it to your targeted user.
7. When the user open the link and give acess to the camera, the front camera images of the user will be sent continuously to the sytem.

# HOW NETWORKING WORKS
* Consider a user wants to acess any website through web browser. Usually inside user system, it has seperate process and flow of going before reaching the web browser server.
* First it sends a request from the users's system to the router
* Then the router send it to the ISP(Internet service provider).
* After, it goes towards the server, which we commonly know as the internet.
* Then it goes towards web browser's server to fulfill user's request.
* Same way it goes back from web browser to user.