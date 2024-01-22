## Atomic design
<img width="1332" alt="Screenshot 2024-01-15 at 16 11 12" src="https://github.com/Trisjan/lets-jam-webapplicatie/assets/112855849/34a76521-a5a8-4978-baf8-12302895ccaf">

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


