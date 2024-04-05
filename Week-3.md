# Bouwen ⚒

Tijdens het bouwen van de story carrousel heb ik de progressive enchancement strategie toegepast.  
Progressive Enhancement is een (coding) strategie waarmee ik er voor kan zorgen dat de website/carrousel het altijd doet.

Eerst heb ik de HTML gemaakt met de HTML zorg ik ervoor dat de stories altijd worden weergegeven op website. Met de CSS zorg ik met overflow hidden op de sectie en met overflow auto op de carrousel de gebruiker altijd kan swipen tussen de slides als er geen JS gebruikt kan worden.
Met de Javascript zorg ik ervoor dat de gebruiker gebruik kan maken van de knoppen om de volgende slide te bekijken dit maakt het makkelijker voor de gebruiker om de stories te bekijken.

``` ejs

 <div>
  <% if (stories && stories.length > 0) { %>
    <ul>
      <% stories.forEach(story => { %>
        <li>
          <a>
            <% if (story.image) { %>
            <img src="https://fdnd-agency.directus.app/assets/<%= story.image %>" width="60" height="64"
            onerror="this.onerror=null;this.src='Placeholder-1.png';" alt="story">
            <% } %>

            <img src="https://fdnd-agency.directus.app/assets/<%= language.flag %>" width="22" height="16"
            onerror="this.onerror=null;this.src='Placeholder-2.png';" alt="language flag">

            <div class="story-text">
              <h4><%= story.title %></h4>
              <p><%= story.summary %></p>

              <span class="sub-buttons">

                <div>
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#3A54DE"/>
                    <rect width="16.8" height="16.8" transform="translate(3.59961 3.6001)" fill="#3A54DE"/>
                    <path d="M17.0874 13.0614C17.7817 12.5242 17.7817 11.476 17.0874 10.9387C14.9891 9.31514 12.6461 8.03543 10.146 7.14749L9.68929 6.98528C8.8155 6.67494 7.89254 7.26613 7.77425 8.16812C7.44374 10.6883 7.44374 13.3119 7.77425 15.832C7.89254 16.734 8.8155 17.3252 9.68929 17.0148L10.146 16.8526C12.6461 15.9647 14.9891 14.685 17.0874 13.0614Z" fill="white"/>
                  </svg>  
                  <p>3 min. 5sec</p>
                </div>

                <div>
                  <button aria-label="download story">
                    <svg width="18" height="18" viewBox="0 0 18 18" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10.6875 11.1094H12.6914C14.1416 11.1094 15.3281 10.5501 15.3281 9.11602C15.3281 7.6819 13.9307 7.17882 12.7969 7.12266C12.5625 4.87986 10.9248 3.51562 9 3.51562C7.18066 3.51562 6.00891 4.72298 5.625 5.92031C4.04297 6.07061 2.67188 6.86637 2.67188 8.51484C2.67188 10.1633 4.0957 11.1094 5.83594 11.1094H7.3125" stroke="#B0B0B0" stroke-width="0.84375" stroke-linecap="round" stroke-linejoin="round"/>
                      <path d="M7.3125 12.7994L9 14.4843L10.6875 12.7994" stroke="#B0B0B0" stroke-width="0.84375" stroke-linecap="round" stroke-linejoin="round"/>
                      <path d="M9 8.15625V14.0633" stroke="#B0B0B0" stroke-width="0.84375" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>                            
                  </button>

                  <button aria-label="add to playlist">
                    <svg width="12" height="12" viewBox="0 0 12 12" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="5.5" stroke="#B0B0B0"/>
                      <rect x="6.42871" y="3" width="6" height="0.857143" rx="0.428571" transform="rotate(90 6.42871 3)" fill="#B0B0B0"/>
                      <rect x="3" y="5.57141" width="6" height="0.857143" rx="0.428571" fill="#B0B0B0"/>
                    </svg>
                  </button>
                </div>
              </span>
            </div>
          </a>
        </li>
      <% }) %>
    </ul>
  <% } else { %>
    <p>No stories available.</p>
  <% } %>
</div>

```

``` css

main.lessons section:nth-of-type(3) div:last-of-type {
  overflow: auto;
  scroll-snap-type: x mandatory;
}

main.lessons section:nth-of-type(3) ul {
  list-style-type: none;
  display: grid;
  grid-auto-flow: column;
  grid-template-rows: 1fr 1fr 1fr;
  gap: 0.5em;
  overflow-x: auto;
}

```

<img width="391" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/25f8785e-6ba4-4c66-9a98-ec3a20453732">


# Integreren ✈️

Live zetten
Ik heb mijn website live gezet met behulp van render:

Op de Render website:
* Klik op new +;
* Kies Web Service;
* Build endeploy from vanuit je Git repository;
* Connect je repository;
* Volg de aangegeven stappen;
* Deploy je website en ga live;

# Testen ✅

 ## Usertest
 ### 1. Taken om te testen
 * Je zoekt naar nieuwe playlists.
 * Je wilt een playlist toevoegen je favorieten.
 * Je wilt de alle playlists bekijken.
 * Je wilt het volgende hoofdstuk bekijken.


 ### 2. Taken in scenario’s : 
 Je hebt heb het eerste hoofdstuk afgerond en bent benieuwd naar het volgende hoofdstuk.  
 Je bent benieuwd naar meer stories en wilt ze allemaal bekijken.  
 Je hebt een nieuwe playlist gevonden en wilt deze toevoegen aan je favorieten.  
 

 ### 3. Proef testen van de scenario’s.
 Ik heb mijn scenario’s laten lezen door medestudenten en kreeg als feedback dat de scenario’s duidelijk waren.

 ### 4. Testen met gebruikers.
Tijdens het testen was het voor de gebruiker duidelijk dat hij nu bij het hoofdstuk "listening" was en dat hij kon swipen naar het volgende hoofdstuk omdat het volgende hoofdstuk al een stukje zichtbaar was. Ook was het duidelijk voor de gebruiker om alle stories te bekijken, ik kreeg wel als feedback dat de tekst knop wel aan de kleine kant was. 
De gebruiker had geen moeite met een playlist toevoegen aan zijn favorieten en vond het erg duidelijk.

## Browsers & Devices testen

Op welke browsers/devices heb ik getest?  
Ik heb getest op een samsung telefoon, iphone, ipod, op oudere web browsers en op chrome en safari.

Welke verschillen heb ik ontdekt?   
Ik heb gemerkt dat op oudere browsers het slechter werkt omdat minder dingen worden ondersteunt. Bij de stories slider/carrousel werken de knoppen niet omdat de javascript niet werkt en kan je dan alleen tussen slides swipen. Voorderest was alles wel nog bruikbaar omdat ik het goed in de 3 lagen had gebouwd.

 ## HTML Validator

![image](https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/b9f3767c-1ee8-4e60-a226-692b04210787)

## Zelftest lerend vermogen

1. Ik kan uitleggen wat Node.js is en waarvoor het gebruikt wordt. 2pt.

2. Ik weet wat het doel van package.json is en heb hier aanpassingen ingemaakt. 2pt.

3. Ik heb met npm packages geïnstalleerd en gebruikt in het bestand server.js. 2pt.

4. Ik kan met commando’s in de terminal een Node.js project stoppen en starten. 2pt.

5. Ik weet waarom ik mijn Node.js project regelmatig moet herstarten en kan dit uitleggen. 2pt

6. Ik heb een strategie voor debuggen inNode.js. 1pt

7. Ik kan uitleggen wat Express.js doet en waarom het nodig is om met Node.js een website te bouwen. 1pt.

8. Ik weet wat routes zijn en kan zelf een nieuwe route aanmaken. 1pt.

9. Ik weet wat request en response argumenten zijn in een functie voor het laden van data 1pt.

10. Ik heb gebruik gemaakt van een request parameter om specifieke data te laden. 2pt.

11. Ik kan uitleggen waarom de instelling express.urlencoded toegevoegd moet worden in het server.js file. 2pt.

12. Ik kan uitleggen wat EJS doet en waarom het nodig is om met Express.js een website te maken. 1pt.

13. Ik weet hoe ik data naar EJS verstuur om dit te gebruiken bij het renderen van een pagina. 1pt.

14. Ik heb een nieuwe route gemaakt en nieuwe data meegegeven aan een EJS file. 2pt.

15. Ik weet waar een foreach loop voor gebruikt wordt en pas het toe in een EJS file om HTML te renderen. 2pt.

16. Ik kan in EJS een controle maken waarmee de avatar niet getoond wordt als deze niet in [whois.fdnd.nl](http://whois.fdnd.nl/) is ingevuld. 2pt.

17. Ik heb een strategie voor debuggen in EJS. 1pt.

18. Ik kan data fetchen uit een REST API. 2pt.

19. Ik snap het verschil tussen HTTP_REQUESTS van het type GET, POST en PATCH. 1pt.

20. Ik kan data uit een REST API filteren of sorteren. 1pt.

21. Ik weet wat .then doet in de functie voor het laden van data. 1pt.

22. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON. 2pt.

23. Ik kan met een formulier data naar de server POST-en en gebruiken bij het renderen van een pagina. 1pt.

24. Ik kan formulier data die is ge-POST opslaan in een array op de server en gebruiken bij het renderen van een pagina. 1pt.

25. Ik kan formulier data die is ge-POST door middle van een PATCH HTTP_REQUEST opslaan in de REST API. 1pt.

37/50 pts.


