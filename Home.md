# JavaScript

## Tietotyypit

Tietotyyppi | Esimerkki
---|---
luku (number) | -4.9 tai 32
merkkijono (string ) | 'koira' tai "kissa"
totuusarvo (boolean) | true tai false
määrittelemätön/tuntematon | undefined null

## Muuttujat


## Operaattorit

Operaattori | Esimerkki
---|---
+(yhteenlasku) | 4 + 5
-(vähennyslasku) | 4.5 - 3.1
*(kertolasku) | 90 * 0.23
/(jakolasku) | 3 / 20
**(potenssiin korotus) | 2 ** 10
%(modulo, jakojäännös) | 10 % 6

- Laskujärjestys = sulut, potenssi, kertolasku & jakolasku, lisäys & vähennys

## Merkkijono

- Merkkijonon pituuden saa selvillä.
```javascript
info.length
```

- Pidempiä merkkijonoja voidaan muodostaan yhdistelemällä lyhyempiä. Lausekkeessa voi olla mukana muuttujia sekä lukuja.
```javascript
let name = 'Lenni';   //name on muuttuja jolle on annettu arvo Lenni (aina ensikisi let sitten muuttuja ja muuttujan arvo)
console.log('Koiran nimi on: ' + name);  //console.log on funktio  muuttujan name jonka arvo on Lenni
```

## Vertailu operaattori
- Käytetään usein ehtolauseissa. Vertailuoperaatio palauttaa totuusarvon (true/false)

Vertailuoperaattori | Esimerkki
---|---
<(pienempi kuin) | 2 < 2
\>(suurempi kuin) | -1 > 0
<=(pienempi tai yhtäsuuri kuin) | 20 <= 2
\>=(suurempi tai yhtäsuuri kuin) | -1 >= -1
==(yhtäsuuri) | 90 == "90"
===(yhtäsuuri ja samaa tyyppiä) | 90 ===900/10
!=(erisuuri) | 2 != 10

## Ehtolause

### Lyhyt ehtolause.
- Alustetaan ensin muuttujat a ja b. Jos vertailu a > b saa arvon true, palautuu "kissa" muuten "koira"
```javascript
let a = 10;
let b = 9;
let kumpi = a > b ? 'kissa' : 'koira';
console.log(kumpi);
```
Ohjelma tulostaa: (koska a on isompi kuin b)
```
kissa
```
- Jos tosihaarassa pitää suorittaa enemmän koodia, on parempi käyttää if-else-rakennetta (aaltosulkujen sisään voi laittaa useita rivejä koodia ns. koodilohko) Muuten sama kuin yläpuolella mutta if-else rakenteella

```javascript
let a = 10;
let b = 9;
if(a > b){
    kumpi = "kissa"
    } else {
    kumpi = "koira"
      }

console.log(kumpi);
```
Ohjelma tulostaa:
```
kissa
```





