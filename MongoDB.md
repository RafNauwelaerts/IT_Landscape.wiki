# Inleiding MongoDB
MongoDb is een soort database die noSQL is. Dit betekent dat de gegevens niet opgeslagen worden in tabellen zoals in een normale SQL database. In het geval van MongoDB worden gegevens opgeslagen in documenten die gestructureerd zijn als een json document. 
Bijvoorbeeld: 
```
{
    "naam" : "fred",
    "leeftijd": 20,
    "adres": "voorbeeldstraat 27"
    "hobby's": ["tennis","gamen"]

```
## Wat zijn de voordelen
Er zijn een paar redenen waarom je een noSQL database zou verkiezen boven een SQL database. MongoDB heeft een flexibelere structuur dan een rigide SQL database. Als er bijvoorbeeld één gebruiker in mongoDB opgeslagen is met een veld voor een telefoonnummer en een andere niet dan is dat geen probleem, bij SQL zou je dan met NULL fields zitten.

Ook als je een snel veranderende database hebt kan mongoDB of een andere noSQL een betere keuze zijn. Achteraf aanpassen welke kolommen en tabellen er zijn in een SQL database is traag en moeilijk, in MongoDB gaat dit veel vlotter.

Dit wilt niet zeggen dat mongoDB strict beter is dan een standaard SQL database. SQL is veel beter voor databases met veel relaties tussen gegevens en als een een rigide en voorspelbare database wilt.

## praktische toepassingen
MongoDB wordt gebruikt bij veel verschillende soorten applicaties. Hier zijn wat voorbeelden van veel gebruikte use-cases:

- **content managment systems**
Voor CMSen is mongoDB een goede keuze om de data van een pagina op te slagen. Elke gebruiker zal een andere pagina maken met andere data en dan is de flexibiliteit van mongoDB heel voordelig.

- **logging**
Ook voor logging is mongoDB een goede keuze. Logs kunnen meerdere sub-logs hebben en dus zijn niet altijd dezelfde vorm.

- webshops
Voor webshops kan mongoDB ook een goede keuze zijn. Zeker als je verschillende soorten producten hebt die niet altijd dezelfde variables hebben, bijvoorbeeld moet je voor sommige producten een kleur bijhouden en andere niet.

# Opstarten mongoDB

Een mongoDB container opstarten met docker is eigenlijk heel erg simpel. Aangezien we maar een container nodig hebben kunnen we dit met één commando in het commandprompt opstarten:
```
docker run -dp 27017:27017 -v mongodb_data:/data/db mongo:latest

```
<img width="1020" height="426" alt="download mongo" src="https://github.com/user-attachments/assets/e80abb8f-0478-4649-8136-15a0bf2d5aa4" />

met dit commando wordt een container met de recentste versie van mongoDB aangemaakt. De container word op port 27017 gemapped (de standaard port van mongoDB) en er wordt een volume aangemaakt om de data op te slagen.


