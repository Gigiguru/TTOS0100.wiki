### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Vo
  * Testitapauksen hyväksyjä: Vo
  * Luontipvm : 26.06.2015

### Päivityshistoria

* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 26.06.2015 - Narsuman - testitapaus luotu

### Testin kuvaus
T1 Registrointi onnistuu ongelmitta
T2 Tarkista että registroimiseen kuluva aika ei ylitä 3 sekunnin rajaa alle palvelun ollessa kuormitettu alle 80 % 



### Testin tavoite

Tarkistetaan registrointi ominaisuutta kaikilla selaimilla ja kuorman alla


### Alkutilanne (Pre-state): 

Palvelu päällä, kirjautumissivulla, odottaa syötettä käyttäjänimi kenttään.
### Testiaskeleet (Test Steps)

esim 1:
Registroityminen normaalisti ja kuorman alla

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. registroityminen kaikilla selaimilla | pitäisi onnistua|
| 2. Registroityminen kuorman alla | pitäisi onnistua mutta aikaa ei saisi ylittää 30min |


### Huomioitava testin aikana

 * *Huomioi:* Registrotyessä nappulat eivät toimi
 * *Huomioi:* Registoitynyt käyttäjä pitäisi olla tietokannassa

### Testin lopputilanne (End-State)
Testi onnistui ongelmitta


### Testin "tuomio"/tulos Pass:


PASS