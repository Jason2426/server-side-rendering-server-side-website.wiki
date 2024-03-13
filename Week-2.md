# Analyse fase 3 🌀 
Maandag 11 Maart hebben we een een reactie van de opdrachtgever gekregen op de debriefing waar wat verbeter punten instonden en een aantal userstories, die ik gelijk op mijn [Project board](https://github.com/users/Jason2426/projects/4) heb gezet.

Wat ik nog moet doen list : 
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

# Integreren fase 1 🌀 

Live Link : https://embarrassed-lime-coral.cyclic.app/

Testresultaten, Lighthouse van de homepagina en detailpagina voor deskstop en mobiel.

https://github.com/Jason2426/server-side-rendering-server-side-website/wiki/Testresultaten#lighthouse-test-resultaat-1-

# Sprintreview met de opdrachtgever

Sprintreview 13-03 - 16:00

Allereerst liet iedereen zijn gemaakte werk zien, vele van ons hadden zich meer gefocust op het ophalen van data en minder op de styling/design wat de opdrachtgevers niet erg vonden. 

Ik vertelde over mijn werk dat ik bijna geen veranderingen in het design heb gedaan maar wel de basis pagina's (voorpagina en detailpagina) redelijk af had. Daarna vertelde ik dat de basis er dus al stond en ik hier makkelijk op verder zou kunnen werken in de aankomende sprints, door bijvoorbeeld meer aandacht en tijd besteden. Mijn site was redelijk responsive op een paar puntjes na niet, verder was de navigation bar niet helemaal af want ik heb meer tijd besteed aan de layout van de artikelen en de responsiveness. 

Anna gaf ons als tip voor het responsive maken van de site dat [CSS Clamps](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) een goede manier is en dit ook goed combineerbaar is met het gebruik van media queries. 

Eventueel voor de aankomende post opdracht : https://redpers.substack.com/ < nieuwsbrief.

Verder waren Anna en Lois positief over al ons werk en vertelde ze dat als het teveel werk zou zijn we dat hen kunnen laten weten.


