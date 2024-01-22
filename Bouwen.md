## Atomic design
<img width="1332" alt="Screenshot 2024-01-15 at 16 11 12" src="https://github.com/Trisjan/lets-jam-webapplicatie/assets/112855849/34a76521-a5a8-4978-baf8-12302895ccaf">

## Betalingen
We hebben als team geen echte of dummydata van betalingen gekregen van de opdrachtgever. Dat betekende dat we op een andere manier aan persoonlijke data moesten komen om die zoals op echte websites dynamisch in te laden. Dit deden we uiteindelijk met hygraph, omdat we dit toch al zouden gebruiken. Ik heb voor alle components een aparte schema aangemaakt en er vervolgens content voor ingevuld.

### hygraph schema voor de tellerstand  
<img width="755" alt="Screenshot 2024-01-22 at 12 35 01" src="https://github.com/Trisjan/lets-jam-webapplicatie/assets/112855849/d6b423cb-f837-4f7c-8738-8b86fc1b3b44">

### Data inladen
Deze data heb ik in onze code opgehaald in de `page.sever.js`. De data is nu ingeladen, maar het wordt nog niet gerenderd op de site.
<img width="410" alt="Screenshot 2024-01-22 at 12 37 54" src="https://github.com/Trisjan/lets-jam-webapplicatie/assets/112855849/9f4a58c4-8d0e-46ac-b2d2-816a79e45fbe">

### Data renderen
Om deze data te renderen op de site moest ik de juiste array aanspreken om daar de objects uit te halen. Voor de data uit de tellerstand werd dit heel vaak herhaald en ik vond dat dit efficiënter kon. Om dit te verbeteren maakte ik met JavaScript een afkorting: `const tellerstand = data.subscriptionCounters[0];`

<img width="741" alt="Screenshot 2024-01-22 at 12 42 12" src="https://github.com/Trisjan/lets-jam-webapplicatie/assets/112855849/616eae37-214a-4452-b2d8-d559292b9564">


