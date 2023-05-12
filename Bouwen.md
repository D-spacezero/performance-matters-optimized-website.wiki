# Bouwen
Na het afronden van de ontwerpfase zijn we begonnen met het bouwen van onze website. We hebben als eerste Node geïnstalleerd en een package.Json file aangemaakt. Eerst zijn we begonnen met het nabouwen van het design zonder de API erbij te gebruiken. We begonnen met werken in branches, maar na een paar dagen hebben we al besloten om toch allebei in de main te gaan werken, omdat dat met z'n tweeën niet zo veel problemen opleverde en dat vinden wij eenvoudiger dan het werken met branches. Na een paar kleine probleempjes, lopen we met de spelers statistieken tegen het eerste grote probleem aan. De statistieken staan in een grid, maar willen niet op de goede plek terechtkomen. 
![image](https://github.com/D-spacezero/performance-matters-optimized-website/assets/112858394/30607d5b-6bfd-4e8b-b4fe-ce0bdcb127d6)

We hebben dit probleem opgelost. Het bleek dat er een verkeerde grid-area op de stats stond waardoor ze niet goed in de grid terechtkwamen: 
![image](https://github.com/D-spacezero/performance-matters-optimized-website/assets/112858394/c1cf59b6-e208-4ce4-95d9-3a9f079c8b57)

Nu staat de basis website, het design zonder toegevoegde functies. Nu zijn we bezig met het toevoegen van extra functies, zoals het ophalen van de namen uit de API. En omdat de spelers statistieken niet in de API staan gaan we die random laten genereren door middel van JavaScript. Nu hebben we weer een probleem met de opmaak van de lijsten op verschillende apparaten.

![image](https://github.com/D-spacezero/performance-matters-optimized-website/assets/112858394/f4156e53-7eb1-41d9-88f4-5395b134a09c)

Na het verwijderen van wat paddings en het toevoegen van `display: inline-block;` ziet het er weer goed uit. 
![image](https://github.com/D-spacezero/performance-matters-optimized-website/assets/112858394/88e98e30-a16b-416f-926f-e7cc386ef1bc)

