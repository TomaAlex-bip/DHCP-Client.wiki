## **Opțiuni**

Opțiunile sunt transmise ca șir de octeți de lungime variabilă.

Primul octet reprezintă codul opțiunii, al doilea oferă numărul de octeți care urmează a fi transmiși, iar restul țin de mesajul ce este transmis.


## **Mesaje**

**Tipuri de mesaje:**

1. DHCPDISCOVER - Un client transmite acest mesaj pentru a localiza serverul, atunci când clientul se conectează la rețea pentru prima dată.
	
2. DHCPOFFER - Serverul trimite acest mesaj ca răspuns la mesajul de DISCOVER al clientului. Acest mesaj conține și informatii de configurare.
	
3. DHCPREQUEST - Acest mesaj este transmis de client in urmatoarele cazuri:

3.1. după ce clientul pornește, trimite acest mesaj ca răspuns la mesajul de OFFER

3.2. după ce clientul se resetează, se trimite acest mesaj pentru a confirma configurația, incluzând și adresa IP alocată

3.3. după ce clientul iși obține adresa IP, acest mesaj se transmite pentru a reînnoi împrumutul adresei IP.

	
4	DHCPDECLINE

5	DHCPACK	
  
6	DHCPNAK	

7	DHCPRELEASE

8	DHCPINFORM

9	DHCPFORCERENEW	

10	DHCPLEASEQUERY
	
11	DHCPLEASEUNASSIGNED

12	DHCPLEASEUNKNOWN

13	DHCPLEASEACTIVE

14	DHCPBULKLEASEQUERY

15	DHCPLEASEQUERYDONE 

16	DHCPACTIVELEASEQUERY

17	DHCPLEASEQUERYSTATUS

18	DHCPTLS



