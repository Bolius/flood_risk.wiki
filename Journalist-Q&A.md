# Q & A på vandet kommer
Formidlingsafdelingen skal kunne svare på de gængse spørgsmål til modellen. 
Her er en liste over spørgsmål/svar. 

## Hvordan beregner vi risiko for oversvømmelse?

- **Stormflod:** Ved stormflod bruger vi data fra den havstigningsmodel
  der blev udarbejdet i 2016 af [Miljø og fødevareministeriet][miljoegis]. Vi
  bruger den model til at se om huset bliver oversvømmet ved en vandstigning
  på følgende højder:

  - Oversvømmelse ved 1.4 meter medfører _høj_ risiko.
  - Oversvømmelse ved 1.9 meter medfører _mellem_ risiko.
  - Ellers giver vi _lav_ risiko

- **Skybryd:** Risikoen ved skybrud er en kombination af 4 faktorer:

  - **Kælder:** har du en kælder vil det øge din risiko. Kælder data
    hentes fra BBR.
  - **Lavning:** Vi bruger den _blue spot_ model [Miljø og fødevareministeriet][miljoegis] lavede i 2016. Den viser hvilke områder
    der vil samle vand ved en bestemt mængde regn. Vi har sat den til 15mm.
    Samtidigt henter vi et kort over bygninger fra [kortforsyningen][build].
    Vi sammenholder de to kort, hvis 10% af huset er ramt af en lavning
    øger det risikoen, ellers ikke.

  - **Hydraulisk ledeevne:** Det er en værdi der hentes fra nedbørs
    sektionen fra [Miljø og fødevareministeriet][miljoegis]. Grænserværdi er
    som.
    - Mindre end 150ML medfører Høj risiko
    - Mindre end 350ML medfører Mellem risiko
    - Højere end 350ML medfører Lav risiko
  - **Befæstelsesgrad:** Vi bruger kortet over befæstelsesgrad fra
    [Miljø og fødevareministeriet][miljoegis], vi hentet et kvadrat på 200
    meter med huset i midten og tager den gennemsnitlige befæstelsesgrad
    inden for det område.
    - Højere end 50% befæstelsesgrad medfører Høj risiko
    - Højere end 35% befæstelsesgrad medfører Mellem Risiko
    - Lavere end 35% befæstelsesgrad medfører Lav Risiko

  Disse 4 faktorer bliver så kombineret til at give en risiko, det er
  kælder og lavning der vægter højst.

## Et svar ifm. tekniske problemer

Tjenesten benytter sig af 5 forskellige dynamiske datakilder til at hente data.
Hvis en af disse tjenester fejler kan vi ikke give et svar.
Vi beklager tekniske problemer, men samler log filer og undersøger huller i
dataene. Så hvis din adresse ikke svarer så prøv igen senere når vi har haft en
chance for at undersøge.

## Usikkerheder ved datagrundlaget

Vores datagrundlag tager ikke højde for følgende:

- Ændringer i terræn efter 2016
- Kloak og andre dræn.
- Vandløb
- Evt. andre ting vi ikke har forudset

[miljoegis]: http://miljoegis.mim.dk/spatialmap?&profile=miljoegis-klimatilpasningsplaner
[build]: https://download.kortforsyningen.dk/content/inspire-building
