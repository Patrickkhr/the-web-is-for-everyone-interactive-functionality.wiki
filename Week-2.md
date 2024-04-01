# Analyseren 🕵🏻

## HTML
<img width="1247" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/aa55bac7-251a-4d3a-8476-5f22e69009a8">

<img width="1112" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/690f3373-fef1-4a1c-b333-60f50e401686">

## CSS

<img width="1118" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/96883869-ec14-4f2d-84e8-c0d03a41d52c">

<img width="1120" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/b50db794-cbe1-418d-92af-6337cac9ee49">

# Bouwen ⚒

Ik ben bezig geweest met het maken van een like interactie waarbij je een playlist kan liken. Als je een playlist liked word hij automatisch toegevoegd aan de playlist "liked playlists".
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
![image](https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/9ff5621e-dc2e-4a6a-9b01-d74855915788)


# Integreren ✈️

# Testen ✅