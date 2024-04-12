# Windows-järjestelmän luottamuksellisuus

Suuremmissa yritysjärjestelmissä luottamuksellisuutta ylläpidetään määrittelemällä resursseihin käyttöoikeuksia. Käyttöoikeudet annetaan käyttäjätunnuksille, joita ylläpidetään hakemistopalvelimien (directory server) avulla. Tiedostoille ja hakemistoille määritellään käyttöikeus, joka mahdollistaa tietojen lukemisen, muokkaamisen tai poistamisen. Windows-pohjaisissa laitteissa käyttöoikeuksia määritellään kahdella eri tasolla:

1. Jakotason oikeudet (share level security) mahdollistavat tiedon (kansion) jakamisen verkon käyttäjille. Oikeus tasot ovat suurpiirteisiä: lukuoikeudet tai kaikki oikeudet. Annetaan yleensä kaikille käyttäjille (every one) tai kirjautuneille käyttäjille (authenticated users). 
2. Tiedosto-oikeudet (file level security) ovat käytettävissä NTFS-alustetuilla levyillä. Niiden avulla laajat jakotason oikeudet kavennetaan tarkoituksen mukaisiksi. 

Suurissa organisaatioissa ei ole tarkoituksen mukaista määritellä käyttöoikeuksia yksittäisille käyttäjille. Käyttöoikeudet määritellään saman tapaisista käyttäjistä koostuville ryhmille **AGLP**-mallin (Accounts to Global groups to Local groups then Permissions) mukaisesti. Kun hakemistopalveluun luodaan uusi käyttäjä, hänet liitetään jäseneksi AD-palvelimessa määriteltyihin valmiisiin käyttäjäryhmiin työtehtävien perusteella. AD:n ryhmät lisätään konekohtaisiin paikallisiin ryhmiin, joille annetaan sitten tarvittavat käyttöaikeudet, kuten:

* execute (X) ohjelman suoritusoikeus
* read (R) tiedoston lukuoikeus
* write (W) tallennusoikeus
* modify (M) muokkausoikeus
* delete (D) tiedoston poisto-oikeus

Lisäksi voidaan määritellä vielä tarkempia oikeuksia, kuten tiedostolistaus-oikeus, attribuuttien ja laajennettujen attribuuttien katseluoikeus.

Oikeus voidaan myöntää tai kieltää. Oikeuksien kieltäminen menee aina myöntämisen edelle. Esim. jos Domain Admins -ryhmällä on kaikki oikeudet johonkin kansioon ja samalla Domain Users -ryhmältä on kielletty lukuoikeus, se poistuu myös Domain Admins -ryhmän jäseniltä, koska he kuuluvat aina myös Domain Users -ryhmään. Kieltämisen sijaan ei anneta Domain Users -ryhmälle mitään oikeuksia suojattavaan kansioon. Silloin tavalliset käyttäjät eivät pääse kansioon, mutta pääkäyttäjät pääsevät.