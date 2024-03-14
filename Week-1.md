Welkom bij deze testpagina, hier laat ik in chronologische wijze zien welke stappen van de DLC ik heb doorlopen in week 1. 🈹 🈯 

# Analyseerfase 1 🌀 
> Design Challenge : We willen graag dat de website goed te gebruiken is door alle gebruikers. De website werkt nog niet volledig responsive en is ook nog niet getest op toegankelijkheid. Daarnaast moeten er nog een aantal componenten en pagina's afgemaakt worden en er zijn wensen voor nieuwe features, zoals bijvoorbeeld een podcast player en een aantrekkelijkere weergave van foto reportages.


Tijdens briefing met de opdrachtgevers hebben we als team vragen gesteld om de debriefing te kunnen schrijven, bijvoorbeeld wat RedPers eigenlijk inhield en wat ze graag wilden bereiken met de website. Daarnaast hebben we ook gevraagd wat voor aanpassingen ze graag in het design nieuwe design wilden hebben en of ze eventueel al nieuwe ideeen hadden voor het design.

### Debriefing 📧 

[(de)briefing Red Pers.docx](https://github.com/Jason2426/server-side-rendering-server-side-website/files/14480828/de.briefing.Red.Pers.docx)

### TeamCanvas 👥 

[Team Canvas Bord](https://miro.com/app/board/uXjVNlArbXk=/)

## Sitemap Red Pers 
Gegenereerde sitemap van Redpers.nl met Octopus.do.
[RED PERS sitemap](https://octopus.do/uc7m3rwu7ws)

## Wireflow Red Pers 🎴 

Shanna heeft voor de squad van Red Pers een wireflow uitgewerkt in Figma zodat we precies weten welke info we uit de API moeten halen. Zie de link hieronder.
[WireFlow voor Red Pers in Figma](https://www.figma.com/file/wXSbOhgwZ1oXuIp8VtubhL/Wireflow-Red-Pers?type=design&node-id=0-1&mode=design&t=8DaKNsRp37Ay87E7-0)

## API met Wordpress 🤖 ℹ️ 

Voor dit project is er al een website gebouwd met Wordpress en Elementor. Er bestaat al een API voor dus moeten we hier data uit ophalen maar het is wel anders dan een zelfgemaakte API want ze gebruiken plugins vanuit wordpress zoals jetpack en yoast waardoor bepaalde elementen een andere naam hebben en de structuur ook anders is.

In de API staat ook de beschrijving/content van het artikel met nog HTML element tags die we er eigenlijk uit wilde halen maar wat misschien toch niet zo handig is aangezien elk artikel een verschillende structuur en styling heeft. Over de aanpak van dit probleem zal ik nog even moeten nadenken.

API urls : 

https://redpers.nl/wp-json/wp/v2/

https://redpers.nl/wp-json/wp/v2/posts
> Bevat alle artikelen en alle objecten per artikel

https://redpers.nl/wp-json/wp/v2/categories
> Bevat alle categorieeen van de site

***

# Ontwerp fase 1 🌀 

## Design veranderingen 🆕 

De visuele hierarchie kan vele malen beter vooral op mobiel, de schrijvers worden niet genoeg uitgelicht en dat moet uiteindelijk meer gebeuren in het redesign, De user experience moet verbeterd worden daaronder valt de toegankelijkheid en eerste impressie voor de gebruiker, Grote quotes mogen weggehaald worden op mobiel. De site is nog niet volledig responsive, ongeveer 80 procent van de gebruikers bezoeken de site op telefoon dus hier moet extra aandacht aan worden besteed.

Summed up : 
* Een betere visuele hierarchie
* De schrijvers moeten beter uitgelicht worden
* User experience verbeteren
* Grote quotes weghalen vooral op mobiel

## Schetsen 🧑‍🎨 

[Sitemap Schets ✏️ ](https://github.com/Jason2426/server-side-rendering-server-side-website/wiki/Ontwerpen#sitemap-schets)

[Idee / Breakdownschets 📝 📱 ](https://github.com/Jason2426/server-side-rendering-server-side-website/wiki/Ontwerpen#ideeschetsen--breakdownschetsen)


***

# Test fase 1 🌀 

Voordat ik aan de slag zou gaan met het bouwen en toepassen van styling wilde ik graag eerst even testen of het ophalen van data uit de API werkte. https://redpers.nl/wp-json/wp/v2/posts en https://redpers.nl/wp-json/wp/v2/categories. Dus heb ik geprobeerd de data op te halen en te console.loggen wat gelukt was. Het was dus gelukt om alle posts en categorieeen op een twee aparte paginas te laten zien maar een aantal objecten zoals de ID en de categorie waren erg hoge nummers op de pagina van alle posts. We willen graag dat de posts een string met de catergory naam hebben en niet nummers wat nu het geval is.

```js
// Fetch posts from the API
const postsUrl = `${apiUrl}/posts`;

app.get('/allPosts', function (request, response){
// Fetch posts concurrently
Promise.all([fetchJson(postsUrl)])
.then(([postsData]) => {
    // Render index.ejs and pass the fetched data as 'posts' variables
    response.render('allPosts', { posts: postsData });
    // To check fetched Data
    console.log(postsData)
})
.catch((error) => {
    // Handle error if fetching data fails
    console.error('Error fetching data:', error);
    response.status(500).send('Error fetching data!');
});
});
```

***

# Bouw fase 1 🌀 

Na het testen ben ik begonnen met het toevoegen van styling voor de home/voorpagina van de site. Ik ben zoals voorgaande projecten mobile first begonnen voor deze pagina. Allereerst heb ik alle HTML en EJS elementen op de juiste volgorde gezet zie [HTML/EJS voorpagina](https://github.com/Jason2426/server-side-rendering-server-side-website/wiki/Week-1#html--ejs-voorpagina), ook voor de detailpagina. Daarna ben ik aan de hand van de browser inspector styling gaan toevoegen totdat het er naar mijn wensen uitzag. 

### Analyseer fase 2 🌀 
Waar ik tijdens dit project op zal letten met het schrijven van HTML/CSS is het zo min mogelijk geven van vaste waardes aan HTML elementen zodat de site responsive blijft en ik hier uiteindelijk zo weinig mogelijk extra CSS hoef toe te voegen. Daarnaast let ik altijd op het inspringen van mijn HTML en het goed organiseren van mijn CSS, bijvoorbeeld aparte stylesheets of het gebruik van #regions zodat het goed leesbaar is ook voor andere. 

Verder wil ik de site ook zo toegankelijk mogelijk maken voor de eindgebruiker dus ik zal later nog verschillende tests gaan uitvoeren zoals de Lighthouse test en bijvoorbeeld of je door de site kan heen tabben. Ik zal ook weer gaan letten op de visuele hiërarchie en de vormgeving van de tekst.

## HTML / EJS voorpagina

``` html 

<%- include('./partials/head') %>

    <link rel="stylesheet" href="/styles/home.css">

    </head>

    <body>

        <%- include('./partials/navbar') %>

            <!-- Trending and latest articles -->

            <main>
                    <% posts.forEach(post=> { %>
                        <article class="">
                                <a href="/post/<%= post.slug %>">
                                        <img src="<%= post.jetpack_featured_media_url %>" class="article-img">
                                    <h2 class="article-title">
                                        <%= post.title.rendered %>
                                    </h2>
                                    <section class="article-info">
                                        <p class="author">
                                            <%= post.yoast_head_json.author %>
                                        </p>
                                        <p class="date">
                                            <%= post.date_gmt %>
                                        </p>
                                    </section>
                                </a>
                        </article>
                        <% }); %>
            </main>
    <%- include('./partials/foot') %>

```