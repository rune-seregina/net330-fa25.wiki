**Table of contents**
* Technical Content
  * [Lab 14-1 HAProxy Load Balancer](#lab-14-1-haproxy-load-balancer)
    * [2 Web Server Setup](#2-web-server-setup)
    * [HAProxy Setup](#haproxy-setup)
    * [Configuring Load Balancing in HAProxy](#configuring-load-balancing-in-haproxy)
    * [Enable HAProxy Logging](#enable-haproxy-logging)
      * [D. Submit screenshot of haproxy log showing roundrobin connection attempts](#d-submit-screenshot-of-haproxy-log-showing-roundrobin-connection-attempts)
    * [Configure Health Checks](#configure-health-checks)
      * [D. Submit screenshots of the haproxy.log showing server 2 going down and up again](#d-submit-screenshots-of-the-haproxylog-showing-server-2-going-down-and-up-again)
    * [Many backend servers do not use standard ports so change the web server Apache listening ports on server1 and server2 from 80 to 8008](#many-backend-servers-do-not-use-standard-ports-so-change-the-web-server-apache-listening-ports-on-server1-and-server2-from-80-to-8008)
      * [Submit: Screenshots of:](#submit-screenshots-of)
    * [Update the HTTP Checks to look for specific URL](#update-the-http-checks-to-look-for-specific-url)
      * [Submit: Screenshot of logfile showing Layer 7 Down/Up messages](#submit-screenshot-of-logfile-showing-layer-7-downup-messages)
***
#### Lab 14-1 HAProxy Load Balancer
#### 2 Web Server Setup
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
#### HAProxy Setup
* Run dhclient to get an IP
* Verify that you can ping the 2 web servers from the HAProxy server before proceeding
  * <img width="512" height="260" alt="image" src="https://github.com/user-attachments/assets/f04cc025-84db-4751-8286-221d29c94e9b" />
#### Configuring Load Balancing in HAProxy
* A. Define the "Frontend"
  * edit /etc/haproxy/haproxy.cfg
  * Under "#define frontend" we will need to enter the following:
    * frontend web-srv-pool-1  (this creates a VIP for a server pool call web-srv-pool-1
    * bind *:80   (this says that the pool will use the HAProxy server's IP address and port 80)
    * default_backend web_servers  (the backend servers group is called "web_servers")
* B. Define the Backend
  * Under the "# define backend" section in haproxy.cfg, enter the following
    * backend web_servers (creates a backend group called "web_servers")
    * balance roundrobin  (use the roundrobin method for load balancing)
    * server server1 ip_of_server1:80
    * server server2 ip_of_server2:80
* Save your haproxy.cfg file
* restart haproxy service
* Use systemctl status haproxy to make sure haproxy is "active"
* C. Testing HAProxy
  * From your workstation - browse to the HAProxy IP address
  * You should see either the Server1 or Server2 web page
  * Refresh - use different browsers etc. and you should see it switch between Server1 and Server2!
    * <img width="733" height="141" alt="image" src="https://github.com/user-attachments/assets/30323870-3d6b-4715-8f4c-da5a9b1cec7a" />
    * <img width="741" height="133" alt="image" src="https://github.com/user-attachments/assets/a187767e-cf21-402c-bc5a-4f7efbe39998" />
#### Enable HAProxy Logging
* A. Configure rsyslog config file /etc/rsyslog.conf  
  * <img width="1133" height="375" alt="image" src="https://github.com/user-attachments/assets/7a4d9fdd-0819-403e-8755-c7d256437fb7" />
* B. Restart HAproxy
* C. do a "tail -f /var/log/haproxy.log" and make connections from your workstation browser to your "frontend".  The connections should be logged
* #### D. Submit screenshot of haproxy log showing roundrobin connection attempts
  * <img width="1283" height="253" alt="image" src="https://github.com/user-attachments/assets/3efe2fa3-f924-4d08-96ad-f636dd29ef51" />
#### Configure Health Checks
* A. Enable Health Checks for the Backend Servers
  * Edit the haproxy.cfg file
  * In the "backend" section add "check" after the server definitions 
    * `server             www01 10.0.0.31:80 check`
  * Save the file and restart haproxy
* B. Test Health Check for Down Servers
  * Run a tail -f /var/log/haproxy.log
  * shutdown Server2
  * Wait for a bit and monitor the log
  * #### D. Submit screenshots of the haproxy.log showing server 2 going down and up again
  * You should see a "server2 is Down" message
    * <img width="1281" height="36" alt="image" src="https://github.com/user-attachments/assets/ab775ac7-5928-41dd-a1d4-1134732bb0b8" />
  * Try and connect to the Frontend IP - you should only get Server1 responses
  * Restart Server2 (don't forget dhclient and to restart httpd)
  * You should see "server 2 is Up" message
    * <img width="1285" height="37" alt="image" src="https://github.com/user-attachments/assets/19dc63d7-3867-4529-9e61-dc2cc8b09d7a" />
* C. Test Health Check for Down Services
  * Repeat the steps above (B.) but instead of shutting down Server 2 - just stop httpd
    * <img width="1282" height="39" alt="image" src="https://github.com/user-attachments/assets/037304f7-f479-4110-b66c-8bc604eaaf33" />
    * <img width="1287" height="34" alt="image" src="https://github.com/user-attachments/assets/6ca72559-c20d-40c1-99d2-fdb8720e34a3" />
#### Many backend servers do not use standard ports so change the web server Apache listening ports on server1 and server2 from 80 to 8008
* On server 1 and server 2
  * edit /etc/httpd/conf/httpd.conf 
  * change "Listen" port to 8008 instead of 80
  * `systemctl restart httpd`
  * run `firewall-cmd --add-port 8008/tcp --permanent`
  * `firewall-cmd --reload`
* On HAPROXY
  * change backend server ports to 8008
  * `systemctl restart haproxy`
* #### Submit: screenshots of:
  * server listening on port 8008
    * <img width="368" height="98" alt="image" src="https://github.com/user-attachments/assets/fa8b5256-f871-4033-8cf2-290ec6b85460" />
    * <img width="402" height="89" alt="image" src="https://github.com/user-attachments/assets/55fcc04d-a258-4a9b-91cc-a34ae0bf4a08" />
  * HAProxy balancing correctly (browsed to Frontend IP)
    * <img width="384" height="99" alt="image" src="https://github.com/user-attachments/assets/815a68cb-c6f3-4c18-82d1-de9519129cdb" />
    * <img width="640" height="137" alt="image" src="https://github.com/user-attachments/assets/e6408dc8-79f8-47c6-9351-a412013a6fd9" />
#### Update the HTTP Checks to look for specific URL
* Edit haproxy.cfg
  * Under the "backend web_servers" configuration - add a httpchk option to perform a HEAD request for /index.html
    * HEAD requests will pull down the headers for that URL (not the whole file) so if index.html is not there, it will fail
    * Apache supports Virtual Hosts, so you will also need the "Host:" header
    * Syntax of option httpcheck
      * option httpchk METHOD URL Protocol\r\nHost:any_domain_name
      * METHOD is HTTP Method (HEAD,GET,PUT...)
      * \r\n is for a new line
        * example: option httpchk HEAD /status/check.html HTTP/1.1\r\nHost:slb-lab.com
      * you only need to add this line once.  It defines an option for any server that is being "check"-ed
      * `option httpchk HEAD /index.html HTTP/1.1\r\nHost:slb-lab.com`
  * Remember - the url has to be a page that exists on your server (/index.html in this lab)
  * When you have the correct line, Restart HAProxy
  * tail -f /var/log/haproxy.log
  * rename /var/www/html/index.html on server 1 or server 2
    * `mv /var/www/html/index.html /var/www/html/index2.html` on server 1
  * You should see a Layer 7 Down message in HAProxy
  * change back to index.html and HAProxy should mark server as UP
* #### Submit: Screenshot of logfile showing Layer 7 Down/Up messages
* <img width="1283" height="38" alt="image" src="https://github.com/user-attachments/assets/79dbb488-2709-41c8-aa53-03044b86d667" />