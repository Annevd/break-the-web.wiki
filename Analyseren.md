# Features

Voordat we aan het testen beginnen hebben we eerst in een groepje alle features onderzocht en wat voor impact het zou kunnen hebben op een website. Ik heb Ad/contentblockers & aan de hand van mijn onderzoek Javascript onderzocht. De rest hebben we onderverdeeld.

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
 
### Hoe kun je dit testen?

Dit kun je testen via Lighthouse of services zoals Pagespeed Insights.

### Bronnen
- [Lighthouse Performance Score Metrics](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring#metric-scores)

## 2. Afbeeldingen
 
 
### Wat gebeurt er als afbeeldingen niet kunnen worden getoond?
 
Als een afbeelding niet kan worden getoond, komt dat vaak doordat er een fout is in het path van de image. Dan komt er vaak een klein icoontje van een image file te staan, zoals hieronder.
 
<img width="200" src="https://github.com/Annevd/break-the-web/assets/144004647/1c93bd14-3ed8-4aae-b297-83c771647cb0">
 
Als je de image een width en height heb gegeven, neemt het nog steeds die ruimte in, en heeft het ook dezelfde andere styling elementen, zoals de border enz. Ook voorkomt een vaste width en height een layout shift, wat ook weer voor problemen en verwarring kan zorgen.
 
Als de image een alt heeft, dan komt die er te staan.
 
<img width="200" src="https://github.com/Annevd/break-the-web/assets/144004647/750dfd2f-da86-4d92-b18c-01f165c0da5e">
 
Dit toont ook weer aan dat de alt van een img erg belangrijk is, en dat het belangrijk is dat er ook echt staat wat de image is.
 
 
### Werkt de site verder nog?
 
Ja, het kan alleen voor verwarring zorgen. Het werkt het beste wanneer een image en vaste height en width heeft om layout shifts te voorkomen, en een alt heeft zodat iemand nog steeds wat er zou moeten staan.
 
 
### Hoe kan je dit testen?
 
Dit kan je testen door een onjuist path voor een image in te voeren, en het effect te zien. Ik heb hier geen online tools voor kunnen vinden.

## 3. Custom Fonts

### Wat als custom fonts niet werken?

Als custom fonts niet werken, word automatisch Times gebruikt, het automatische font van de meeste browsers.

![image](https://github.com/Annevd/break-the-web/assets/144004647/0f1d9030-e495-4925-b592-b946c81a3ffb)

![image](https://github.com/Annevd/break-the-web/assets/144004647/438ad164-42c5-4db0-9f02-f2166276aee0)

 
Dit is een serif font, wat niet super fijn is om veel tekst te lezen op een scherm. Hiervoor kun je een fallback meegeven in css, vaak word hier arial, helvetica, sans-serif gebruikt. Dit is ook een font die automatisch in browsers zit ingebouwd, en kan dus altijd geladen worden.

### Werkt de site verder nog?

Ja. Het kan wel voor problemen zorgen wanneer de tekst in bijvoorbeeld de header specifiek gestyled is, waardoor bij het fallback of Times font de styling er niet goed uit zet, of bijvoorbeeld niet volledig in beeld is.

### Hoe kan je dit testen?

Je kan de link naar het stylesheet of document van het font verwijderen/aanpassen zodat het niet meer klopt, en zelf hier de impact van zien. Ik heb hier geen online tools voor kunnen vinden.

### Wat als icon fonts niet werken?

Icon fonts worden door browsers gezien als tekst. Dit word opeghaald met een HTTP request, en wanneer dit niet lukt of erg traag gaat, resulteert dit in FOUC, flash of unstyled content. Hierdoor kunnen de icons geladen worden als een simpel vierkant, of soms als andere soorten tekens of symbolen. Het kan ook dat geladen word als een leeg vlak. Dit is verwarrend voor de gebruiker.
Ook worden Icon Fonts over het algemeen als tekst gezien door browsers, waardoor het niet direct accessible is. Zo kan het zijn dat screen readers het icoon overslaan, of unpronouncable zeggen.
Een beter alternatief zijn SVG icons, omdat svgs semantisch gezien wel afbeeldingen zijn.

### Werkt de site verder nog?

Ja maar nee. De site heeft nog zijn functionaliteit. maar het kan dingen erg onduidelijk maken.

### Hoe kan je dit testen?

Je kan de link naar het stylesheet of document van het font verwijderen/aanpassen zodat het niet meer klopt, en zelf hier de impact van zien. Ik heb hier geen online tools voor kunnen vinden.

### Bronnen

- [van alles over icon fonts en alternatieven](https://www.irigoyen.dev/blog/2021/02/17/stop-using-icon-fonts/#flash-of-unstyled-content-(fouc))

## 4. Kleur en kleurenblindheid

**Kleurenblindheid:** kleuren niet kunnen waarnemen zoals ze in werkelijkheid zijn.

**Volledige kleurenblindheid:** zwart, wit en grijs waarneming.

* Rood-groenkleurenzienstoornis: meest voorkomend, moeite hebben met het onderscheiden van de kleuren rood en groen (door deuteranomalie of deuteranopie)
 
* Kleurcontrast: het verschil in de ene kleur met de ander

### Mogelijke problemen & oplossingen

Bij onvoldoende contrast in kleur van een tekst en zijn achtergrond, kunnen zich de volgende problemen voordoen:

* De tekst is door de gebruiker moeilijk te lezen
* Items binnen een website die naast elkaar staan zijn niet goed te onderscheiden van elkaar
* Rode of groene warning messages kunnen door kleurenblinden niet goed begrepen worden
* Text overlays op images of videos kunnen moeilijk leesbaar zijn
* Links niet kunnen detecteren binnen een lap tekst door onvoldoende contrast

Je kan voor een betere toegankelijkheid zorgen door rekening te houden met het volgende:

* Kleuren met een betere kleurcontrast gebruiken
* Labels en symbolen gebruiken voor een betere toegankelijkheid
* Patronen en textures gebruiken in grafieken voor een duidelijke onderscheiding
* Bepaalde kleuren combinaties vermijden
* De opaciteit van de achtergrond verminderen bij een text overlay
* Links een aparte styling geven
 
### Hoe kan je dit testen?

* WCAG: the web content accessibility guideline volgens als referentie voor een betere toegankelijkheid. Het WCAG heeft 3 niveaus van toegankelijkheid A, AA en AAA, probeer zoveel mogelijk te streven naar level AA.
 
* Lighthouse accessibility test: een algemene test op toegankelijkheid op een website, waarmee dus o.a. ook op kleurcontrast wordt getest.
 
* color contrast accessibility validator: een tool waarmee je kunt testen of het kleurcontrast binnen je website voldoende is volgens de WCAG guideline.
 
* Colorblindly Chrome extension: een extensie voor het nabootsen van een website dat wordt waargenomen door een kleurenblinde.

### Bronnen

* [understanding colorblindness](https://www.a11yproject.com/posts/understanding-colourblindness/)
* [what is color contrast?](https://www.a11yproject.com/posts/what-is-color-contrast/)
* [WCAG contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

## 5. muis / trackpad

De gemiddelde gebruiker gebruikt een muis of een trackpad tijdens het surfen op de browser. Maar wat als je vanwege omstandigheden, bijv. een motorische beperking geen fijne motoriek hebt en dus geen muis of trackpad kunt bedienen? Hier is een oplossing voor: het gebruik van een keyboard. Meestal wordt de tab-toets gebruikt voor het navigeren door interactieve elementen binnen een website.

### Mogelijke problemen

Gebruikers met een keyboard-only kunnen vaak niet goed door een website navigeren omdat ze de volgende problemen tegen komen:
 
* Geen duidelijke focus op interactieve elementen
* Verwarring door focus op elementen die niet interactief zijn
* Onlogische volgorde tijdens het tabben
* Keyboard focus dat ergens vast blijft hangen in de content, eg. de menu.
 
### Hoe kun je dit testen?

* De handmatige keyboard test: zelf met de tab-toets door je website heen tabben om te kijken of deze goed te navigeren is. Hierbij kun je letten op de DOM-order en keyboard focus op interactieve elementen
* Het begint eigenlijk al met je HTML, namelijk de juiste html semantiek gebruiken voor interactieve elementen. Met CSS interactieve elementen een andere styling geven.

### Bronnen:

* [keyboard techniques](https://webaim.org/techniques/keyboard/)
* [keyboard accessibility fundamentals](https://www.w3.org/WAI/fundamentals/accessibility-principles/#keyboard)

## 6. JavaScript
 
### Wat als Javascript niet werkt?
 
- Interactieve elementen zoals knoppen en formulieren werken niet meer, dus je kunt niet klikken of iets invullen.
- Dynamische inhoud zoals pop-ups en carrousels worden niet geladen, dus je mist mogelijk belangrijke informatie.
- Formulieren worden niet gevalideerd, dus je kunt per ongeluk onjuiste gegevens verzenden.
- Geen coole visuele effecten zoals animaties of hover-effecten, dus de site ziet er misschien een beetje saai uit.
- Moderne webapplicaties met geavanceerde functies zoals kaarten of online betalingen werken mogelijk helemaal niet.
- Veel UI states worden niet weergegeven, dit zorgt voor onduidelijkheden.
- Je kunt niet door het menu navigeren als dit alleen met Javascript is gemaakt.
 
### Hoe kun je je website zo goed mogelijk laten werken zonder JavaScript?
 
Als je je website wilt laten werken zonder JavaScript, moet je teruggaan naar de basis. Zorg ervoor dat alle links, knoppen en formulieren enz werken zonder dat er JavaScript nodig is. Houd het simpel en vermijd fancy dynamische effecten. Focus op een goede structuur en duidelijke navigatie/ui, zodat gebruikers gemakkelijk kunnen vinden wat ze zoeken. En vergeet niet om te testen!!! Om dit te bereiken kun je gebruik maken van Progressive Enhancement:
 
**HTML (Laag 1 - Basisfunctionaliteit):**
Zorg ervoor dat de HTML-structuur van je website solide is en alle essentiële inhoud bevat.
Gebruik semantische HTML-elementen voor navigatie, inhoud en formulieren, zodat de website toegankelijk is en goed werkt zonder opmaak.
 
**CSS (Laag 2 - Visueel):**
* Verbeter de visuele presentatie van je website met CSS, maar zorg ervoor dat de inhoud nog steeds begrijpelijk en toegankelijk is zonder opmaak.
* Maak gebruik van CSS voor het stylen van tekst, lay-out, kleuren, en dingen als hovers etc.
 
**JavaScript (Laag 3 - Optionele enhancements - The fun stuff):**
* Voeg optioneel JavaScript toe om de gebruikerservaring te verbeteren en interactieve functies toe bouwen.
* Gebruik JavaScript voor het implementeren van dynamische elementen zoals modale vensters, dropdown-menu's en carrousels, maar zorg ervoor dat de basisfunctionaliteit van de website nog steeds werkt zonder JavaScript.

**Mogelijke oplossingen:**
* Maak gebruik van een `overflow` en `scroll-snap` bij carrousels zodat gebruikers ook zonder Javascript toegang hebben tot alle content.
* Voor zeer belangrijke dingen zoals een navigatie kan je nadenken of het handig is deze ook met alleen CSS te maken, zodat gebruikers alsnog jouw website kunnen navigeren.
* Maak UI states met CSS waar mogelijk.
 
### Hoe kun je dit testen?

Je kunt dit testen op je website door de Javascript in je browserinstellingen uit te zetten. 

### Bronnen 
[Wat is progressive enhancement?](https://accessify.cloud/nl/resources/blog/20230324-wat-is-progressive-enhancement-en-is-deze-theorie-nog-van-belang-in-2023/)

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