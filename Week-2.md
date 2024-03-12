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

# Ontwerp fase 2 🌀 

# Integreren fase 1 🌀 

