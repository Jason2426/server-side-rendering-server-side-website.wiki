# Analyse fase 3 🌀 
Maandag 11 Maart hebben we een een reactie van de opdrachtgever gekregen op de debriefing waar wat verbeter punten instonden en een aantal userstories, die ik gelijk op mijn [Project board](https://github.com/users/Jason2426/projects/4) heb gezet.

Wat ik nog moet doen list : 
* Homepage styling voor mobiel en grotere schermen
* Detailpage styling voor mobiel en grotere schermen 
* route fixen redpers.nl/categorie/slug

# Bouw fase 2 🌀 

Begin responsive maken van de homepage, ik heb meerdere media queries moeten toevoegen voor een flexibele layout waar die van 1 column naar uiteindelijk meerdere columns veranderd. Zie hieronder de gebruikte CSS voor een iets groter scherm als mobiel.

### Test fase 2 🌀 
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

