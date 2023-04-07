## Programmeertaal

Ik ga dit design bouwen aan de hand van alle programma's die ik heb geleerd gekregen. De programma's waar we nu mee zijn begonnen is bijvoorbeeld. Json en werken met API. hier is een voorbeeld hiervan.

```Json
{
  "name": "connect-your-tribe-squad-page",
  "version": "1.0.0",
  "description": "Redesign met je squad een squadpagina op basis van een bestaande API.",
  "main": "index.js",
  "type": "module",
  "directories": {
    "doc": "docs"
  },
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```

Ook zijn we begonnen met werken met API. dit is een verzameling van gegevens op basis waarvan een computerprogramma kan communiceren met een ander programma of onderdeel, dit wordt gedaan door een link toe te voegen. Op deze manier.

```Js
// Create a new Express app
const app = express();

const url = 'https://whois.fdnd.nl/api/v1/squad/'

// Set EJS as the template engine and specify the views directory
app.set("view engine", "ejs");
app.set("views", "./views");
```

Bij 

```Js 

const url = 'https://whois.fdnd.nl/api/v1/squad/' 
```

is dit de link die alle gegevens download.


