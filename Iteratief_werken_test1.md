> Welkom bij deze testpagina, hier laat ik in chronologische wijze zien welke stappen van de DLC ik heb doorlopen in week 1.

# Analyseer fase 1 🌀 

De briefing : We willen graag dat de website goed te gebruiken is door alle gebruikers dus toegankelijk en responsive. De website werkt nog niet volledig responsive en is ook nog niet getest op toegankelijkheid. Daarnaast moeten er nog een aantal componenten en pagina's afgemaakt worden en er zijn wensen voor nieuwe features, zoals bijvoorbeeld een podcast player en een aantrekkelijkere weergave van foto reportages.

### Debriefing
[(de)briefing Red Pers.docx](https://github.com/Jason2426/server-side-rendering-server-side-website/files/14480828/de.briefing.Red.Pers.docx)

### TeamCanvas

[Team Canvas Bord](https://miro.com/app/board/uXjVNlArbXk=/)

# Ontwerp fase 1 🌀 

### Ideeschetsen / breakdownschetsen one col layout

### Sitemap schets

# Test fase 1 🌀 

Testen ophalen data vannuit : https://redpers.nl/wp-json/wp/v2/posts en https://redpers.nl/wp-json/wp/v2/categories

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

```js 
const categoriesURL = `${apiUrl}/categories`;

app.get('/categories', function (request, response){
    // Fetch posts concurrently
    Promise.all([fetchJson(categoriesURL)])
    .then(([categoryData]) => {
        // Render index.ejs and pass the fetched data as 'posts' variables
        response.render('categories', { categories: categoryData });
        //Check fetch data
        console.log(categoryData)
    })
    .catch((error) => {
        // Handle error if fetching data fails
        console.error('Error fetching data:', error);
        response.status(500).send('Error fetching data!');
    });
});

```
# Bouw fase 1 🌀 