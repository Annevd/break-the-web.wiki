# Features

Voordat we aan het testen beginnen hebben we eerst in een groepje alle features onderzocht en wat voor impact het zou kunnen hebben op een website.

## 1. Performance test & Internet snelheid
Een performance test zoals Lighthouse of PageSpeed Insights is eigenlijk zoals een snelheidsmeter voor websites. Het kijkt naar dingen zoals hoe snel je site laadt en hoe soepel het werkt. Het helpt developers om te testen of hun site snel genoeg is en of er dingen zijn die ze kunnen verbeteren voor een betere User Experience!
 
### Metrics
Een performance test zoals bijvoorbeeld Lighthouse kijkt naar de volgende metrics:
 
1. **10% First Contentful Paint (FCP):** Geeft aan hoe snel gebruikers inhoud zien na het openen van de pagina.
2. **10% Speed Index (SI):** Meet hoe snel de inhoud van een pagina zichtbaar wordt.
3. **25% Largest Contentful Paint (LCP):** Meet de laadtijd van het grootste contentelement.
4. **25% Cumulative Layout Shift (CLS):** Evalueert de visuele stabiliteit van een pagina door onverwachte layoutverschuivingen te meten.
5. **30% Total Blocking Time (TBT):** Meet de totale tijd dat de hoofdthread van de pagina geblokkeerd is voor input.
 
### Hoe kan je elke metric verbeteren?
 
1. **First Contentful Paint (FCP):** Zorg ervoor dat de belangrijkste delen van je pagina snel zichtbaar worden, zoals belangrijke tekst of afbeeldingen. Vermijd grote elementen die het laden vertragen.
2. **Speed Index (SI):** Maak je pagina's lichter door afbeeldingen te optimaliseren (compressen) en onnodige scripts/code te verwijderen. Hoe sneller de pagina opbouwt, hoe beter!
3. **Largest Contentful Paint (LCP):** Optimaliseer de laadtijd van grote content, zoals afbeeldingen of video's. Comprimeer foto's!!
4. **Cumulative Layout Shift (CLS):** Houd je layout stable terwijl de pagina laadt. Voorkom dat elementen verschuiven terwijl de gebruiker ermee bezig is, zodat ze niet per ongeluk op de verkeerde knop drukken. Zo frustrerend!
5. **Total Blocking Time (TBT):** Voorkom dat je pagina vastloopt door zware functies. Optimaliseer je code!
 
### Bronnen
- [Lighthouse Performance Score Metrics](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring#metric-scores)

## 7. Content/Ad blockers

Adblockers kun je gebruiken om advertenties en tracking cookies in de webbrowser te blokkeren. 
De populariteit van ad-blockers is de afgelopen drie jaar snel gestegen. Volgens GlobalWebIndex gebruikt momenteel al 47% van alle internetgebruikers wereldwijd ad-blockers.

### Mogelijke problemen

- Een bijeffect van ad-blockers is dat ze niet alleen advertenties, maar ook Google Analytics blokkeren. Dit kan een probleem worden als je afhankelijk bent van Google Analytics. Als je 10 tot 30 procent van je data mist kan dit invloed hebben op het optimaliseren van je online advertenties en waar je budgetten voor gebruikt.
- Door adblockers hebben websites minder advertentie-inkomsten.
- Soms kom je met een adblocker simpelweg niet op een website. Je moet hem eerst uitzetten voordat je de website kan bezoeken.
- Soms blokkeert een adblocker bepaalde delen van een website, zoals tekst, afbeeldingen of video's, waardoor ze niet correct worden weergegeven in je browser. Om deze website toch te kunnen bekijken zoals bedoeld, kun je deze toevoegen aan de uitzonderingslijst van je adblocker.
- Sommige ad- en content blockers kunnen scripts en trackingcodes blokkeren die worden gebruikt voor het laden en bijhouden van de website. Dit kan de laadtijd van de website vertragen.
- Als bepaalde scripts of trackingcodes worden geblokkeerd, kan dit leiden tot inconsistentie in de functionaliteit van de website, zoals het niet correct werken van formulieren, interactieve elementen of ingebouwde functies.

### Hoe kan je dit testen?

Je kan de impact van adblockers testen door er zelf een te gebruiken op je gekozen website.

1. **Download een adblocker** naar keuze en ga naar je website
2. **Controleer advertenties en content:** Kijk of er advertenties of andere content zijn die normaal gesproken door adblockers worden geblokkeerd. Let op ontbrekende advertenties, banners, pop-ups of andere elementen die mogelijk niet worden weergegeven.
3. **Controleer functionaliteit:** Test de functionaliteit van de website, zoals interactieve elementen, formulieren, video's en andere ingebouwde functies. 
4. **Meet de laadtijd van de website met en zonder de ad- en content blockers ingeschakeld.** Met bijvoorbeeld Pagespeed Insights.

### Bronnen

- [De toenemende impact van ad-blockers voor Google Analytics](https://www.emerce.nl/achtergrond/ad-blockers-google-analytics)
- [Wat is een Adblocker?](https://www.consumentenbond.nl/internet-privacy/wat-is-een-adblocker)