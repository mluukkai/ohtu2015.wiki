## 6

Sekä <code>Henkilo</code> että <code>Palkanlaskenta</code> rikkovat _single responsibility_ -periaatetta.

Henkilön vastuulla nyt ainakin 2 asiaa:
* tuntea henkilöön liittyvät 'perustiedot' kuten nimi ja osoite
* laskea palkka ja pitää kirjaa henkilön tekemistä työtunneista joista ei ole maksettu palkkaa

Palkanlaskennalla on vastuita vieläkin enemmän
* kirjata työtunteja henkilöille ja pyytää työntekijöitä laskemaan palkat 
* muotoilla metodien <code>tyontekijat</code> ja <code>maksuhistoria</code> palauttamat tulokset _csv_-muototoon 
* suorittaa palkanmaksu verkkorajapinnan avulla (luokalta <code>MaksupalveluRajapinta</code> peritty toiminnallisuus)

_Favor composition over inheritance_ rikkoutuu myös ikävästi sillä Palkanlaskenta _perii_ Maksupalvelurajapinnan saadakseen sillä olevan toiminnallisuudet. Tämä ei todellakaan ole järkevää perinnän hyödyntämistä!

Perintä aiheuttaa myös ikävän ja täysin tarpeettoman konkreettisen riippuvuuden Palkanlaskennan ja Maksupalvelurajapinnan välille.

Koodihajuista mainittakoon ainakin seuraavat:
* [Primitive obsession](https://sourcemaking.com/refactoring/smells/primitive-obsession) osoite on talletettu merkkijonoksi, myös rahamäärän (ja tuntipalkan) tallettaminen int-arvona on huono tapa. Edeliset olisi parempi hoitaa omana luokkanaan.
* [Long method](https://sourcemaking.com/refactoring/smells/long-method) ainakin muutama Palkanlaskennan metodeista on aivan liian pitkä
* [Duplicate code](https://sourcemaking.com/refactoring/smells/duplicate-code) tuloksen muotoilu csv-muotoon tapahtuu lähes samalla tavalla kahdessa eri Palkanlaskennan metodissa 
* [Divergent change](https://sourcemaking.com/refactoring/smells/divergent-change) tuloksen muotoilu esim. xml:nä edellyttäisi muutoksia moneen paikkaan koodia

```java
```

m

```java
```

m

```java
```

```java
```