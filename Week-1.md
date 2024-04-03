# Analyseren 🕵🏻

## Userstory
Het is de bedoeling om een website te maken waar de eindgebruikers in staat zijn om content van de methode af te kunnen spelen en die de onderzoekers in staat stelt om data te verzamelen om vanuit daar de progressie van de methode te kunnen analyseren. De gebruiker van TuMi Mundo wil dat het mogelijk is om hun kind tweetalig op te voeden doormiddel van de methodes af te spelen en de progressie te kunnen volgen van hun kind.

### Userstories Tumi Mundo
* Als gebruiker wil ik een story toevoegen aan een bestaande playlist.
* Als gebruiker wil ik een playlist toevoegen aan mijn favorietenl.
* Als gebruiker wil ik playlist kunnen aanmaken.
* Als gebruiker wil ik een instelling kunnen opslaan.

# Ontwerpen 🎨


<img width="1036" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/f1ba443e-496d-40e1-90e6-0e675a0db36d">

## Wireflow

<img width="825" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/a410d077-c42a-4a2b-a2cb-f6357cd708ea">

## UML Diagram & Button States

Een UML diagram is een manier om systemen en software te visualiseren met behulp van Unified Modeling Language (UML). Ik heb voor dit project meerdere UML-diagrammen gemaakt om een beter inzicht te krijgen over hoe het ik project kon gaan maken. Door het maken van deze diagrammen had ik een goed beeld over hoe ik de opdracht kon gaan maken en kon ik daardoor sneller aan de slag. Hierdoor liep ik tegen minder problemen aan en ben ik uiteindelijk tot een goed resultaat gekomen.

<img width="531" alt="image" src="https://github.com/Patrickkhr/server-side-rendering-server-side-website/assets/143999685/20d8ef2c-b1fe-470b-9b97-58def9c52be8">

<img width="903" alt="image" src="https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/7f0f6cb9-73d4-473b-83d9-7caee082111e">


# Bouwen ⚒

Ik heb de story slider deze week gemaakt nu ga ik verder met het maken van de like button en interactie, in het begin moest ik een opstart komen en was het vooral debuggen en opzoeken maar uiteindelijk is het me gelukt om de slider goed werkend te krijgen.

``` js

const prevButton = document.querySelector("#prevBtn");
const nextButton = document.querySelector("#nextBtn");
const carrousel = document.querySelector(".Carrousel");
const padding = 2 * parseFloat(getComputedStyle(carrousel).paddingInline); // Haal de padding op en zet het om het naar een nummer
const slideWidth = carrousel.offsetWidth - padding; // Pas de breedte van de slide aan om de padding mee te nemen

prevButton.addEventListener('click', function() {
    carrousel.scrollBy({
        left: -slideWidth, // Scroll terug met één slide breedte
        behavior: 'smooth'
    });
});

nextButton.addEventListener('click', function() {
    carrousel.scrollBy({
        left: slideWidth, // Scroll vooruit met één slide breedte
        behavior: 'smooth'
    });
});


```

``` css

main.lessons section:nth-of-type(3) ul {
  list-style-type: none;
  display: grid;
  grid-auto-flow: column;
  grid-template-rows: 1fr 1fr 1fr;
  gap: 0.5em;
  overflow-x: auto;
}

```

![image](https://github.com/Patrickkhr/the-web-is-for-everyone-interactive-functionality/assets/143999685/dc0b5f0a-5318-40e3-a670-ced45af3a237)

