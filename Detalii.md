
## **Opțiuni**

Opțiunile sunt elemente de date etichetate care oferă informații de control si parametri către un client DHCP.

Acestea sunt transmise ca șir de octeți de lungime variabilă.

Primul octet reprezintă codul opțiunii, al doilea oferă numărul de octeți care urmează a fi transmiși, iar restul țin de mesajul ce este transmis.

Valoarea codului opțiunii variază de la 0 la 255. O parte din opțiuni sunt predefinite, iar altele pot fi definite de utilizator.
Printre cele mai comune se enumeră:
- 1 - specifică masca subrețelei
- 3 - specifică adresa gateway
- 4 - specifică timpul serverului
- 6 - specifică adresa IP a serverului DNS
- 12 - specifică numele dispozitivului a unui client DHCP
- 15 - specifică numele domeniului
- 28 - specifică o adresă de difuzie
- 50 - specifică adresa IP cerută
- 51 - specifică timpul de împrumut a unei adrese
- 53 - specifică un tip de mesaj DHCP
- 58 - specifică timpul de reînnoire (T1)
- 59 - specifică timpul de reînnoire (T2)
- 184 - opțiune rezervată, se poate configura informația care să fie transmisă în această opțiune



## **Mesaje**

Un server DHCP si un client DHCP comunica prin mesaje DHCP. Aceste mesaje sunt transmise prin UDP ( User datagram protocol). De ce UDP si nu TCP ?  Pentru ca nu exista o conexiune stabilita inca, iar UDP functioneaza fara conexiune.
Clientul DHCP foloseste portul 68 , iar serverul portul 67.

Formatul mesajelor DHCP

![](https://download-hk.huawei.com/mdl/image/download?uuid=0478ce68b80c4787a4cb44486abcf15d)

236 bytes din care 128 file; 14 campuri + options


**Tipuri de mesaje:**

1. DHCPDISCOVER - Un client transmite acest mesaj pentru a localiza serverul, atunci când clientul se conectează la rețea pentru prima dată.
	
2. DHCPOFFER - Serverul trimite acest mesaj ca răspuns la mesajul de DISCOVER al clientului. Acest mesaj conține și informatii de configurare.
	
3. DHCPREQUEST - Acest mesaj este transmis de client in urmatoarele cazuri: - după ce clientul pornește, trimite acest mesaj ca răspuns la mesajul de OFFER  /  după ce clientul se resetează, se trimite acest mesaj pentru a confirma configurația, incluzând și adresa IP alocată  /  după ce clientul iși obține adresa IP, acest mesaj se transmite pentru a reînnoi împrumutul adresei IP.

4. DHCPDECLINE - Acest mesaj este transmis de server, pentru a notifica clientul că adresa IP alocată intră in conflict cu altă adresă IP. După acest mesaj, clientul face o cerere pentru o nouă adresă IP.

5. DHCPACK - Serverul trimite acest mesaj pentru a confirma mesajul de REQUEST al clientului. După ce clientul primește acest mesaj, obține si parametri de configurare, incluzând adresa IP.
  
6. DHCPNAK - Serverul trimte acest mesaj pentru a respinge mesajul de REQUEST al clientului. Acest lucru se întâmplă atunci când nu mai sunt adrese IP disponibile. 

7. DHCPRELEASE - Clientul trimite acest mesaj către server pentru a-i dealoca adresa IP. Serverul apoi poate aloca adresa către alt client.

8. DHCPINFORM - Clentul poate trimite acest mesaj, dupa ce iși obține propria adresa IP, pentru a obtine parametri de configurare a rețelei, precum adresa gateway si adresa serverului DNS.

9. DHCPFORCERENEW	

10. DHCPLEASEQUERY
	
11. DHCPLEASEUNASSIGNED

12. DHCPLEASEUNKNOWN

13. DHCPLEASEACTIVE

14. DHCPBULKLEASEQUERY

15. DHCPLEASEQUERYDONE 

16. DHCPACTIVELEASEQUERY

17. DHCPLEASEQUERYSTATUS

18. DHCPTLS


## **Reutilizarea adreselor IP**

Atunci când un client DHCP se reconectează la o rețea, este posibil să își reutilizeze adresa IP alocată anterior.

Acest procedeu constă in doi pași:

1. clientul transmite un mesaj de REQUEST care conține si adresa lui precedentă. Această adresa este adaugată la opțiunea 50.

2. după ce serverul primește mesajul de REQUEST de la client, acesta caută în istoricul bazat pe adrese MAC. Dacă gasește o înregistrare cu adresa MAC, serverul răspunde clientului cu un mesaj de ACK pentru a-l notifica de posibilitatea reutilizării adresei anterioare. Altfel, serverul ignoră mesajul de REQUEST și așteaptă un nou mesaj de DISCOVER.



## **Reînnoirea adreselor IP**

Adresele IP ale clienților DHCP au un timp de împrumut. Atunci când acest timp expiră adresa IP este dealocată pe server și poate fi folosită de alți clienți. Pentru a nu pierde adresa IP, clientul trebuie sa iși reînnoiască adresa.

Acest procedeu consta in trei pași:

1. când timpul de împrumut ajunge la 50% (T1) din valabilitatea lui, clientul trimite un REQUEST la server pentru o reînnoire. Dacă serverul reînnoiește timpul, acesta trimite un mesaj ACK către client. Dacă serverul respinge rînnoirea timpului, acesta trimite un mesaj NAK către client, iar apoi clientul trebuie să trimită un mesaj DISCOVER pentru a încerca să primească o adresa nouă.

2. dacă clientul nu primește niciun mesaj de la server cănd se ajunge la 87.5% (T2) din timpul de împrumut, se repetă procedeul de mai sus.

3. dacă clientul nu primește un mesaj până la expirarea timpului de împrumut, acesta se oprește din a folosi adresa IP respectivă și trimite un mesaj DISCOVER pentru a încerca să obțină o altă adresă IP.



## **Multiple servere DHCP in rețea**

Clientul nu știe câte servere exsită în rețea și nu poate afla acest lucru decât după ce transmite un mesaj de tip DISCOVER, și primește răspuns de la mai multe servere. În acea situație clientul alege unul dintre acele servere. Alegerea este in functie de timpul de raspuns al serverului. Implementarea a fost realizata in umatoarea maniera: clientul trimite un mesaj de DISCOVER, la care unul sau mai multe servere raspund, clientul asteapta un anumit timp, dupa care incepe sa trimita mesaje de REQUEST in ordinea in care a primit OFFER de la servere, daca un server nu raspunde in intervalul stabilit de client, se trece la urmatourul mesaj de OFFER de la un alt server, si asa mai departe.

De ce am avea mai mult de un server DHCP in retea?
Pentru a nu avea un singur punct de esec ( daca un server pica, celelalte vor continua sa aloce adrese)
Serverele trebuie sa imparta plaja de adrese a subretelei pentru a nu exista suprapuneri ( fiecare server are o gama de adrese din plaja totala ).


## **Alocarea adreselor IP**

DHCP ofera 3 mecanisme pentru alocarea adreselor IP:

Alocare automata -> este asignata o adresa permanenta gazdei ( cunoscut si ca DHCP Reservation).

Alocare dinamica-> este asignata o adresa temporara care este innoita fie la cerere fie cand expira lease time-ul. 

Alocare manuala -> adresa este aleasa de gazda ( adica admin/ utilizator ) si mesajele DHCP sunt folosite pentru a anunta serverul ca adresa a fost alocata.

