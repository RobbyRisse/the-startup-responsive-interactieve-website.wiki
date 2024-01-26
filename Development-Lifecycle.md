# Analyseren: 
## Client briefing/debriefing

**Achtergrond**

Backbase is gestart in 2003, heeft wereldwijd meer dan 2300 werknemers met 70 verschillende nationaliteiten. De hoofdkantoren bevinden zich in Amsterdam en Atlanta. Backbase is gespecialiseerd in digitale bankoplossingen en ervaringsplatforms voor financiële instellingen. Het platform omvat functies zoals online bankieren, mobiel bankieren en klantportalen. Backbase werkt samen met internationale banken zoals HSBS, RAIFFEISEN, Deutsche Bank en Rabobank.

**Opdracht**

Maak een eenvoudig overzicht van alle accelerators (opslagplaatsen op GitHub) die Backbase heeft. Het doel is om bedrijven of gebruikers in staat te stellen gemakkelijk naar accelerators te zoeken. Volg het ontwerp, maar voel je vrij om het te verbeteren.

**Aanleiding**

Backbase wil een bijgewerkt overzicht van alle beschikbare accelerators op hun officiële website tonen. Dit komt voort uit de noodzaak om verouderde bestanden op GitHub aan te pakken die niet langer in gebruik zijn.

**Doel**

Door een actueel overzicht te bieden, wil Backbase duidelijkheid en toegankelijkheid bieden, zodat gebruikers gemakkelijk relevante accelerators kunnen vinden.

**Oplevering**

Ontwikkel en lever een accelerator portal zoals beschreven in het ontwerp. Indien nodig, verbeter aspecten van het ontwerp.

**Gebruikers**

De Accelerator Portal is bedoeld voor bedrijven en individuen die geïnteresseerd zijn in meer informatie of voorbeelden van de apps en diensten die Backbase aanbiedt.

De opdracht is om een eenvoudig overzicht te maken van alle accelerators die Backbase heeft. Het doel van dit overzicht is om bedrijven of individuele gebruikers in staat te stellen gemakkelijk naar accelerators te zoeken. Dit overzicht moet worden geïntegreerd in de officiële website van Backbase en dient als een bijgewerkte vervanging voor verouderde bestanden op GitHub die niet langer in gebruik zijn. De uiteindelijke oplevering moet een Accelerator Portal zijn, volgens het beschreven ontwerp, en indien nodig moeten aspecten van het ontwerp worden verbeterd.

# Designen: 
Bij mijn design moet ik vooral denken aan mobile first.
het gaat hier om dat het design makkelijk te gebruiken is op een klein scherm zoals tablet of smartphone.
## Wireflow + Breakdown schetsen:
### Breakdown Mobile first:
![Breakdown Schets Sprint 6 mobile](https://github.com/RobbyRisse/the-startup-responsive-interactieve-website/assets/73262434/37e3fac7-3d4f-4f95-9f4a-3d73f32204fd)
### Wireflow: 
![image_67189249](https://github.com/RobbyRisse/the-startup-responsive-interactieve-website/assets/73262434/04a7a881-1031-4c29-9992-a15681b00706)
### Breakdown: 
![image_67108865](https://github.com/RobbyRisse/the-startup-responsive-interactieve-website/assets/73262434/150bc929-2aaa-46cc-b890-b96093ed22c1)
### De perfecte wiki
Wij moesten als groep een perfecte wiki designen in ons design kwamen we tot de conclusie dat het goed zou zijn om een project per week bij te houden met in die weken de development lifecycle per week ipv van alles los in de DLC. 
dit is het design:
![image_67128577](https://github.com/RobbyRisse/the-startup-responsive-interactieve-website/assets/73262434/07ac0400-faa4-4d8f-bf09-89ffea5503ec)

# Bouwen
Netjes en schone HTML is belangrijk voor de website. Het maakt mijn code leesbaar. Het helpt zoekmachines de inhoud te begrijpen, waardoor de website beter wordt gevonden oftwel SEO's. Schone code zorgt voor snellere laadtijden en een positieve gebruikerservaring. Het maakt ook responsief ontwerp makkelijker en verbetert de bruikbaarheid voor mensen met beperkingen. Daarom vind ik het van belang dat mijn HTML aan deze criteria voldoet.

## Mobile First
In mijn CSS-code heb ik media queries toegepast om de stijl aan te passen op verschillende schermgroottes, met een focus op schermen met een maximale breedte van 767 pixels. 

 `.nav>.nav-btn {`
        `display: inline-block;`
        `position: absolute;`
        `right: 0px;`
        `top: 50%;`
        `transform: translate(0, -50%);`
    `}`

    
    `.nav>.nav-btn>label>span {`
        `display: block;`
        `width: 25px;`
        `height: 3px;`
        `margin-bottom: 5px;`
        `background-color: #2660ff;`
        `border-radius: 10px;`
    `}`

    `.nav>.header-right .navigation {`
        `position: absolute;`
        `display: block;`
        `width: 100%;`
        `background-color: #f3f7fa;`
        `height: 0px;`
        `overflow-y: hidden;`
        `top: 46px;`
        `padding: 0;`
        `left: 0px;`

hier een voorbeeld van hoe ik Media queries heb toegevoegd om een drop down menu te maken van de header-links zodra het scherm kleiner wordt dan 767 pixels.

## Interactie

De interactie die ik heb gemaakt is een drop-down menu dat pas zichtbaar wordt wanneer het scherm kleiner wordt dan 767 pixels.
`<div class="nav-btn">
                    <label for="nav-check">
                        <span></span>
                        <span></span>
                        <span></span>
                    </label>
                </div>`
het begon met deze HTML, zoals hier te zien is heb ik 3 <span>'s gebruikt en die gestyled in style.css vervolgens de bovenstaande media queries toegevoegd om er een responsive drop down menu van te maken.

`
  Kortom, deze media query past de opmaak van mijn pagina aan om deze beter leesbaar en bruikbaar te maken op kleinere schermen, zoals die vaak voorkomen op telefoons en tablets.








# Integreren
Ik heb de website online gezet via github pages. 
# Testen
## Issues
Viktor heeft een issue bij mij geopend over de Javascript code in mijn HTML: 
  `<button onclick="myFunction()" class="dropbtn">Sort By</button>
            <div id="myDropdown" class="dropdown-content">`
Deze issue heb ik gesloten, ik had deze JS niet nodig dus het is verwijderd.

Viktor had ook een issue aangemaakt over mijn live link, de website stond nog niet online
Ook dit heb ik aangepast en de website online gezet en de issue gesloten. 

Riley had een issue geopend over inline coding,
dit heb ik ook aangepast en de issue gesloten.




