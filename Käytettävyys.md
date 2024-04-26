# Verkkoyhteyksien testaaminen

Verkkoyhteyksien toimivuutta voidaan testa käyttöjärjestelmän peruskomentojen avulla. Suurin osa toiminnoista pittää suorittaa järjestelmänvalvojan oikeuksin.

## Verkkoasetukset
* Käytössä olevat verkkoasetukset saadaan komennolla `ipconfig /all`.
* DHCP-palvelimelta saadut verkkoasetukset nollataan komennolla `ipconfig /release`.
* Uudet asetukset pyydetään komennolla `ipconfig /renew`

> :bulb: Parametri, jonka eteen tulee kauttaviiva (`/`) on nimeltään valitsin (switch). Windows- ja DOS-komennot käyttävät valitsimia. Osa verkkokomennoista periytyy UNIX-käyttöjärjestelmästä ja siksi osassa komentoja käytetään tavuviivaa parametrien edessä. Esim. `arp -a`. Komennot voivat myös olla useammasta osasta koostuvia, esim. `route print`.