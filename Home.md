# VMWare-verkko (NAT Network)

VMWaren NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:
VMWares NAT network contains TCP/IP core services. Classroom computers has a following structure:

![Cybersecurity-verkko drawio3](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva/assets/24242044/9cd5d8f5-fa41-4656-9e71-0eb083ed3f40)

## DNS-palvelimet
DNS-palvelimen (Domain Name Services) tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.

## DNS Servers
The main purpose of the DNS Server is to tell what's computers IP-address when an user knows its name. Eg if user enters **www.raseko.fi** to his browsers address bar, his computer contacts a DNS Server. The address of DNS Server be found in computers network settings. If users own organizational DNS Server can't give the answer, the question will be forwarded to a next level DNS Server. In our case the first DNS will be VMWares internal DNS Server. If it can't resolve the IP, it will forward question to class rooms DNS servers. If those servers can't find address it will be forwarded to Raseko's Internet Providers DNS Servers.

Kun rakennetaan Windows-toimialue (domain), ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueeseen liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkin tapauksessa `192.168.196.10`. Jotta AD:n DNS-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forwarder**-palvelimiksi luokan DNS-palvelimet `10.66.0.2` ja `10.66.0.3`. Forwarder-palvelimeksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen `192.168.196.2`, koska siitä on forward-määritys luokan palvelimiin.

When you create a Windows Domain, you'll install Directory servers first. Installation consist a Domain Controller and a Domain Name Server where Domain information like computer and user accounts can be found. After installation you must add class rooms DNS Servers `10.66.0.2` ja `10.66.0.3` as forwarders  to the configuration of AD integrated DNS Servers. You can also use VMWare DNS Server as a forwarder if you don't know real forwarder addresses.

## DHCP-palvelin
VMWaren NAT-verkossa on DHCP-palvelin (Dynamic Host Configuration Protocol). Sen tehtävänä on antaa koneille niiden tarvitsemat IP-astukset:

The Purpose of DHCP Server is to provide IP settings to computers in the local area network (LAN)

* IP-osoite (IP Address)
* verkkopeite (Net mask)
* reitittimen (default gateway) IP-osoite (Next hop routers IP address)
* DNS-palvelimen IP-osoite (IP address of organisation's DNS Servers)

Valitettavasti VMWaren DHCP ei osaa antaa AD-palvelimeen integroidun DNS-palvelimen IP-osoitetta. Siksi toimialueeseen liitettävien tietokoneiden on käytettävä kiinteitä IP-asetuksia. Esimerkin **CyberWS1**-koneen asetuksiksi määritellään:

:warning: VMWare doesn't give AD intgrated DNS address, but its own DNS address. When using VMWare disable VMWare's DHCP and buil your own DHCP. In our case we will install it to 2nd AD computer. In testing environments you can use manual IP settings in all computers as follows

* IP-osoite: `192.168.196.30` (Jokin käyttämätön osoite jonka viimeinen numero on alle 128) 
* Verkkobittien määrä: 24 (number of network bits)
* Reitittimen osoite: `192.168.196.2` (VMWare Gateway)
* Ensisijainen DNS-palvelin (Preferred DNS): `192.168.196.10` (AD1) 

## Reititin
Reitittimen tehtävä on mahdollistaa verkkojen välinen tietoliikenne. VMWare Gateway `192.168.196.2` yhdistää virtuaalien verkon `192.168.196.0/24` luokan verkkoon. Luokan verkossa oleva reititin taas muodostaa yhteyden Internet-operaattorin verkkoon ja operaattorin muut reitittimet lopulta internettiin. 

Router operates between networks. VMWare Gateway `192.168.196.2` connects the virtual network to class rooms physical network. Router in class rooms network connects to operator network and other routers ultimately to the internet.

## NAT-prosessi
Reitittimeen on integroitu NAT-palvelu (Network Address Translation), joka muuttaa VMWare-verkon käyttämät IP-osoitteet oikean koneen käyttämäksi IP-osoitteeksi. 

NAT (Network Address Translation) process converts private IP addresses used in VMWares internal network to addresses used in the physical network. To be precise the NAT in VMWare is NAPT process (Network Address and Port Translation) or some times called simply PAT (Port Address Translation) which translates virtual machines IP addresses to real computer (ie. VMWare Host) IP address and varying the port number so that many VMWare quests can use the same IP when connecting to the internet.