# VMWare-verkko

VMWaren NAT-verkossa on valmiina TCP/IP-verkon ydinpalvelut. Koulun koneissa verkko on seuraavanlainen:



![Cybersecurity-verkko drawio](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva/assets/24242044/9f1767ac-d7cd-4208-9657-d89dc202c5fa)


## DNS-palvelimet
DNS-palvelimen (Domain Name Services) tehtävänä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMWaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata, kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.

Kun rakennetaan Windows-toimialue (domain), ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueeseen liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkin tapauksessa `192.168.196.10`. Jotta AD:n DNS-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forwarder**-palvelimiksi luokan DNS-palvelimet `10.66.0.2` ja `10.66.0.3`. Forwarder-palvelimeksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen `192.168.196.2`, koska siitä on forward-määritys luokan palvelimiin.

## DHCP-palvelin
VMWaren NAT-verkossa on DHCP-palvelin (Dynamic Host Configuration Protocol). Sen tehtävänä on antaa koneille niiden tarvitsemat IP-astukset:

* IP-osoite
* verkkopeite
* reitittimen (default gateway) IP-osoite
* DNS-palvelimen IP-osoite

Valitettavasti VMWaren DHCP ei osaa antaa AD-palvelimeen integroidun DNS-palvelimen IP-osoitetta. Siksi toimialueeseen liitettävien tietokoneiden on käytettävä kiinteitä IP-asetuksia. Esimerkin **CyberWS1**-koneen asetuksiksi määritellään:

* IP-osoite: `192.168.196.30` (Jokin käyttämätön osoite jonka viimeinen numero on alle 128)
* Verkkobittien määrä: 24
* Reitittimen osoite: `192.168.196.2` (VMWare Gateway)
* Ensisijainen DNS-palvelin: `192.168.196.10` (AD-koneen IP-osoite)

## Reititin
Reitittimen tehtävä on mahdollistaa verkkojen välinen tietoliikenne. VMWare Gateway `192.168.196.2` yhdistää virtuaalien verkon `192.168.196.0/24` luokan verkkoon. Luokan verkossa oleva reititin taas muodostaa yhteyden Internet-operaattorin verkkoon ja operaattorin muut reitittimet lopulta internettiin. 

## NAT-prosessi
Reitittimeen on integroitu NAT-palvelu (Network Address Translation), joka muuttaa VMWare-verkon käyttämät IP-osoitteet oikean koneen käyttämäksi IP-osoitteeksi. 