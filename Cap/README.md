# Hack The Box: Cap Writeup

## About the Machine

<img src="./media/image1.png" style="width:6.3in;height:1.33125in" />

Note: Machine is retired!

Target IP: 10.129.210.237

I connected the vpn to connect to target machine (You can download vpn configuration file in HackTheBox)

<img src="./media/image2.png" style="width:3.80866in;height:0.53338in" />

I sent ICMP packet to check the connection to target machine. I verified the connection.

<img src="./media/image3.png" style="width:6.3in;height:1.87569in" />

## Task 1

<img src="./media/image4.png" style="width:5.3338in;height:1.96684in" />

3 ports. To answer this question, I used nmap for scanning ports
```bash
nmap -sV 10.129.210.237
```
<img src="./media/image5.png" style="width:6.3in;height:1.82917in" />

I saw HTTP port(80) is open. It means web application. I opened it in web browser.

## Task 2

<img src="./media/image6.png" style="width:6.3in;height:1.12361in" />

<img src="./media/image7.png" style="width:6.3in;height:2.75in" />

Redirected path is "data" .

## Task 3

<img src="./media/image8.png" style="width:6.3in;height:1.01042in" />

Yes. I try to change **id** for changing the user statistics firstly I tried **http://10.129.210.237/data/0**

<img src="./media/image9.png" style="width:6.3in;height:2.99167in" />

And I tried **http://10.129.210.237/data/1**

<img src="./media/image10.png" style="width:6.3in;height:2.82917in" />

This is an IDOR vulnerability: the server did not check if the scan belonged to me, so I could see another user's data by changing the ID in the URL.

## Task 4

<img src="./media/image11.png" style="width:6.3in;height:0.98542in" />

I found in Task \#3. Id is 0

## Task 5

<img src="./media/image12.png" style="width:6.3in;height:0.92361in" />

In reconnaissance step I found open ports: FTP, SSH and HTTP. I examined pcap file that I downloaded from website.

<img src="./media/image13.png" style="width:6.3in;height:1.08333in" />

I saw the FTP traffic on pcap file. FTP does not encrypt the data so I can see the traffic in FTP. The username and password are sensitive data .

## Task 6

<img src="./media/image14.png" style="width:6.3in;height:1.00417in" />

I found SSH, FTP, and HTTP in reconnaissance step. I tried same credentials on SSH.

<img src="./media/image15.png" style="width:3.35862in;height:0.43337in" />

<img src="./media/image16.png" style="width:6.3in;height:4.95139in" />

Connection is successful.

## User Flag

<img src="./media/image17.png" style="width:6.3in;height:0.93264in" />

<img src="./media/image18.png" style="width:6.3in;height:2.83264in" />

## Task 8

<img src="./media/image19.png" style="width:6.3in;height:1.02361in" />

To escalate to root user, I used capabilities.

```bash
getcap -r / 2>/dev/null
```

<img src="./media/image20.png" style="width:6.3in;height:0.77708in" />

I found /usr/bin/python3.8. I choose that because it has the cap_setuid capability, which lets a process change its user ID. In <https://gtfobins.org/gtfobins/python/> you can find the privilege escalation code for this scenario.

```bash
python3 -c 'import os; os.setuid(0); os.execl("/bin/sh", "sh")'
```
<u>os.setuid(0): sets the user id to 0 (root).</u>

<u>os.execl("/bin/sh", "sh"): opens a shell with root privileges.</u>

<img src="./media/image21.png" style="width:6.3in;height:1.44722in" />

## Root Flag

<img src="./media/image22.png" style="width:6.3in;height:0.94514in" />

<img src="./media/image23.png" style="width:2.91692in;height:1.81682in" />

## Remediation ##

**1.IDOR:** The server should check that the scan belongs to the logged-in user before showing it.

**2.FTP:** FTP sends data in plain text. Use SFTP or FTPS instead.

**3.Password reuse:** Do not use the same password for FTP and SSH. SSH keys are a safer option.

**4.Python capability:** Remove the cap_setuid capability from Python, because any user can use it to become root.

## Conclusion ##

First, I enumerated the services. I looked at the website, changed the ID in the URL from 1 to 0, and examined the pcap file. FTP does not encrypt traffic, so I found the credentials and used them to log in over SSH. There I read the user flag.

After that, I used the Python capability to become root and read the root flag.
