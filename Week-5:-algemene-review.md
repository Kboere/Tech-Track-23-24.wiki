# Week 5: algemene review van de week

Dit is de laatste volledige week dat we aan het project kunnen werken. kreeg hierdoor wel een beetje stress, maar zag dat ik wel al hele goede stappen heb gemaakt en ging daardoor goed de week in. Ik ben bezig geweest met het netter maken van code, een beetje stijling en het begrijpbaarder maken van m’n code. Ook heb ik denk ik de laatste slide af, wellicht maak ik nog een eind slide maar dat ligt aan de tijd die ik nog heb. Ook wil ik nog wat functies uitbreiden.

Maandag kregen we een lesje in geo. Hierbij kregen we verschillende voorbeelden zoals het gebruik van Leaflet, Google Maps and D3 zelf. Gelukkig gebruikte ik al D3 dus snapte ik wel al veel. Wel dacht ik datals ik nog meer tijde heb het wel de moeite wward vind om naar leaflet te gaan kijken 

Woensdag kregen we een lesje waarin we “datums” als object behandelde. Ik heb dus nooit geweten dat we tellen van 1 januari 1970! Hieronder zie je een stukje code die we gingen testen en daaruit blijkt dus dat er in milliseconde wordt geteld. Heel interresant maar voor mijn project had ik dit gelukkig niet nodig

``` html
Date.now();

const today = new Date();
today.toString();

const tomorrow = new Date("2023-11-21");
tomorrow.toString();

const aDate = new Date(2023, 11, 22);
aDate.toString();

tomorrow.getTime() - today.getTime();
```

Vrijdag hadden we een gastles college van daniël Staal, hiervoor heb ik een apart pagina met uitleg over wat ik heb geleerd.

Al met al ging de week echt heel snel, maar ben blij met de progressie die ik heb gemaakt.
Hieronder nog wat dingen die ik zou willen onderzoeken of beter begrijpen:

- gebruik van leaflet in projecten
- geojson als route gebruiken on scroll, zoals daniël had
- Sorteren/filteren tussen data