# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Vaatimusmäärittely on laadittu sähköiselle opinnäytetyö arviointiohjelmalle. Ohjelman kohderyhmät ovat Jamkin henkilökunta ja oppilaat.
### Palvelukuvaus
-Palvelulla pyritään nopeuttaan opinnäytetyönarviointia
-Oppilastietää näyttötyön etenemisen
-Tarvittaessa Oppilas ja opettaja voivat keskustella ohjelmassa näyttötyönvirheitä tai kehitysehdotuksista
### Vaatimusmäärittelytyön tilaaja
Työn tilaajana Karo
### Vaatimusmäärittelyn toimittaja
Toimittaja on Vo Van, JAMK ohjelmisto/kyberturvallisuuden opiskelija

## Asiakastarina
-Oppilas tekee näyttötyön ja laittaa sen ohjelmaan <br>
-Opettaja pystyy katsomaan ja arvioimaan näyttötytötä<br>
-Opettaja lähettää myös työn vertaisopiskelijalle<br>
-Näyttötyötä korjtataan ja lähetetään tarkastajalle<br>
-Tarkastaja joko hyväksyy tai ei<br>
-Hyväksytty näyttötyö lähetään ohjelmmalle ja oppilas saa tiedon siittä<br>
-Oppilas valmistuu<br>
## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)


![sidosryhmä](http://i.imgur.com/zjJCqbV.jpg)

| Profiili | kuka |
|:-:|:-:|
| [Hessu](profiili1) | Opiskelija | 
| [Teemo](profiili2) | Opiskelija | 
| [Obbe](profiili3) | Opettaja | 
| [Takku](profiili4) | Tarkastaja | 
| [Sepi](profiili5) | Palvelun ylläpitäjä| 
| [Jorma](profiili6) | Palvelun ylläpitäjä| 
## Asiakaspolku (Customer Journey)

![Asiakas](http://i.imgur.com/5JCzsGP.png)





## Yleiset käyttötapaukset (General Use Cases)


![](http://i.imgur.com/Ws6CSMV.jpg)

## TouchPoint


![](http://i.imgur.com/4gRkZRX.png)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Web-selaimen yhteensopivuus | Web | Palvelun tuottaja | 
| REQ002 | Oma tieto mistä asiakas voi seurata statustaan | Web | Palvelun tuottaja  | 
| REQ005 | Toimivuus älypuhelimeille | Web | Palvelun tuottaja  | 
| REQ003 | Yhteyden pito tarkastajille/opettajille | Kommunikointi | Palvelun tuottaja  | 
| REQ003 | Chat/forum | Kommunikointi | Palvelun tuottaja  | 
| REQ004 | palvelu osaa lähettää asiakkaalle tieto jokaisesta statuksen muutoksesta | Kommunikointi | Palvelun tuottaja  | 



## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)



### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Helppokäyttöinen | Suorituskyky | ylläpito  | 
| REQ002 | Yksinkertaisuus | Suorituskyky |ylläpito  | 

### Luotettavuus?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Salattu yhteys | Luotettavuus |ylläpito  | 



### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Web salaus | Tietoturva | ylläpito | 


### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Helppokäyttöinen | Käytettävyys | ylläpito | 
| REQ002 | Kaikki tarvittavat pääsivulla | Käytettävyys | ylläpito | 


## Palvelu MockUp-prototyyppi

![](http://i.imgur.com/PdA0iFu.png)
[Mockup](https://www.fluidui.com/editor/live/preview/p_aO9fZuLlNUewJQB6A4U6Tf3e1VdTV53o.1489595916793)


## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | 
| :-: | :-: | 
| [Arviointiprosessi](Arviointiprosessi)| 1 |
| [Nopea/helppokäyttö](Nopea/helppokäyttö) |2 |
| [Yhteydenpito](Yhteydenpito )|3 |


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus  | Vastuullinen |
|:-:|:-:|:-:|
| REQ001 | [Registration](Registration ) | Ylläpito | 
| REQ002 | [LogIn/LogOut]( LogIn/LogOut ) | Ylläpito  | 
| REQ003 | [FileUpload]( FileUpload) | Ylläpito  | 
| REQ004 | [Contact]( contact ) |Ylläpito  | 




