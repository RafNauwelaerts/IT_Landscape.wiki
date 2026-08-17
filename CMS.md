# Inleiding WordPress

Voor de CMS heb ik WordPress gekozen. Ik koos dit, omdat het de populairste CMS is van de drie en dus het meeste gebruikt wordt. Blijkbaar zijn meer dan 40% van alle websites met WordPress gemaakt, het heeft dus een heel grote community. Het is ook een van de simpelere en meer intuïtieve CMS-systemen, dus ik vond het een goede om mee te beginnen.

De editor van WordPress is de Gutenberg Block Editor. Hiermee is elke foto, titel of tekstvak zijn eigen blok dat je kan verplaatsen op je scherm zonder code te gebruiken.

De achterliggende programmeertaal is PHP en wat bekende websites die WordPress gebruiken zijn:

- the onion

- the white house

- NASA

- TechCrunch

# Opstartinstructies

1. Maak een projectmap

Open je commandprompt, maak een aparte map aan voor de WordPress-installatie en ga naar die map.

```

mkdir C:\docker\wordpress

cd C:\docker\wordpress

```

2. Maak een compose.yaml

Maak in `C:\docker\wordpress` een tekstbestand aan met de naam compose.yaml. Dit kan met Notepad:

```

notepad compose.yaml

```

3. voeg de Docker Compose-configuratie toe

Aangezien we zowel een WordPress-image als een database-image gaan nodig hebben, gebruiken we een Docker Compose-file. We gaan dus deze code toevoegen aan de compose.yaml en het bestand opslaan:

```

services:

  db:

    image: mariadb:latest

    restart: unless-stopped

    environment:

      MARIADB_DATABASE: wordpress

      MARIADB_USER: wordpress

      MARIADB_PASSWORD: wordpress123

      MARIADB_ROOT_PASSWORD: root123

    volumes:

      - db_data:/var/lib/mysql

  wordpress:

    image: wordpress:latest

    restart: unless-stopped

    depends_on:

      - db

    ports:

      - "8080:80"

    environment:

      WORDPRESS_DB_HOST: db

      WORDPRESS_DB_USER: wordpress

      WORDPRESS_DB_PASSWORD: wordpress123

      WORDPRESS_DB_NAME: wordpress

    volumes:

      - wordpress_data:/var/www/html

volumes:

  db_data:

  wordpress_data:

```

De service db gebruikt de MariaDB-image. De service WordPress gebruikt de WordPress-image. Docker Compose maakt automatisch een netwerk, zodat WordPress de database kan bereiken via de servicenaam db.

De poortmapping 8080:80 betekent dat poort 8080 van Windows wordt gekoppeld aan poort 80 van de WordPress-container.

De volumes db_data en wordpress_data zorgen ervoor dat de gegevens bewaard blijven wanneer een container opnieuw wordt aangemaakt.

4. Controleer het YAML-bestand

Controleer voordat je de containers start of Docker Compose de configuratie correct kan lezen:

`docker compose config`

<img width="527" height="837" alt="image" src="https://github.com/user-attachments/assets/ac466a17-5a93-42f7-a50e-35a1dec04045" />

5. Start de Dockerfile en controleer of hij draait

start beide containers op in de achtergrond 

`docker compose up -d`

<img width="525" height="201" alt="image" src="https://github.com/user-attachments/assets/393b417d-ba0f-4667-9c74-eea3d86627cf" />

controleer dan of hij opgestart is

` docker compose ps`

`docker ps`

<img width="886" height="320" alt="image" src="https://github.com/user-attachments/assets/3a7c3438-9f6e-465e-91b3-02b795a4958e" />

6. Open WordPress

Open een browser en ga naar [http://localhost:8080](http://localhost:8080). Je krijgt de WordPress-installatiewizard. Kies Nederlands, vul een sitetitel, gebruikersnaam, sterk wachtwoord en e-mailadres in en klik op WordPress installeren.

<img width="457" height="877" alt="image" src="https://github.com/user-attachments/assets/6172e3a6-28c6-4e3f-836b-464c841285cf" />

<img width="902" height="882" alt="image" src="https://github.com/user-attachments/assets/bdd8d39a-3339-44d3-a1c3-be1cdb58021a" />

Nadat je deze gegevens ingevuld hebt, kan je je inloggen en dan kom je uit op het dashboard

# de CV-pagina

Na het inloggen op WordPress maakte ik een nieuwe pagina aan om mijn cv op te zetten. Dit stond onder het tabblad 'Pagina's' bij 'Maak nieuwe pagina aan'.

<img width="897" height="682" alt="pagina_toevoegen" src="https://github.com/user-attachments/assets/9c14c77f-59dd-48a6-865f-f0ba467d010f" /> 

dan voegde ik een blok toe met mijn foto door eerst op deze plus te duwen en dan foto selecteren:

<img width="810" height="71" alt="blok toevoegen" src="https://github.com/user-attachments/assets/fbb0f86d-d314-4017-9c23-c39e173e86c6" />

<img width="432" height="367" alt="image" src="https://github.com/user-attachments/assets/114d810f-ea52-4918-9b05-d17a75426868" />

dan lijnde ik de foto links uit met deze knop linksboven:

<img width="342" height="437" alt="rechts uitlijnen" src="https://github.com/user-attachments/assets/9a8f3114-0738-4b56-9b42-b4db944db6cc" />

om dan tekst links te kunnen zetten: 

<img width="1182" height="511" alt="introtekst" src="https://github.com/user-attachments/assets/ee3d94e4-d6c1-4ec4-9cf4-1d2a47cf0acf" />

dan voegde ik mijn werkervaring toe met een h2 als werkervaring en een h3 voor de functies die ik heb gehad met tekst eronder. Ik lijnde ook de tekst met de tijdperiode rechts uit en maakte deze kleiner.

<img width="932" height="685" alt="werkervaring" src="https://github.com/user-attachments/assets/5d376657-d677-4eaa-b8b5-51952766d8e9" />

dan deed ik hetzelfde voor mijn opleiding, maar hier maakte ik de marge van de gewone tekst kleiner, zodat deze dicht bij de titels zat

<img width="1421" height="655" alt="tabelaanmaken" src="https://github.com/user-attachments/assets/f82ada0f-b801-41b1-8299-47c2ff424d8b" />

<img width="601" height="401" alt="opleiding" src="https://github.com/user-attachments/assets/776024b9-89f4-47c9-9e9c-51e54c3d7c30" />

dan maakte ik een tabel aan voor mijn vaardigheden in te zetten:

<img width="1421" height="655" alt="tabelaanmaken" src="https://github.com/user-attachments/assets/b87ef2ce-cb30-418d-b103-edaa079bca4c" />

<img width="860" height="472" alt="vaardigheden" src="https://github.com/user-attachments/assets/88ae9b26-d38f-4f87-9025-9572d1503bd3" />

ik deed hetzelfde voor mijn taalvaardigheden:

<img width="852" height="357" alt="talen" src="https://github.com/user-attachments/assets/8d06c35d-fb9a-4a4a-8456-7a1301b6c5ff" />

dan voegde ik een titel en een unordered list toe om mijn hobby's op te lijsten:

<img width="437" height="327" alt="hobbys" src="https://github.com/user-attachments/assets/0f2cb8a8-12d1-4fa2-b308-8ecd1d895743" />

Ten slotte zette ik een paar van mijn gegevens van onder:

<img width="551" height="386" alt="personalia" src="https://github.com/user-attachments/assets/bd319c9e-f583-4747-b983-258df932b51c" />







