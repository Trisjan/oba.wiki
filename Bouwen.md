## Atomic design
``` svelte
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
export { default as LinkButton } from './atoms/linkButton.svelte';
export { default as Button } from './atoms/button.svelte';

// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
export { default as Search } from './molecules/search.svelte';
export { default as Card } from './molecules/card.svelte';
export { default as ReservationCard } from './molecules/reservationCard.svelte';
export { default as Table } from './molecules/table.svelte';
export { default as Nav } from './molecules/nav.svelte';
export { default as Footer } from './molecules/footer.svelte';

// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
export { default as SmallCarrousel } from './organisms/smallCarrousel.svelte';

// Hier export je alle assets ---------------------------------------------------------------------------------------------------------------
// Hier export je alle assets ---------------------------------------------------------------------------------------------------------------
// Hier export je alle assets ---------------------------------------------------------------------------------------------------------------
export { default as Logo } from './assets/oba-logo.webp';
export { default as Searchsvg } from './assets/search.svg';
```
We hebben gebruik gemaakt van de atomic design om zo componenten te kunnen gebruiken in onze website. Door de atomic design te gebruiken kan je een hiërarchie vormen in components. Door de atomic design te gebruiken kunnen we het exporteren in de index.js. Daardoor hoeven we niet elke keer elke component in de pages importeren en de gehele route van de componenten apart definiëren.



## Betalingen
We hebben als team geen echte of dummydata van betalingen gekregen van de opdrachtgever. Dat betekende dat we op een andere manier aan persoonlijke data moesten komen om die zoals op echte websites dynamisch in te laden. Dit deden we uiteindelijk met hygraph, omdat we dit toch al zouden gebruiken. Ik heb voor alle components een aparte schema aangemaakt en er vervolgens content voor ingevuld.

### hygraph schema voor de tellerstand  
<img width="450" alt="Screenshot 2024-01-22 at 12 35 01" src="https://github.com/Trisjan/lets-jam-webapplicatie/assets/112855849/d6b423cb-f837-4f7c-8738-8b86fc1b3b44">

### Data inladen
Deze data heb ik in onze code opgehaald in de `page.sever.js`. De data is nu ingeladen, maar het wordt nog niet gerenderd op de site.

```JS
import { gql } from 'graphql-request';
import { hygraph } from '$lib/utils/hygraph.js';

export async function load() {
	let query = gql`
		query betalingen {
			paymentHistories {
				type
				date
				amount
				paymentMethod
			}
			balances {
				balance
			}
			subscriptionCounters {
				bookCurrent
				bookMax
				ebookCurrent
				ebookMax
				movieCurrent
				movieMax
				activityDiscount
				computerTime
				subscriptionType
			}
		}
	`;

	return await hygraph.request(query);
}


```

### Data renderen
Om deze data te renderen op de site moest ik de juiste array aanspreken om daar de objects uit te halen. Voor de data uit de tellerstand werd dit heel vaak herhaald en ik vond dat dit efficiënter kon. Om dit te verbeteren maakte ik met JavaScript een afkorting: `const tellerstand = data.subscriptionCounters[0];`

```HTML
<section>
    <h2 class="h2-abonnement">Tellerstand abonnement</h2>
    <p>
        Hieronder vind je alles wat je dit jaar nog kan doen met je abonnement.
    </p>
    <ul>
        <li>Uitleningen boeken: {tellerstand.bookCurrent} van de {tellerstand.bookMax}</li>
        <li>Uitleningen e-books: {tellerstand.ebookCurrent} van de {tellerstand.ebookMax}</li>
        <li>Beschikbare films: {tellerstand.movieCurrent} van de {tellerstand.movieMax}</li>
        <li>Korting op activiteiten: {tellerstand.activityDiscount}%</li>
        <li>Computertijd: {tellerstand.computerTime} uur per dag</li>
    </ul>
    <div>
        <h3>Jouw abonnement: OBA {tellerstand.subscriptionType}</h3>
        <Button buttonText="Abonnement uitbreiden"/>
    </div>

</section>

```
## Zoek functie

In de bouwfase van de code heb ik de volgende functies geïmplementeerd:

```JS
export let cardData;
let value = '';
let error = '';
let showDialog = false;

function openDialog() {
  showDialog = true;
}

function closeDialog() {
  showDialog = false;
  error = '';
}

function submitted(event) {
  event.preventDefault();

  // Filter de cardData op basis van de zoekwaarde
  const searchValue = value.toLowerCase();
  const filteredCards = Object.values(cardData).filter(card => card.title.toLowerCase().indexOf(searchValue) !== -1);

  if (filteredCards.length === 0) {
    // Als er geen overeenkomende resultaten zijn, toon een foutmelding
    error = 'Geen resultaten gevonden';
  } else {
    // Werk de cardData bij met de gefilterde resultaten en reset de foutmelding
    cardData = filteredCards;
    error = '';
  }
}
```

Deze code is ontstaan ​​naar aanleiding van een tip van Krijn. In eerste instantie was ik bezig met een oude methode waarbij de pop-up uit de DOM werd verwijderd en bij een klik opnieuw werd weergegeven. Echter, deze benadering bleek iets complexer. Met de nieuwe implementatie, geïnspireerd door de informatie op [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog), is het nu eenvoudiger om de dialoogbox te beheren. Deze methode maakt het mogelijk om de weergave te regelen en zoekresultaten te filteren, wat resulteert in een meer gestructureerde en gebruiksvriendelijke code.

## Homepagina

## Loginpagina

## Aanmeldpagina

## Leeslijst

De leeslijstpagina bestaat uit 3 detail elementen, zodat we per categorie de media kunnen laten zien. 

## Uitleningen

Deze pagina is een combinatie van de homepage en de betalingspagina. 

## Reserveringen

Deze pagina is gebaseerd op de leeslijstpagina en bestaat dus ook uit cards. Om te zorgen dat ook de beschikbaarheid zichtbaar is, heb ik een nieuwe component gemaakt. Dit component heet `reservationCard` en ik heb hier de beschikbaarheid ingeladen uit hygraph. Om te zorgen dat de juiste status wordt ingeladen heb ik een 'if - else' statement gemaakt:

``` js
{#if bookStatus}
    <span class="beschikbaar">Beschikbaar</span>
{:else}
    <span class="niet-beschikbaar">Niet beschikbaar</span>
{/if}
```

Ik heb ervoor gekozen om de tekst (beschikbaarheid) zwart te houden, zodat het op de groene en rode kleur alsnog goed te lezen is. 

