# Analyse fase 3 🌀 
Maandag 11 Maart hebben we een een reactie van de opdrachtgever gekregen op de debriefing waar wat verbeter punten instonden en een aantal userstories, die ik gelijk op mijn [Project board](https://github.com/users/Jason2426/projects/4) heb gezet.

To do list : 
* Homepage styling voor mobiel en grotere schermen
* Detailpage styling voor mobiel en grotere schermen 
* route fixen redpers.nl/categorie/slug

# Bouw fase 2 🌀 

Het responsive maken van de homepage en detailpage (post), ik heb meerdere media queries moeten toevoegen voor een flexibele layout waar die van 1 column naar uiteindelijk meerdere columns veranderd. Zie hieronder de gebruikte CSS van de homepagina voor een iets groter scherm als mobiel.

``` css 

@media (min-width: 31.25em) {

    main {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
    }

    article {
        width: calc(50% - 5%);
        /* Adjusted width to accommodate margins and borders */
        margin: 1.25%;
        /* Reapply margin for larger screens */
        /* height: 100%; */
    }

    .article-img {
        height: 9em;
        /* Fixed height for image */
    }

    h2 {
        font-size: 1.25em;
    }

    p {
        font-size: .85em;

        &.author {
            font-weight: 700;
            font-family: Arial, Helvetica, sans-serif;
        }

        &.read-time {
            color: rgb(111, 111, 111);
        }
    }
}

```

### Test fase 2 🌀 

Tijdens het responsive maken van de pagina ben ik aan de hand van de browser inspector gaan bouwen en testen of het er gelijk mooi uitziet, zo niet probeer ik de CSS te veranderen in de inspector en pas als dat er dan goed uitziet pas ik het aan in de desbetreffende stylesheet. Dit is  een veel effectievere manier van bouwen want je hoeft niet de hele tijd je file te saven en te refreshen om het resultaat van een verandering te zien, tijdbesparend dus. 

# Bouw fase 3 🌀
Na het responsive maken van de homepagina ben ik de detailpage gaan stylen en responsive gaan maken ook weer aan de hand van de browser inspector.

<img width="1624" alt="Screenshot 2024-03-13 at 10 22 49" src="https://github.com/Jason2426/server-side-rendering-server-side-website/assets/143999883/5ddda73f-2d9e-4369-8ee2-9c4b5629f545">

### Test fase 3 🌀 
Na het stylen heb ik een Lighthouse test gedaan voor de homepage en de detailpage zie op de paginas hieronder de resultaten 

Testresultaten, Lighthouse van de homepagina en detailpagina voor deskstop en mobiel.

https://github.com/Jason2426/server-side-rendering-server-side-website/wiki/Testresultaten#lighthouse-test-resultaat-1-

# Integreer fase 1 🌀 
> Site live gezet met : [Cyclic](https://www.cyclic.sh/)

Live Link : https://embarrassed-lime-coral.cyclic.app/

# Sprintreview met de opdrachtgever 🍵 

Sprintreview 13-03 / 16:00

Iedereen presenteerde zijn gemaakte werk tijdens de sprintreview. 

Ik vertelde over mijn werk dat ik bijna geen nieuwe veranderingen in het design had gedaan maar wel de basis pagina's (voorpagina en detailpagina) volledig responsive had gemaakt met een paar eigen twists en tweaks in het design. Na het laten zien van mijn werk vroeg Anna hoe ik de site responsive had gemaakt en liet ik mijn CSS zien. Ze vertelde dat dit een goede manier was maar als tip gaf ze om te werken met  
[CSS Clamps](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) of dit eventueel te combineren met @media queries

Eventueel voor de aankomende POST opdracht : https://redpers.substack.com/ < nieuwsbrief.

Verder waren Anna en Lois positief over al ons werk en vertelde ze dat als het teveel werk zou zijn we dat hen kunnen laten weten.

# Reflectie project 🪞 

Over het algemeen ben ik tevreden met wat ik heb opgeleverd voor deze sprint, ik heb data uit een wordpress API kunnen halen wat iets volledigs nieuws was en ik heb een van de belangrijkste problemen van de opdrachtgevers geprobeerd op te pakken, namelijk dat de site nog niet goed functioneerde op mobiel. Daarnaast heb ik verschillende routes gemaakt aan de hand van WP JSON, wat erg leerzaam was. 

Ik had graag meer tijd willen besteden aan het ontwerpen en aanpassingen willen doen in het design (Figma) maar daar ben ik helaas nog niet aan toegekomen, op dit moment heb ik nu al een redelijke basis staan dus hier zou ik goed op verder kunnen bouwen in de aankomende sprints. 

### Samengevat : 

**Wat ging er goed?** 
De knelpunten en problemen van de opdrachtgever analyseren en daarvoor een bijpassende oplossing voor bedenken en realiseren. 

**Wat kon er beter?** Ik had graag meer ideeen en aanpassingen willen doen in het ontwerp maar daar ben ik helaas niet aan toegekomen omdat ik me wilde focussen op het grootste probleem, de functionaliteit van de site op mobiel. Ik heb nu een goede basis staan dus ik zou de aankomende sprints meer tijd kunnen besteden aan aanpassingen maken in het design. 