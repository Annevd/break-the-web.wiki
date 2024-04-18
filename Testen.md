## Performance test [Hema](https://www.hema.nl/)

Ik heb ervoor gekozen om de website van Hema te testen. Hier is namelijk veel content aanwezig, net zoals afbeeldingen, formulieren en andere interacties.

**Dit zijn de resultaten van de performance audit via lighthouse:**

<img height= 500 src="https://github.com/Annevd/break-the-web/assets/144004647/7299c8e2-d836-4fb2-9eb9-3dcc114e9b1b">
<img height= 500 src="https://github.com/Annevd/break-the-web/assets/144004647/229f5673-1914-40a0-816f-20a89e10ea44">

- **First Contentful Paint (FCP)** is het moment waarop de eerste tekst of afbeelding zichtbaar wordt op een website. 

- **Largest Contentful Paint (LCP)** is het moment waarop de grootste tekst of afbeelding op een website zichtbaar wordt. 

- **Total Blocking Time (TBT)** is de som van alle tijd tussen het moment van de First Contentful Paint (FCP) en het moment waarop de website volledig interactief is. De 410 milliseconden betekenen dat er in totaal 410 ms was waarin de website niet zo soepel reageerde als zou moeten tussen het moment dat de eerste inhoud zichtbaar werd (First Contentful Paint) en het moment waarop de website volledig interactief werd.

- **Cumulative Layout Shift (CLS)** meet hoeveel de zichtbare elementen op een website bewegen terwijl je aan het scrollen bent.

- **Speed Index** geeft aan hoe snel de inhoud van een pagina zichtbaar wordt voor de gebruiker. 

### Oplossingen

Zoals te zien uit de resultaten scoort Hema goed op de First Contentful Paint, Largest Contentful Paint en de Cumulative Layout Shift.
Bij Total Blocking Time en Speed Index is er nog ruimte voor verbetering.

**Om de Total Blocking Time te verbeteren kan je deze punten overwegen:**

- **Minimize main-thread work:** Verminder de tijd die de browser besteedt aan het verwerken van JavaScript (JS), zoals het analyseren, compileren en uitvoeren. Dit kun je doen door kleinere JS-bestanden te gebruiken, waardoor de website sneller kan laden.
- **Avoid an excessive DOM size:** Een grote DOM kan leiden tot meer geheugengebruik, langere berekeningen van styles en lay-outaanpassingen. Dit kan de prestaties van de website negatief beïnvloeden. 

**Om de Speed Index te verbeteren kan je deze punten overwegen:**

- **Optimaliseer je JS en CSS**
- **Optimaliseer afbeeldingen**
- **Minimaliseer HTTP-verzoeken**

## Ad/Contentblocker test

Aan de hand van een simpel stappenplan heb ik de website van Hema getest:

### 1. **Download een adblocker** 

Download een adblocker naar keuze en ga naar je website.

### 2. Controleer advertenties en content

Kijk of er advertenties of andere content zijn die normaal gesproken door adblockers worden geblokkeerd. Let op ontbrekende advertenties, banners, pop-ups of andere elementen die mogelijk niet worden weergegeven.

Ik heb eerst de website van Hema bezocht _**zonder**_ een adblocker. Als eerste kreeg ik een popup over het gebruik van cookies:

<img height= 400 src="https://github.com/Annevd/break-the-web/assets/144004647/1a99293a-21f4-47c3-a92e-e07d76adaf27">

Tot slot kreeg ik nog een laatste popup met daarin een formulier. Dit werkte ook zoals het hoort:

<img height= 300 src="https://github.com/Annevd/break-the-web/assets/144004647/fb627c4e-5339-4689-84a3-18b6702e4b7a">

Het ziet ernaar uit dat er verder niks ontbreekt.

Vervolgens heb ik hetzelfde getest maar nu _**met**_ adblocker.
_Ik heb ondervonden dat de adblocker inderdaad popups zoals de cookies en nieuwsbrief blokkeerde._
Verder ontbrak er niks en werd alles laten zien zoals het hoort.

### 3. Controleer functionaliteit

Test de functionaliteit van de website, zoals interactieve elementen, formulieren, video's en andere ingebouwde functies.

_Alle formulieren werken met én zonder adblocker zonder problemen._ Ook interactieve elementen zoals de online folder werken goed.

### 4. Meet de laadtijd van de website

Meet de laadtijd van de website met en zonder de ad- en content blockers ingeschakeld. Met bijvoorbeeld Pagespeed Insights.

Ik heb de prestaties van hema.nl getest met én zonder een adblocker.

**1. Zonder adblocker / 2. met adblocker**

<img height= 300 src="https://github.com/Annevd/break-the-web/assets/144004647/c7cf0b80-8220-4968-aa8b-ed87555a9d04">
<img height= 300 src="https://github.com/Annevd/break-the-web/assets/144004647/d57a638b-695b-4e9e-a4fa-0d73eac20e4a">

Zoals te zien is uit de Pagespeed Insights test is de website inderdaad trager _**met**_ een adblocker. Met name de blocking speed duurt een stuk langer dan zonder de adblocker.

### Oplossingen

In dit geval levert de adblocker niet per se grote problemen op voor de gebruiker. Het verschil van de snelheid ziet in de milisecondes dus de gebruiker zal daar weinig van merken. Aangezien alles zoals formulieren, afbeeldingen en interacties het goed doen, loop de gebruiker alleen een paar popups mis. De vraag is of deze veel toegevoegde waarde hebben voor de gebruiker experience.

Om er toch voor te zorgen dat je alle popups wel te zien krijgt kan je de adblocker voorlopig gewoon uitschakelen.

Als developer zou je kunnen overwegen een melding te maken waarin iets staat als "Schakel uw adblocker uit voor de beste ervaring!".

## Javascript test

Om deze test uit te voeren ben ik begonnen met Javascript uit te zetten op de website van Hema.
Mijn bevindingen zijn als volgt:

### Carrousels

Op de homepage van Hema bevinden zich een aantal carrousels. _**Met**_ Javascript verschijnen bij allemaal pijltjes om naar links en naar rechts te bewegen zodra je hovert over de carrousel.

<img width= 900 src="https://github.com/Annevd/break-the-web/assets/144004647/f2c899f5-b991-4f9e-b452-a2957426b5cf">
<img width= 900 src="https://github.com/Annevd/break-the-web/assets/144004647/0c3f0905-9010-4f7f-bb5e-2f2304798dd9">

_**Zonder**_ Javascript daarentegen werken deze helemaal niet meer. Zodra je over de carrousels hovert verschijnt wel het eerst volgende item, maar er is geen mogelijkheid om er door heen te scrollen of swipen. De pijltjes verschijnen ook niet. Ook is er onder de navigatie een element te zien die er normaal niet staat.

<img width= 900 src="https://github.com/Annevd/break-the-web/assets/144004647/13828945-1d1e-45a6-a964-0365df72aa84">

### Menu

Ook het menu werkt zonder Javascript helemaal **niet**.
De navigatie krijgt een apart hover effect als je het probeert te openen maar er gebeurd verder niks.

![image](https://github.com/Annevd/break-the-web/assets/144004647/a31cc366-90fd-4185-872e-e0421e651165)

### Formulieren

Het eerste formulier dat ik getest heb is het invullen van je postcode om dichtbij zijnde Hema winkels te vinden. Dit werkt ook zonder javascript goed.

<img height= 220 src="https://github.com/Annevd/break-the-web/assets/144004647/ace5c1b5-56ff-4362-aefb-6d8d134c9713">
<img width= 300 src="https://github.com/Annevd/break-the-web/assets/144004647/8f29679b-4b35-4f05-b380-657e42f96e7d">

Vervolgens heb ik het aanmeldformulier voor de klantenpas getest, eerst _**met**_ Javascript. Zoals je kan zien werkt dit goed, en heeft het duidelijke UI states zoals wanneer je email klopt of wanneer je nog niet iets heb ingevuld wat wel moet.

<img width= 400 src="https://github.com/Annevd/break-the-web/assets/144004647/5f665aac-9f63-4dad-9190-c64f09ab165a">

Tot slot heb ik dit zelfde formulier getest _**zonder**_ Javascript. Zoals je kan zien zijn alle UI states volledig weg. Het verzenden van het formulier werkt overigens nog wel.

<img width= 400 src="https://github.com/Annevd/break-the-web/assets/144004647/b11f66dc-2149-462d-b96d-b1acee8d2253">

### Oplossingen

Bij de carrousels kan je gebruik maken van een overflow: auto/scroll met scroll-snap zodat je zonder javascript nog steeds door de items kunt scrollen/swipen.

Om er voor te zorgen dat je menu nog werkt als Javascript uitstaat kan je gebruik maken van Progressive Enhancement. Zorg er eerst voor dat je menu werkt met semantische HTML en CSS, en voeg daarna Javascript to om de USer Experience en functionaliteit te verbeteren.

UI states voor de forms zijn volledig met CSS te maken, je hebt daar niet per se Javascript voor nodig.
Je kan gebruik maken van pseudo-classes zoals bijvoorbeeld `:invalid` of `:disabled`.

## Conclusie

De website van Hema zit redelijk goed in elkaar. Er valt nog veel te verbeteren bij de **Total Blocking Time**. Zorg er bijvoorbeeld voor dat je Javascript bestanden zo klein mogelijk zijn, zodat de website ze sneller kan laden. Ook is het good practice om een hele grote DOM size zo veel mogelijk te beperken. Optimaliseer je code! Om de **Speed index** te verbeteren moet je ervoor zorgen dat je je afbeeldingen optimaliseert en alle onnodige code verwijdert.

Met ad/contentblockers werkt de website van HEMA goed. De snelheid is iets minder snel maar daar zal je als gebruiker niet veel van merken. Ook mis je als gebruiker popups voor cookies, of bijvoorbeeld korting bij het aanmelden van de nieuwsbrief. Dit beïnvloed daarentegen _niet_ de experience van de gebruiker.

Op het gebied van functionaliteit zonder Javascript is er ook nog ruimte voor verbetering. Je kan niet door het menu heen tabben of klikken, je kan niet door de carrousels in, UI states vallen weg en eigenlijk alles wat je nodig hebt voor een degelijker USer Experience valt weg. Voor de carrousels zijn makkelijke oplossingen beschikbaar met CSS zoals het gebruiken van een `overflow: scroll;` en in de CSS kan je misschien zelfs gebruik maken van een `:target` om het menu te kunnen openen als Javascript niet wordt ondersteund. Ook kan je UI states bijna volledig met CSS maken.

Over het algemeen is de website van HEMA goed bruikbaar, de performance en het gebruik van adblockers heeft amper invloed op de User Experience. Mocht je de site willen bezoeken zonder Javascript, dan kan je misschien beter naar een andere webshop gaan.