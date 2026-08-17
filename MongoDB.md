# Inleiding MongoDB

MongoDB is een soort database die NoSQL is. Dit betekent dat de gegevens niet opgeslagen worden in tabellen zoals in een normale SQL-database. In het geval van MongoDB worden gegevens opgeslagen in documenten die gestructureerd zijn als een JSON-document. 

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

Er zijn een paar redenen waarom je een noSQL-database zou verkiezen boven een SQL-database. MongoDB heeft een flexibelere structuur dan een rigide SQL-database. Als er bijvoorbeeld één gebruiker in MongoDB opgeslagen is met een veld voor een telefoonnummer en een andere niet, dan is dat geen probleem. Bij SQL zou je dan met NULL-velden zitten.

Ook als je een snel veranderende database hebt, kan MongoDB of een andere NoSQL een betere keuze zijn. Achteraf aanpassen welke kolommen en tabellen er zijn in een SQL-database is traag en moeilijk, in MongoDB gaat dit veel vlotter.

Dit wil niet zeggen dat MongoDB strikt beter is dan een standaard SQL-database. SQL is veel beter voor databases met veel relaties tussen gegevens en als je een rigide en voorspelbare database wilt.

## Praktische toepassingen

MongoDB wordt gebruikt bij veel verschillende soorten applicaties. Hier zijn wat voorbeelden van veelgebruikte use-cases:

- Content managment systems

Voor CMS'en is MongoDB een goede keuze om de data van een pagina op te slaan. Elke gebruiker zal een andere pagina maken met andere data en dan is de flexibiliteit van MongoDB heel voordelig.

- logging

Ook voor logging is MongoDB een goede keuze. Logs kunnen meerdere sublogs hebben en zijn dus niet altijd dezelfde vorm.

- webshops

Voor webshops kan MongoDB ook een goede keuze zijn. Zeker als je verschillende soorten producten hebt die niet altijd dezelfde variabelen hebben. Bijvoorbeeld: je moet voor sommige producten een kleur bijhouden en voor andere niet.

# Opstarten MongoDB

Een MongoDB-container opstarten met Docker is eigenlijk heel erg simpel. Aangezien we maar één container nodig hebben, kunnen we dit met één commando in de commandprompt opstarten:

```

docker run -dp 27017:27017 -v mongodb_data:/data/db mongo:latest

```

<img width="1020" height="426" alt="download mongo" src="https://github.com/user-attachments/assets/e80abb8f-0478-4649-8136-15a0bf2d5aa4" />

Met dit commando wordt een container met de recentste versie van MongoDB aangemaakt. De container wordt op port 27017 gemapt (de standaard port van MongoDB) en er wordt een volume aangemaakt om de data op te slaan.

## Docker-commando's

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

Nu zitten we in een database genaamd Winkel. We kunnen collecties toevoegen en bekijken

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

We kunnen deze producten ook opzoeken. Hier zoeken we naar alle producten van Lenovo:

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

Met deze database, die heel makkelijk was om op te zetten, kunnen we dus eigenlijk al alles doen wat we willen.

## Beheerssoftware

Het is mogelijk om veel te doen in de commandprompt, maar het gaat veel sneller en is duidelijker met een beheerssoftware. In dit geval gaan we gebruikmaken van Mongo Express voor onze beheerssoftware. Het is mogelijk om deze met commando's te verbinden met onze container, maar het gaat veel vlotter met een docker compose file. Hier is een stap-voor-stap-uitleg:

1. Maak een nieuwe map

Maak een nieuwe map voor onze compose file in te houden. We kunnen dit doen met de commandprompt:

```

mkdir C:\docker\mongodb

```

```

cd C:\docker\mongodb

```

2. Maak de compose.yaml

Maak een tekstdocument om het Docker Compose-document van te maken. Dit gaat met een cmd-commando:

```

notepade compose.yaml

```

In dit document gaan we onze Docker Compose-file invullen. Deze gaat er zo uitzien:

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

            - ME_CONFIG_MONGODB_ENABLE_ADMIN=true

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

Sla de compose.yaml dan op.

3. Voer het Docker-commando uit

We gaan nu MongoDB en MongoDB Express-containers uitvoeren via de YAML met dit commando:

```

docker compose up -d

```

<img width="982" height="577" alt="started using server" src="https://github.com/user-attachments/assets/ed94d20a-453c-433f-b0e2-41f28dd5ee41" />

5. Open de beheerssoftware

Ga nu naar [http://localhost:8081/](http://localhost:8081/) daar kom je uit op de beheerssoftware waar we data gaan kunnen bekijken en manipuleren in onze database.

<img width="1317" height="572" alt="image" src="https://github.com/user-attachments/assets/91de715e-fba1-4235-b1cd-9c5bb8d8dcc9" />

6. Database aanmaken

Voor een database aan te maken vullen we de naam van onze nieuwe database in en klikken we op maak database. Daarna klikken we op view. Ik noemde mijn database shop.

7. Collection aanmaken

In de database doen we hetzelfde om een collection aan te maken. Deze noemde ik products.

<img width="1296" height="452" alt="image" src="https://github.com/user-attachments/assets/5b9be060-1d41-42b9-9a56-5068a3cdcf54" />

8. Database managen

Op deze pagina is het heel makkelijk om nieuwe documenten toe te voegen, op te zoeken, te editen en te verwijderen.

Om nieuwe documenten toe te voegen, druk je op 'New document' en vul je de JSON in. Om producten te verwijderen, druk je op de vuilbak naast het product. Om producten te editen, druk je op de blauwe knop met een kettinkje erop. Ten slotte, om producten op te zoeken, is er een search engine.

<img width="1301" height="642" alt="image" src="https://github.com/user-attachments/assets/03bbfe6a-5221-46d1-b57b-3c0dbfdf9135" />

# Beheer

## Beheersacties

Wanneer je een echte database hebt, is beheer en behoud van de database heel belangrijk. Zo moet je bijvoorbeeld regelmatig back-ups maken van de database. Dit kan je doen met mongodump.

```

mongodump --uri="mongodb://localhost:27017" --out=/backup

```

Ook schaalbaarheid is heel belangrijk voor een database. Een database kan op verschillende manieren schaalbaarheid hebben:

 - verticale schaalbaarheid

Bij verticale schaalbaarheid geef je een server meer CPU-power of RAM. 

- horizontale schaalbaarheid

Bij horizontale schaalbaarheid verdeel je je server over meerdere servers. Je hebt bijvoorbeeld replica sets waarbij je de data in meerdere servers opslaat, zodat als één server crasht, je nog steeds toegang hebt op de tweede server. Sharding kan gebruikt worden bij zeer grote databases. Hierbij verdeelt de database de data over verschillende servers. Er kunnen dan meerdere servers zijn met elk een deel van de data.

## Docker volumes

Docker-volumes zijn een goede manier om je hele container op te slaan. Hier is een YAML-file waarin een volume wordt gespecificeerd.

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

            - ME_CONFIG_MONGODB_ENABLE_ADMIN=true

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

Hierbij wordt eerst een volume met de naam mongo-data gemaakt dat de data van MongoDB uit /data/db opslaat. Aan het einde van een YAML-file moet je duidelijk maken welke volumes je allemaal hebt aangemaakt of gebruikt.

 Een volume is belangrijk om data persistent te maken. Zo blijft de data nadat je container wordt afgesloten nog in het volume opgeslagen. Volumes kunnen ook gebruikt worden om nieuwe containers op te starten met dezelfde data.


