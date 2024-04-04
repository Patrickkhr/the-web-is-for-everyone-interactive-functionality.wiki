# Analyseren 🕵🏻

### HTML
<img width="1247" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/aa55bac7-251a-4d3a-8476-5f22e69009a8">

<img width="1112" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/690f3373-fef1-4a1c-b333-60f50e401686">

### CSS

<img width="1118" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/96883869-ec14-4f2d-84e8-c0d03a41d52c">

<img width="1120" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/b50db794-cbe1-418d-92af-6337cac9ee49">

# Bouwen ⚒

## Like interactie

Ik ben bezig geweest met het maken van een like interactie waarbij je een playlist kan toevoegen aan je favorieten. Als je een playlist liked word hij automatisch toegevoegd aan de sectie "liked playlists".
  
Voor het maken van de post maak ik eerst een object aan waarin de liked playlists worden opgeslagen. Daarna Haal ik de playlistId op en wordt de playlistID omgezet naar een nummer, met action haal ik de actie liken of niet liken op die door het formulier wordt gestuurd. Dan check ik of de playlist geliked is of niet, als de playlist geliked is wordt de status van de playlist true en word de playlist toegevoegd aan het "likes" object en daarna wordt de gebruiker terug gestuurd naar /lessons als de playlist is geliked of geunliked.

``` JS

// Maak een POST route voor het verwerken van like/unlike acties

let likes = {}

app.post('/:playlistId/like-or-unlike', function(request, response) {
    const playlistId = Number(request.params.playlistId);
    const action = request.body.action; // Retrieve the value of the 'actie' parameter from the form
  console.log(action, playlistId)
    // Implement the logic to handle liking or unliking the playlist
    if (action === 'liked') {
      // Handle 'like' action
      likes[playlistId] = true
  
    } else if (action === 'unliked') {
      likes[playlistId] = false
  
    } 
    response.redirect(303, '/lessons')
    })

```

Bij de like button maak ik gebruik van een if statement met de if statement check ik of de playlist geliked is, als de playlist geliked is dan word de liked button weergegeven als dat niet zo is dan word de unliked button weergegeven.

``` ejs

<form method="POST" action="/<%=playlistItem.id %>/like-or-unlike">
  <% if (!likes[playlistItem.id]) { %> 
    <button type="submit" name="action" value="liked">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <title>Like</title>
        <path d="M11.6536 7.15238C11.8471 7.33832 12.1529 7.33832 12.3464 7.15238C13.1829 6.34871 14.326 5.75 15.6 5.75C18.1489 5.75 20.25 
        7.64769 20.25 10.0298C20.25 11.7261 19.4577 13.1809 18.348 14.428C17.2397 15.6736 15.7972 16.7316 14.4588 17.6376L12.1401 
        19.207C12.0555 19.2643 11.9445 19.2643 11.8599 19.207L9.54125 17.6376C8.20278 16.7316 6.76035 15.6736 5.65201 14.428C4.54225 13.1809 
        3.75 11.7261 3.75 10.0298C3.75 7.64769 5.85106 5.75 8.4 5.75C9.67403 5.75 10.8171 6.34871 11.6536 7.15238Z" stroke="#C4C4C4" stroke- 
        linecap="round" stroke-linejoin="round"/>
      </svg>
    </button>
  <% } else { %>
    <button type="submit" name="action" value="unliked">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <title>Unlike</title>
        <path d="M8.4 5.25C5.61914 5.25 3.25 7.3293 3.25 10.0298C3.25 11.8927 4.12235 13.4612 5.27849 14.7604C6.43066 16.0552 
        7.91714 17.142 9.26097 18.0516L11.5796 19.6211C11.8335 19.793 12.1665 19.793 12.4204 19.6211L14.739 18.0516C16.0829 
        17.142 17.5693 16.0552 18.7215 14.7604C19.8777 13.4612 20.75 11.8927 20.75 10.0298C20.75 7.3293 18.3809 5.25 15.6 
        5.25C14.1665 5.25 12.9052 5.92214 12 6.79183C11.0948 5.92214 9.83347 5.25 8.4 5.25Z" fill="#F33232"/>
      </svg>
    </button>
  <% } %>
</form>

```

![image](https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/f29b3c03-c147-4cf9-bea9-0ed051032026)



## All stories 

Ook heb ik de pagina all stories toegevoegd waarbij je elke story kan zien en kan zoeken naar verschillende stories. Ook kan je filters toepassen op je zoekactie.
``` js

app.get('/all-stories', function(request, response) {
  Promise.all([
  fetchJson('https://fdnd-agency.directus.app/items/tm_story'),
  fetchJson('https://fdnd-agency.directus.app/items/tm_language')]).then(([storyData, languageData]) => {
    response.render('all-stories', {
      stories: storyData.data,
      language: languageData.data
    })
  });
})

```

Ook heb ik de stories toegevoegd als partial zodat ik het makkelijker kan toevoegen ook is mijn code hierdoor overzichtelijker en makkelijker te lezen.

``` ejs

<section>
  <%- include('./partials/stories') %>
</section>

```

![image](https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/9ff5621e-dc2e-4a6a-9b01-d74855915788)


# Integreren ✈️

Live zetten
Als ik de website live ga zetten gebruik ik Render en deze stappen door loop ik om de website live te zetten:

Op de Render website:
* Klik op new +;
* Kies Web Service;
* Build endeploy from vanuit je Git repository;
* Connect je repository;
* Volg de aangegeven stappen;
* Deploy je website en ga live;

# Testen ✅

![image](https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/c03ee50e-825c-423d-8876-b74b411b4eb1)
