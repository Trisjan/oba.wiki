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

```javascript
// Importeer de openbare API-sleutel van een externe locatie
import { PUBLIC_API_KEY } from '$env/static/public';

// Maak een functie genaamd 'load' die zoekresultaten ophaalt
export async function load({ params }) {
    // Haal het zoekterm uit de parameters
    const { zoekresultaten } = params;

    // Haal de openbare API-sleutel op
    const publicKey = PUBLIC_API_KEY;

    // Definieer de basis-URL voor de API
    const urlBase = 'https://zoeken.oba.nl/api/v1/';

    // Definieer delen van de URL voor het zoekverzoek
    const urlQuery = '?q=';
    const urlKey = `&authorization=${publicKey}`;
    const urlSearch = 'search/';
    const urlOutput = '&refine=true&output=json';

    // Stel de standaard URL voor het zoekverzoek samen
    const defaultUrlSearch = urlBase + urlSearch + urlQuery + zoekresultaten + urlKey + urlOutput;

    // Doe een fetch-verzoek naar de samengestelde URL en converteer het resultaat naar JSON
    return (await fetch(defaultUrlSearch)).json();
}
```

Dus, in eenvoudige taal, wat deze code doet:

1. **Importeer de API-sleutel**: De code haalt een openbare API-sleutel op van een externe locatie.

2. **Functie 'load'**: Er wordt een functie genaamd 'load' gedefinieerd die zoekresultaten ophaalt. Deze functie verwacht een object met parameters, en haalt het zoekterm daaruit.

3. **URL-componenten**: Verschillende delen van de URL voor het zoekverzoek worden gedefinieerd, zoals de basis-URL, de query, de API-sleutel, en andere parameters.

4. **Samenstellen van de URL**: De standaard URL voor het zoekverzoek wordt samengesteld door deze URL-componenten te combineren met het zoekterm en de API-sleutel.

5. **Fetch en JSON-conversie**: Er wordt een fetch-verzoek gedaan naar de samengestelde URL, en het resultaat wordt omgezet naar JSON-formaat.

6. **Return JSON-resultaat**: Het JSON-resultaat wordt geretourneerd door de functie.

Kort samengevat, deze code is een stukje JavaScript dat zoekt naar bibliotheekinformatie op basis van een opgegeven zoekterm, gebruikmakend van een externe API-sleutel.


## Homepagina
```html
<!-- Header met navigatie en zoekfunctionaliteit -->
<header>
    <!-- Navigatiebalk -->
    <Nav />

    <!-- Zoekbalk met doorgegeven kaartgegevens -->
    <Search cardData={data.apiBooks.results.concat(data.apiEBooks.results, data.apiAudioBooks.results)} />

    <!-- Menu - (ontbreekt in de verstrekte code) -->
</header>

<!-- Hero-sectie met welkomsttekst en logo -->
<section class="hero-text">
    <article>
        <!-- Welkomsttekst met dynamische familienaam -->
        <h1>Welkom <span>{hygraphData.families[0].name}</span> bij OBA!</h1>

        <!-- Paragraaf met tekst van de homepage -->
        <p>{homepage[0].homepageText}</p>
    </article>

    <article class="logo">
        <!-- OBA-logo weergegeven met een dynamische bron -->
        <img src="{Logo}" alt="oba logo" width="100%">
    </article>
</section>

<!-- Sectie met recente boekenleeslijst -->
<section>
    <article>
        <!-- Titel en tekst van de recente boekenleeslijst -->
        <h2>Jouw recente leeslijst: <span>boeken<span></h2>
        <p>{homepage[1].homepageText}</p>

        <!-- Knop om de leeslijst te bekijken -->
        <LinkButton buttonText="Bekijk Leeslijst" buttonLink="/leeslijst"/>
    </article>

    <article class="carousel">
        <!-- Loop door de eerste 5 resultaten van de boeken API en toon kaarten -->
        {#each data.apiBooks.results.slice(0, 5) as book}
            <Card 
                bookAuthor={book.authors}
                bookTitle={book.titles}
                bookUrl={book.coverimages}
                bookDetailLink={book.detailLink}
            />
        {/each}
    </article>
</section>


```

Dingen die zijn toegevoegd om de code leesbaar te maken:

1. **Opmerkingen**: Er zijn opmerkingen toegevoegd om de verschillende delen van de code te beschrijven, zoals header, hero-sectie, secties voor boeken en e-boeken, etc.

2. **Duidelijke structuur**: De code is gestructureerd in secties (header, hero, boekenleeslijst, e-boekenleeslijst) om de logica en functionaliteit duidelijk te maken.

3. **Dynamische gegevens**: Dynamische gegevens worden gebruikt, zoals de familienaam in de welkomsttekst, de tekst van de homepage, de bron van het OBA-logo, en de resultaten van de boeken en e-boeken API.

Dit zou de code toegankelijker moeten maken voor anderen die het lezen, omdat het nu duidelijker is welke functies en elementen zich waar bevinden.



## Loginpagina

## Aanmeldpagina

## Leeslijst

De leeslijstpagina bestaat uit 3 detail elementen, zodat we per categorie de media kunnen laten zien. Eerst lieten we het bovenste element open staan, zodat de gebruiker meteen zijn geleende boeken ziet. Na feedback van de opdrachtgever hebben we er toch voor gekozen om alle drie de details-elementen dicht te laten. 

### 
De boeken worden ingeladen uit de OBA-api. Om te boeken, eboeken en luisterboeken los van elkaar in te laden hebben we een speciale url gemaakt:

```js
	const defaultUrlBooks =
		urlBase + urlSearch + urlQuery + urlDefault + space + bookItems + urlKey + urlOutput;
	const defaultUrleBooks =
		urlBase + urlSearch + urlQuery + urlDefault + space + EbookItems + urlKey + urlOutput;
	const defaultUrlAudioBooks =
		urlBase + urlSearch + urlQuery + urlDefault + space + audioItems + urlKey + urlOutput;
```

Vervolgens konden we ze los van elkaar inladen op de leeslijst.

## Uitleningen

Deze pagina is een combinatie van de carousel component en de betalingspagina. 

``` svelte
<script>
    import { SmallCarrousel, Table, Nav, Search } from '$lib/index.js';
    export let data;
</script>

<header>
    <Nav />
    <Search 
    cardData={data.apiBooks.results.concat(data.apiEBooks.results, data.apiAudioBooks.results)}/>
    <!-- menu  -->
</header>

<section>
<h1>Uitleningen</h1>
<h2>Nu in bezit:</h2>

<SmallCarrousel cardData={data.hygraphData.uitleengeschiedenis1}/>
</section>

<section>
<h2>Uitleengeschiedenis</h2>

<Table tableData={data.hygraphData.uitleengeschiedenis1}/>
</section>

```

In het header-gedeelte van de webpagina bevinden zich de navigatie en een zoekcomponent. De navigatie wordt weergegeven door het Nav-component. Het zoekcomponent (Search) ontvangt kaartgegevens van verschillende bronnen (boeken, e-boeken en audioboeken) en toont deze gegevens op de pagina.

Daaronder zijn twee secties:

De eerste sectie bevat koppen die gerelateerd zijn aan uitleningen. De hoofdkop is "Uitleningen", gevolgd door een subkop "Nu in bezit:". Hieronder bevindt zich een carrouselcomponent (SmallCarrousel) dat kaartgegevens ontvangt voor items die momenteel in bezit zijn.

De tweede sectie behandelt de "Uitleengeschiedenis". Het bevat een subkop met deze tekst en een tabelcomponent (Table) die uitleengegevens weergeeft, zoals waarschijnlijk verkregen uit data.hygraphData.uitleengeschiedenis1.

Kort samengevat, het header-gedeelte bevat de navigatie en zoekfunctie, terwijl de secties gerelateerd zijn aan uitleningen en uitleengeschiedenis met bijbehorende koppen en componenten.

## Reserveringen

Deze pagina is gebaseerd op de leeslijstpagina en bestaat dus ook uit cards. Om te zorgen dat ook de beschikbaarheid zichtbaar is, heb ik een nieuwe component gemaakt. Dit component heet `reservationCard` en ik heb hier de beschikbaarheid ingeladen uit Hygraph. Om te zorgen dat de juiste status wordt ingeladen heb ik een 'if - else' statement gemaakt:

``` js
{#if bookStatus}
    <span class="beschikbaar">Beschikbaar</span>
{:else}
    <span class="niet-beschikbaar">Niet beschikbaar</span>
{/if}
```

Ik heb ervoor gekozen om de tekst (beschikbaarheid) zwart te houden, zodat het op de groene en rode kleur alsnog goed te lezen is. 

