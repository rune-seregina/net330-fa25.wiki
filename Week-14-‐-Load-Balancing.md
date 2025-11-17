**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)

* Technical Content
  * [Lab 14-1 HAProxy Load Balancer](#lab-12-1-ipv6-pt-lab)
***
#### Resources & Guides
* x
***
#### Lab 13-1 IPSec PT 1
* Run dhclient to get an IP address on each
  * Server 1: 192.168.1.33
  * Server 2: 192.168.1.32
* Make sure that the 2 servers can ping each other before proceeding
  * <img width="488" height="54" alt="image" src="https://github.com/user-attachments/assets/0d01cc72-94a3-4d7c-9b32-fb43b80f0d8e" />
* On each server, create a simple text file  /var/www/html/index.html with content that indicates the server-name/number
* Start httpd (systemctl start httpd) on both servers
* From your workstation browser, verify that you can reach the website on both server IP addresses before proceeding
  * <img width="436" height="175" alt="image" src="https://github.com/user-attachments/assets/6bdd366d-afb0-4976-ad92-325006a4cc82" />
  * <img width="485" height="180" alt="image" src="https://github.com/user-attachments/assets/4291ef28-6b2f-44a0-a372-aee16197185a" />
