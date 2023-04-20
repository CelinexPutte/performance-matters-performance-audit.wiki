https://pagespeed.web.dev/analysis/https-www-vcspaarnestad-nl/zwb3aqm2qx?form_factor=desktop

# Metrics
## Largest Contentful Paint (LCP)
**Score:**<br>
2.9 sec (rood)

**Aanbevelingen**<br>
* Eerste reactietijd van server verkorten
* Verwijder bronnen die de weergave blokkeren

**Diagnostische gegevens:**<br>
* Vermijd enorme netwerkpayloads
* Doorlinken van kritieke verzoeken voorkomen
* LCP-element (grootste weergave met content)

**Tips:**<br>
* Houd de reactietijd van de server voor het hoofddocument kort, omdat alle andere verzoeken daarvan afhankelijk zijn
* Overweeg kritieke JS/css inline te leveren en alle niet-kritieke JS/stijlen uit te stellen
* Stel verzoeken uit totdat ze nodig zijn
* Optimaliseer verzoeken om zo klein mogelijk te zijn
* Cacheverzoeken zodat de pagina de bronnen niet opnieuw downloadt bij herhaalde bezoeken
* Overweeg de lengte van ketens te verkleinen, de downloadgrootte van bronnen te beperken of het downloaden van onnodige bronnen uit te stellen om de laadtijd van de pagina te verbeteren

## Cumulative Layout Shift (CLS)
**Score:**<br>
0.019 (groen)

**Aanbevelingen**<br>
_Geen_

**Diagnostische gegevens:**<br>
* Afbeeldingselementen hebben geen expliciete `width` en `height`
* Grote indelingsverschuivingen vermijden

**Tips:**<br>
* Stel een expliciete breedte en hoogte in voor afbeeldingselementen om opmaakverschuivingen te verminderen en CLS te verbeteren

## First Contentful Paint (FCP)
**Score:**<br>
0.7 sec (groen)

**Aanbevelingen**<br>
* Eerste reactietijd van server verkorten
* Verwijder bronnen die de weergave blokkeren

**Diagnostische gegevens:**<br>
* Doorlinken van kritieke verzoeken voorkomen

**Tips:**<br>
* Houd de reactietijd van de server voor het hoofddocument kort, omdat alle andere verzoeken daarvan afhankelijk zijn
* Overweeg kritieke JS/css inline te leveren en alle niet-kritieke JS/stijlen uit te stellen
* * Overweeg de lengte van ketens te verkleinen, de downloadgrootte van bronnen te beperken of het downloaden van onnodige bronnen uit te stellen om de laadtijd van de pagina te verbeteren

## Speed Index (SI)
**Score:**<br>
1.0 sec (groen)

**Aanbevelingen**<br>
_Geen_

**Diagnostische gegevens:**<br>
_Geen_

**Tips:**<br>
_Geen_

## Total Blocking Time (TBT)
**Score:**<br>
0 ms (groen)

**Aanbevelingen**<br>
_Geen_

**Diagnostische gegevens:**<br>
* Lange taken in de primaire thread vermijden

**Tips:**<br>
* Splits grote scripts op

# Alle aanbevelingen
<img src="https://user-images.githubusercontent.com/112859814/233380900-e9aa223e-3931-4003-a1d3-a05beb11980e.jpg" alt="" width=70%>

# Alle diagnostische gegevens
<img src="https://user-images.githubusercontent.com/112859814/233380945-4f8c06e9-3a33-4142-833c-be36aec14b5c.jpg" alt="" width=70%>