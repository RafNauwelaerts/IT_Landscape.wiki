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


