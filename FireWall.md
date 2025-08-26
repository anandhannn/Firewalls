So firewall is basically acts as a barrier between your system and the internet. It blocks the malicious and unwanted things in your networks. There are some rules which are predefined inside the firewall, according to that the firewall perform. 


1. What is the need of the firewall?
    So firewall is basically prevent your system from unauthorised access, attacks etc. It acts as a barrier so only legitimate users or identities can access through it.

2. Why there are internal and external firewalls?
   Internal firewall is within your operation system. It protects your system from malicious or unwanted things which are not caughted by the external firewall. External firewalls blocks the certain things from the ISPs and even if someone bypass that, they can't get the access of the system because of the internal firewall.

3. What is Demilitarised area?
   Demilitarised area is between your internal and external firewall. The servers, email servers and other medium security things are placed there. The use of this Demilitarised area is when someone sent a request form the outside server ,it goes to the demilitarised area . If the servers are placed inside the internal firewall , there is a chance of getting the system exploit. Because there are so many requests came to the server, if it directly goes inside the LAN , the chance of getting the system exploit is very high.



   Different types of FireWalls.
 
   1. Packet-filtering firewalls : 

      Packet filtering firewalls are basically inspect the header information of the packets like source ip address, destination ip address ,port number ,protocols(TCP,UDP etc).

      it works at the OSI layer 3 which is network layer.

    The advantage of the packet-filtering firewall is :

        It is simple and fast.
        Low resource usage.
        Easy to setup.
 
    Disadvantages : -

        It doesn't check whether the packet is legitimate or not.
        It doesn't inspect data payloads.
        It can be easily spoofable.

        Use case: Small networks where performance matters more than deep security.



2. Stateful-inspection Firewall :
   
     Stateful-inspection Firewall have more security features than packet-filtering firewall. It doesn't look each packets instead it remembers the whole conversation between the user and the client.


   The advantage of Stateful-inspection Firewall :
       
       It keeps a list of active connections.
       It only allows traffics that is a part of legitimate ongoing connection.
       It stops many spoofing attacks.

    Example:

      You open a website → firewall notes this request.
      When the reply comes back from that website, the firewall sees it’s part of your request → it allows it.

      If some random hacker tries to send data to you (without you requesting it), the firewall blocks it because it’s not part of an existing session.
     

    Disadvantages :- 

    It still not fully inspect the packet.
 


3. Proxy Firewall 

   Proxy Firewall acts as an intermediatry between internal user and the internet.It basically operates in the application layer 7. It intercept the request , check them and forward them in behalf of the client.

 Example:

    A user requests a website.

    Proxy firewall receives the request → scans it → forwards it to the external web server.

    The web server never directly communicates with the internal user.


Advantages : 
  It provides anonimity.
  It can log and monitor users behaviour.
  It had strong security.


Disadvantages :
  It can slow down the performance due to deep inspection.
  Requires configuration for each supported application protocol.



4. Circuit-level Gateways

     Circuit-level Gateways are basically doesn't check the contents in the packets but it but validates whether a TCP/UDP session is legitimate (valid handshakes, proper connection establishment).

     It Operates at the Session Layer (Layer 5).


Advantages:

     Lightweight and faster than application-level proxiest
     Blocks unauthenticated connections.

Disadvantages:

    Cannot detect malicious payloads.
    Provides less granular filtering.


Use case: Corporate firewalls to verify valid session setups before passing traffic.




5. Next-Generation Firewall (NGFW)

    It Combines features of stateful inspection, DPI (Deep Packet Inspection), intrusion prevention, application awareness, and even malware detection.

    It can identify specific applications (Facebook, WhatsApp, Skype) and enforce policies.

    It uses threat intelligence feeds and behavioral analysis.

    It work between Layer 3-7.


Advantages:

    Best protection against modern cyberattacks.

    Can detect and block malware, ransomware, zero-day exploits.

     Application-level awareness. 



Disadvantages:

   Very expensive.

   Resource-heavy (needs powerful hardware).

   Complex configuration.

Use case: Large enterprises, data centers, financial institutions.



6. Cloud Firewall (Firewall-as-a-Service - FWaaS)

      A firewall hosted in the cloud, provided by services like AWS, Azure, or Cloudflare.

     Protects cloud workloads, SaaS applications, and remote employees.

     Can be managed centrally with scalable rules.


Advantages:

    No need for physical hardware.

    Scales easily as the company grows.

    Ideal for remote/hybrid workforces.


Disadvantages:

    Internet dependency (if connection is down, firewall protection may fail).

    Trust is placed in the cloud provider.

Use case: Cloud-based companies, remote workers, multi-location businesses.




7. Host-Based Firewall :

   It installed directly on a device (PC, server, laptop).

   Monitors inbound and outbound traffic for that single host.

   Works alongside network firewalls for layered defense.


Advantages:

     Protects individual devices even outside corporate network.

    Granular control over applications.

    Often built into operating systems (e.g., Windows Firewall).


Disadvantages:

    Hard to manage across hundreds of devices.

    Consumes host resources.


Use case: Personal computers, servers, BYOD (Bring Your Own Device) environments.














    