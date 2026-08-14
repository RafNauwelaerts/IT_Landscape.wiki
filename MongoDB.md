# Inleiding MongoDB
MongoDb is een soort database die noSQL is. Dit betekent dat de gegevens niet opgeslagen worden in tabellen zoals in een normale SQL database. In het geval van MongoDB worden gegevens opgeslagen in documenten die gestructureerd zijn als een json document. 
Bijvoorbeeld: 
```
{
    "naam" : "fred",
    "leeftijd": 20,
    "adres": "voorbeeldstraat 27"
    "hobby's": ["tennis","gamen"]
}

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


## docker commando's

Op dit moment kunnen we al heel veel gaan doen met de database. Hier zijn wat commando's dat we kunnen gebruiken op de database. We gaan beginnen met in onze container de MongoDB-shell te openen:
```
docker exec -it CONTAINER mongosh
```
<img width="982" height="577" alt="started using server" src="https://github.com/user-attachments/assets/63722d06-159f-4fd1-b06e-0a0df67f5601" />

Vanaf deze shell kunnen we rechtstreeks de database managen. Eerst maken we een database aan. In dit geval ga ik data invullen voor een winkel:
```
use winkel
```
<img width="270" height="42" alt="image" src="https://github.com/user-attachments/assets/1ed275d5-59f1-40de-956c-194d75c7a071" />

nu zitten we in een database genaamd winkel. We kunnen collecties toevoegen en bekijken
```
db.createCollection("products")
show collections
```

<img width="497" height="97" alt="image" src="https://github.com/user-attachments/assets/4b407426-24ef-4035-b032-96004dbc521f" />

en we kunnen één of meerdere producten toevoegen
```
db.products.insertOne({
    naam: "Laptop",
    merk: "Lenovo",
    prijs: 899,
    voorraad: 5
})
```

<img width="631" height="232" alt="image" src="https://github.com/user-attachments/assets/8cfcd44e-3e2b-49eb-b138-30ca28624069" />

```
db.products.insertMany([
    { naam: "Muis", merk: "Logitech", prijs: 29.99, voorraad: 20 },
    { naam: "Monitor", merk: "Samsung", prijs: 249, voorraad: 8 },
    { naam: "Toetsenbord", merk: "Logitech", prijs: 59.99, voorraad: 15 }
])

```
<img width="906" height="322" alt="image" src="https://github.com/user-attachments/assets/b331e805-a9a4-4732-95d3-e434259cf97b" />

We kunnen deze producten ook opzoeken, hier zoeken we naar alle producten van lenovo:
```
db.products.find({ merk: "Lenovo"})
```

<img width="562" height="227" alt="image" src="https://github.com/user-attachments/assets/007db3c2-55bf-4ccf-b8db-dec9ee5755b9" />

We kunnen ook producten verwijderen:
```
db.products.deleteOne({ naam: "Laptop"})
```
<img width="592" height="42" alt="image" src="https://github.com/user-attachments/assets/4a44c989-858b-4846-933f-50d6ae519f83" />


Dan checken we of het product effectief verwijderd is 
```
db.products.find()
```
<img width="657" height="552" alt="image" src="https://github.com/user-attachments/assets/d1cdfe23-5c4a-4ab3-9fba-ccc739ce24df" />

Met deze database, die heel makkelijk was om op te zetten, kunnen we dus eigenlijk al alles doen dat we willen.

## beheerssoftware

Het is mogelijk om veel te doen in de commandprompt, maar het gaat veel sneller gaan en duidelijker zijn met een beheerssoftware. In dit geval gaan we gebruik maken van Mongo Express voor onze beheerssoftware. Het is mogelijk om deze met commando's te verbinden met onze container, maar het gaat veel vlotter gaan met een docker compose file. H
```
services:
    mongo:
        image: mongo:latest
        environment:
            - MONGO_INITDB_ROOT_USERNAME=${MONGO_ROOT_USER}
            - MONGO_INITDB_ROOT_PASSWORD=${MONGO_ROOT_PASSWORD}
            - MONGO_INITDB_DATABASE=project
        volumes:
            - mongo-data:/data/db
    mongo-express:
        image: mongo-express:latest
        environment:
            - ME_CONFIG_MONGODB_SERVER=mongo
            - ME_CONFIG_MONGODB_PORT=27017
            - ME_CONFIG_MONGODB_ENABLE_ADMIN=false
            - ME_CONFIG_MONGODB_AUTH_DATABASE=admin
            - ME_CONFIG_MONGODB_AUTH_USERNAME=${MONGO_ROOT_USER}
            - ME_CONFIG_MONGODB_AUTH_PASSWORD=${MONGO_ROOT_PASSWORD}
            - ME_CONFIG_BASICAUTH_USERNAME=${MONGOEXPRESS_LOGIN}
            - ME_CONFIG_BASICAUTH_PASSWORD=${MONGOEXPRESS_PASSWORD}
        depends_on:
            - mongo
        ports:
          - "8081:8081"
volumes:
    mongo-data:
```
