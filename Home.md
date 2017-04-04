# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#julkaisun-suunnitelma)
* [Palvelun/ohjelmiston arkkitehtuuri](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#palvelunohjelmiston-arkkitehtuuri)
* [Testaus ja laadunvarmistus](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#testauksen-vaatimukset-testing-requirements)
* [Lähteet](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki#dokumentit-standardit-ja-l%C3%A4hteet)

## Johdatus



### Palvelukuvaus

Ohjelma mahdollistaa opinäytetyön web-sivun kautta ja se menee arvioijille, he voivat web sivun kautta tehdä ilmoituksen arvioinnin valmistumisesta tai että opintotyössä tarvitaan korjauksia. 

### Vaatimusmäärittelytyön tilaaja

Karo Sahari

### Vaatimusmäärittelyn toimittaja

Lassi Oja

## Asiakastarina

Otto Oppilas on palauttamassa opinäytetyötään ja opinäytetyön palautkseen on kehitetty uusi menetelmä täysin sähköisesti toteuttuna. Otto kirjautuu palveluun sisään omalla opiskelija tunnuksella ja koska hän on ilmoittanut sähköpostilla opinäytetyön tarkastaja opettajalle että työ on palautus kelpoinen, hän on saanut kertakäyttöisen ja aika rajatun salasanan. Hän kirjautuu palveluun ja palauttaa opinäytetyön arvioitavaksi. Ja sitten alkaakin odottelu, kun hän odottaa arvioinnin valmistumista. Määrittelemättömän ajan kuluttua Otto Opiskelija saa sähköpostiinsa ilmoituksen että opinäytetyö on arvioitu ja tarvitsisi pari korjausta. Otto tekee korjaukset ja ilmoittaa taas opettajalle että työ on palautuskelpoinen ja saa uuden salasanan ja palauttaa korjatun työn. Taas alkaa odottelu mutta sen päätyttyä opettajalta on tullut sähköposti että opinäyte työ on arvioitu ja hyväksytty.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

### Profiilikuvaukset

* [Opiskelija](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/Opiskelija)
* [Tilaaja](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/Tilaaja)
* [Vertainen](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/Vertainen)
* [1. Ohjaaja](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/1.-Ohjaaja)
* [2. Ohjaaja](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/2.-Ohjaaja)
* [Koulutusvastaava](https://github.com/Bashrak/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/wiki/Koulutusvastaava)

## Sidosryhmäkuva (Stakeholder map)


![](https://i.imgur.com/gAjaVcP.png)


## Asiakaspolku (Customer Journey)


![](http://i.imgur.com/ILsQDZ8.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Opiskelija saa kertäkayttöisen salasanan | Tietoturva | Kaikki | 
| GENREQ002 | Opiskelija voi palauttaa opinäytetyönsä ohjelman kautta arvioitavaksi | Käytettävyys | Kaikki | 
| GENREQ003 | Opiskelija voi nähdä arvioidun palautuspäivän arvijoilta | Käytettävyys | Kaikki | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)






## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi






## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )




# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio



# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


