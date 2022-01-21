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



## **Network Interface**

Folosim libraria socket pentru a crea un socket de UDP.

**self.__socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)**


Asociere interfata cu port

**self.__socket.bind((interfaceAddress, clientPort))**


Activare optiune transmitere pachete de difuzie

**self.__socket.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)**


Activare optiune refolosire port (portul 68 este folosit si de clientul DHCP al sistemului de operare)

**self.__socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)**


*Sunt create threaduri separate pentru trimitere, primire de date, reinnoire, update la interfata cu ajutorul constructorului Thread;


*Pentru receptionarea mesajelor apelam la functia sistem IO -select- pentru a verifca daca socket-ul are date in bufferul de receptie si la functia recvfrom din modulul socket

*Pentru trimiterea mesajelor apelam la functia sendto din modulul socket




## **Implementarea mecanismului de renewal**



In momentul in care lease time-ul ajunge la jumatate, se trimite un mesaj de Request; In cazul in care serverul nu raspune, se mai trimite o data cand lease time-ul ajunge la 87.5 %; Daca lease time-ul expira si adresa nu a fost reinnoita, se trimite un mesaj de release si se reincepe procedeul de achizitie a unei adrese IP prin trimitere de mesaj de tip Discover.


## **Interfata**


![](https://github.com/TomaAlex-bip/DHCP-Client/blob/main/interfata.JPG)