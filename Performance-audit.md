https://pagespeed.web.dev/analysis/https-www-vcspaarnestad-nl/zwb3aqm2qx?form_factor=desktop

# Metrics
## Largest Contentful Paint (LCP)
**Wat is het:**<br>
Dit is een belangrijke, gebruikersgerichte maatstaaf voor het meten van de waargenomen laadsnelheid, omdat het het punt in de tijdlijn voor het laden van de pagina markeert wanneer de hoofdinhoud van de pagina waarschijnlijk is geladen.

**Wat meet het:**<br>
Het rapporteert de weergavetijd van de grootste afbeelding of het grootste tekstblok dat zichtbaar is in de viewport, ten opzichte van het moment waarop de pagina voor het eerst werd geladen.

**Hoe kan je het verbeteren:**<br>
* Elimineer vertraging bij het laden van bronnen
* Elimineer element render vertraging
* Verminder de laadtijd van bronnen
* Verkort de tijd tot eerste byte

## Cumulative Layout Shift (CLS)
**Wat is het:**<br>
Dit is een belangrijke, gebruikersgerichte maatstaf voor het meten van visuele stabiliteit, omdat het helpt te kwantificeren hoe vaak gebruikers onverwachte lay-outverschuivingen ervaren.

**Wat meet het:**<br>
Dit meet de grootste reeks van lay-outverschuivingsscores voor elke onverwachte lay-outverschuiving die optreedt gedurende de gehele levensduur van een pagina.

**Hoe kan je het verbeteren:**<br>
* Voeg altijd attributen `width` en `height` afmetingen toe aan afbeeldingen en video-elementen
* Reserveer statisch ruimte voor de advertentieruimte
* Wees voorzichtig bij het plaatsen van niet-plakkerige advertenties aan de bovenkant van het kijkvenster
* Vermijd het samenvouwen van de gereserveerde ruimte als er geen advertentie wordt geretourneerd wanneer de advertentieruimte zichtbaar is door een tijdelijke aanduiding weer te geven
* Elimineer verschuivingen door het grootst mogelijke formaat te reserveren voor de advertentieruimte
* Kies het meest waarschijnlijke formaat voor de advertentieruimte op basis van historische gegevens
* Vermijd het invoegen van nieuwe inhoud boven bestaande inhoud, tenzij als reactie op een gebruikersinteractie
* Geef de voorkeur aan `transform` animaties, boven animaties die eigenschappen van lay-outwijzigingen activeren.

## First Contentful Paint (FCP)
**Wat is het:**<br>
Dit is een belangrijke, gebruikersgerichte maatstaf voor het meten van de waargenomen laadsnelheid, omdat het het eerste punt in de laadtijdlijn van de pagina markeert waar de gebruiker iets op het scherm kan zien.

**Wat meet het:**<br>
Dit meet de tijd vanaf het moment dat de pagina begint te laden tot het moment waarop een deel van de inhoud van de pagina op het scherm wordt weergegeven.

**Hoe kan je het verbeteren:**<br>
* Elimineer bronnen die de weergave blokkeren
* Verklein CSS
* Verwijder ongebruikte CSS
* Verwijder ongebruikte JavaScript
* Maak vooraf verbinding met de vereiste oorsprongen
* Responstijden van servers verkorten (TTFB)
* Vermijd omleidingen van meerdere pagina's
* Sleutelverzoeken vooraf laden
* Vermijd enorme netwerkladingen
* Serveer statische activa met een efficiënt cachebeleid
* Vermijd een buitensporige DOM-grootte
* Minimaliseer de diepte van kritieke verzoeken
* Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van webfonts
* Houd het aantal verzoeken laag en de overdrachtsgroottes klein

## Speed Index (SI)
**Wat is het:**<br>
Dit laat zien hoe snel de content van een pagina zichtbaar is.

**Wat meet het:**<br>
Dit meet hoe snel inhoud visueel wordt weergegeven tijdens het laden van de pagina.

**Hoe kan je het verbeteren:**<br>
* Minimaliseer het werk van de hoofddraad
* Verminder de uitvoeringstijd van JavaScript
* Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van webfonts

## Total Blocking Time (TBT)
**Wat is het:**<br>
Dit is de som van alle tijdsperioden tussen FCP en Time to Interactive, wanneer de taak langer was dan 50 milliseconden. 

**Wat meet het:**<br>
Dit meet de totale hoeveelheid tijd dat een pagina is geblokkeerd om te reageren op gebruikersinvoer, zoals muisklikken, tikken op het scherm of indrukken van het toetsenbord.

**Hoe kan je het verbeteren:**<br>
* Het verminderen van JavaScript-payloads met codesplitsing 
* Het verwijderen van ongebruikte code
* Het efficiënt laden van JavaScript van derden
* Het herstructureren van de code door een meer specifieke selector te gebruiken die slechts 10 knooppunten retourneert

## Opportunities
<img src="https://user-images.githubusercontent.com/112859814/233380900-e9aa223e-3931-4003-a1d3-a05beb11980e.jpg" alt="" width=70%>

# Diagnostics
<img src="https://user-images.githubusercontent.com/112859814/233380945-4f8c06e9-3a33-4142-833c-be36aec14b5c.jpg" alt="" width=70%>