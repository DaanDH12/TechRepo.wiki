# API

## Wat is een API?

Een API zorgt ervoor dat informatie wordt opgehaald vanaf een andere site. Deze informatie kan je indelen en verwerken op je eigen site. Dit is bijvoorbeeld handig als je heel veel informatie nodig hebt over hetzelfde onderwerp. Via een API kan je deze informatie dus mooi weergeven op je eigen site en kost relatief weinig werk.

## Research naar API's

Ik had een lijst met speciaalbiertjes nodig dus ben ik op zoek gegaan naar een API met verschillende soorten speciaalbier. Ik kwam al snel terecht op Untappd, maar toen ik deze API wou ophalen via de site, kwam ik erachter dat er aan deze API gewerkt werd en ik deze dus niet kon gebruiken.

## Hoe werkt het?

In de les heeft Robert ons laten zien hoe je via een google spreadsheet je eigen API kunt maken. Hier ben ik dus mee aan de slag gegaan! Ik ben begonnen met een lijst maken via Google Spreadsheet die er ongeveer zo uit ziet: 

![](https://i.postimg.cc/LXPCNMN6/Schermafbeelding-2022-03-29-om-13-36-42.png)

(https://docs.google.com/spreadsheets/d/10wjzgRPk6R0pBvOLQyRUDQR_-IUrO0BHG_0v-xoDw_M/edit#gid=0)

Hierna ben ik meteen op zoek gegaan naar een converter to API. Ik kwam uit bij Opensheet en dit werkte eigenlijk vrijwel meteen. Het enige wat ik moest doen was de juiste CONFIG uit de link van mijn spreadsheet halen:

```javascript
const CONFIG = {
    spreadsheetId: '10wjzgRPk6R0pBvOLQyRUDQR_-IUrO0BHG_0v-xoDw_M',
    spreadsheetName: 'Blad1'
}
```
Zo kan je hier bijvoorbeeld zien dat ik bij "SpreadsheetId:" een deel van de link heb gekopieerd en bij "spreadsheetName:", de naam van mijn spreadsheetpagina hbe neergezet!

De eerste functie "GetData", haalt de data op uit de spreadsheet en zorgt ervoor dat ik deze kan gebruiken om weer te geven op mijn site.

```javascript

async function getData() {
    let res = await fetch(`https://opensheet.elk.sh/${CONFIG.spreadsheetId}/${CONFIG.spreadsheetName}`)
    return await res.json();
}

```
De 2e functie zorgt ervoor dat er elementen worden aangemaakt voor de juiste onderdelen, zodat ik het ook mooi kan weergeven in mijn stijl. Zo zie je bijvoorbeeld dat ik voor de naam van een biertje een element aanmaak met een H2, zodat deze op mijn site als een H2 wordt weergegeven. Dit doe ik bij elk element, zodat ik het naar mijn eigen smaak kan stijlen. 

```javascript

function gegevensOphalen(data) {
    let main = document.querySelector('main');

    console.log(data);

    data.forEach(item => {
        let container = document.createElement('article');

        let naam = document.createElement('h2');
        naam.textContent = item['Naam'];

        let smaak = document.createElement('h3');
        smaak.textContent = item['Smaak'];

        container.appendChild(naam);
        container.appendChild(smaak);

        main.appendChild(container);
    })

}

```