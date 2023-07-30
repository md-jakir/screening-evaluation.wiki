# Attack Methods:

1. ## Challenge Collapsar (CC):
   Attackers use this technique using HTTP protocol on the application layer. It is mainly a forged HTTP request that the attacker sends a large number of packets to a web server frequently which makes the web server's resources unavailable for legitimate users. This DDoS attack looks like a legitimate request but its packet size and manipulation time are higher when the web server process it got stack to process smoothly. 

   Causes: 
    - If the network firewall doesn't appropriately configure
    - If the application has security holes or buggy application
    - The web server isn't configured with proper security policies like CSP, HSTS, and X-content-type-security-policy
    
   Identify:
    - If the web server response is slow and resource usage goes high
    - Use network packet analyzer tools like tcpdump to investigate the situation
    - Use a monitoring tool to monitor the machine's metrics like CPU, memory, and so on. 
    - Can use ELK stack to filter specific API call requests and analysis it
    - Need to debug more the Apache or Nginx logs whatever the web engine is.
    - Can set up alerting system with Prometheus and Grafana that will generate an alert if exceeded the defined threshold value for CPU or memory usage.
  
   Effects:
    - This attack reduces the server performance
    - it occupies the server's resources
    - As it is a DDoS attack so it could be damaged the server's functionality to get from outside
    - it creates network conization
    - It consumes huge bandwidth 

   Mitigation:
    - To mitigate it can be used WAF 
    - Properly configure the physical firewall like which type of packets should allow in and out.
    - Geo-restriction can mitigate this type of attack.
    - Updating packages in the application server. 

2. ## SYN Flood Attack:
   This one is also known as a DDoS attack sending SYNC packets with incomplete three-way handshake requests. Actually, the legitimate request completes the full three-way handshake method with the server but intruders or attackers send a SYN packet to the server but can't send a response to the server's ACK packet and the server wait for it. 

    Causes: 
     - Incomplete SYN packet connection: This state can be exploited by attackers to create a large number of half-open connections that consume server resources.
     -  Stateful behavior of servers: Mainly servers are stateful in nature because it keeps the state information until complete the session over the three-way handshake. So for larger requests, it should execute larger instructions. 
     - Traffic mechanism using Asymmetric: In a normal way server handles a small number of requests but when the SYN flood attack starts a large number of requests are sent without completing a three-way handshake. 
     - Server resource consumption: As the attacker sends a large volume of SYN packet server allocates resources for these half-open connections but the attacker don't send ACK packet and resources are exhausted. 
     

    Identify: 
      - Using network analyzing tools like Wireshark, tcpdump
      - Noticing the connection request
      - find the per IP's connection number using the Linux CLI command (netstat -tn 2>/dev/null | grep :443 | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -nr | head)
      - It could be found SYN_RECV connections using Linux CLI command (netstat -an | grep SYN_RECV)
  
    Effect:
      - Application will be unavailable
      - Server slow responding
      - Application can be crashed
      - Network congestion
      - Reduce the revenue and productivity

    Mitigation
      - Enabling SYN cookies in the server
      - Configuring rate limiting mechanism
      - Configuring a firewall for SYN requests for suspicious IP
      - Configuring WAF for application protection
      - Regular patching and hardening
      - Network behavior analysis
      
3. **SSL Attack:**
    SSL attack is like exploits the SSL/TLS protection if there is a weakness in the protocol version or cipher algorithm. Some weak ciphers are enabled in the server by default as well as enabled some older TLS versions also. 

    Causes:
      - Don't use trusted CA certificated
      - Use weak algorithm ciphers
      - SSL certificate isn't signed by reliable CA like DigiCert, GeoTrust, Symantec, SagtiGo, and so on.
      - Use Let's Encrypt or self-signed in the production server
      - Enabling older TLS version (SSLv3, TLS1 TLS1.1) and weak ciphers
      - Not enable HSTS policy in the server
     
    Identify: 
      - Checking server's configuration for SSL settings
      - Scanning websites using online tools (https://www.ssllabs.com/ssltest/index.html)
      - Check certificate validation
      - Scan the website using various security tools like Nikto, Burp Suit, Nessus

    Effects:
      - Sensitive data stealing by man-in-the-middle attack
      - As SSL secures and encrypts the data over the internet, if an SSL attack occurs then it could be happen huge financial loss
      - Private data could be exposed
      - It Could be account compromised. 
      - Downtime and service outage. 

    Mitigation:
      - Update server configuration 
      - Disabling older SSL/TLS versions
      - Disabling weak ciphers 
      - Renewed SSL certificate before expired
      - Enabling HSTS policy in the server
      - Make a private key password protected
      - Use strong cipher algorithm SSL certificate. 

     

 



   
