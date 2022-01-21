## **Mesaje**

Tipurile de mesaje sunt implementate conform formatului BOOTP + magic cookie.

![](https://github.com/TomaAlex-bip/DHCP-Client/blob/main/discover.JPG)

**op** = tipul de mesaj. Poate fi 1 = BOOTREQUEST, 2 = BOOTREPLY;

**htype** = Hardware address type; 1 pentru Ethernet;

**hlen**  = Hardware address length;

**hops**        
  
**xid** = Id-ul tranzactiei; Un numar random folosit pentru a identifica schimbul de mesaje dintre client si server;

**secs** = Secundele de cand clientul a inceput procesul de obtinere a adresei/ reinnoire;
          
**flags** = Bitul din stânga este definit ca flag BROADCAST (B). Dacă acest flag este setat pe 0, serverul DHCP a trimis un răspuns înapoi prin unicast; dacă este setat pe 1, serverul DHCP a trimis un răspuns înapoi prin difuzie. Biții rămași din câmpul flags sunt rezervați pentru utilizare ulterioară;
       
**ciaddr** = Client IP address; 

**yiaddr** ='your' (client) IP address;

**siaddr** = Adresa serverului de la care clientul a obtinut configuratia; 
                
**giaddr** = Adresa de gateway;

**chaddr** = Client hardware address;

**sname**  = server host name; Optional;

**magic_cookie** = Indica faptul ca e un mesaj DHCP si nu BOOTP;

**file** = Boot file name; Un client DHCP poate selecta, manipula și suprascrie parametrii furnizați de un server DHCP. În sistemele de tip Unix, această manipulare la nivel de client are loc de obicei conform valorilor din fișierul de configurare /etc/dhclient.conf;

**options** = Optional parameters field; variabil;

**message_option** = Precizeaza tipul de mesaj; [53, 1, 1] -> DISCOVER; [53, 1, 3] -> REQUEST; [53, 1, 4] -> DECLINE; [53, 1, 7]  -> RELEASE; [53, 1, 8] -> INFORM;

**client_identifier_option** = De obicei adresa MAC; Optiune folosita pentru ca serverul sa identifice clientul fara sa supraincarce ciaddr;

**server_identifier_option** = Indica ce server a fost selectat; Trebuie obligatoriu inclus in DHCPREQUEST;

**request_option** = Optiunea care precizeaza ce optiuni se cer de la server(addr IP, Gateway, Mask, DNS, lease time, etc...);



Pachetul este creat prin intermediul functiei pack() din modulul struct. Despachetarea pachetelor primite se face cu ajutorul functiei unpack().

