# inleiding Wordpress
Voor de CMS heb ik Wordpress gekozen. Ik koos dit omdat het de populairste CMS is van de drie en dus het meeste gebruikt wordt. Blijkbaar zijn meer dan 40% van alle websites met Wordpress gemaakt, het heeft dus een heel grote community. Het ik ook een van de simpelere en meer intuïtieve CMS systemen dus ik vond het een goede om mee te beginnen.

De editor van Wordpress is de Gutenberg Block Editor. Hiermee is elke foto, titel of textvak zijn eigen blok die je kan verplaatsen op je scherm zonder code te gebruiken.
De achterliggende programmeertaal is PHP en wat bekende websites die Wordpress gebruiken zijn:

- the onion
- the white house
- NASA
- TechCrunch

# Opstart instructies
1. Maak een projectmap
Open je commandprompt, maak een aparte map aan voor de WordPress-installatie en ga naar die map.

```
mkdir C:\docker\wordpress
cd C:\docker\wordpress
```

2. Maak een compose.yaml
Maak in `C:\docker\wordpress` een text bestand aan met de naam compose.yaml. Dit kan met Notepad:
```
notepad compose.yaml
```

3. voeg de Docker Compose-configuratie toe
Aangezien we zowel een wordpress image als een database image gaan nodig hebben gebruiken we een docker compose file. We gaan dus deze code toevoegen aan de compose.yaml en het bestand opslagen:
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
De service db gebruikt de MariaDB-image. De service wordpress gebruikt de WordPress-image. Docker Compose maakt automatisch een netwerk zodat WordPress de database kan bereiken via de servicenaam db.
De poortmapping 8080:80 betekent dat poort 8080 van Windows wordt gekoppeld aan poort 80 van de WordPress-container.
De volumes db_data en wordpress_data zorgen ervoor dat de gegevens bewaard blijven wanneer een container opnieuw wordt aangemaakt.

4. Controleer het YAML-bestand
Controleer voordat je de containers start of Docker Compose de configuratie correct kan lezen:
`docker compse config`

<img width="527" height="837" alt="image" src="https://github.com/user-attachments/assets/ac466a17-5a93-42f7-a50e-35a1dec04045" />


5. Start de dockerfile en controleer of hij draait
start beide containers op in de achtergrond 
`docker compose up -d`

<img width="525" height="201" alt="image" src="https://github.com/user-attachments/assets/393b417d-ba0f-4667-9c74-eea3d86627cf" />


controleer dan of hij opgestart is
` docker compose ps`
`docker ps`

<img width="886" height="320" alt="image" src="https://github.com/user-attachments/assets/3a7c3438-9f6e-465e-91b3-02b795a4958e" />


6. Open Wordpress
Open een browser en ga naar [http://localhost:8080](http://localhost:8080). Je krijgt de WordPress-installatiewizard. Kies Nederlands, vul een sitetitel, gebruikersnaam, sterk wachtwoord en e-mailadres in en klik op WordPress installeren.

<img width="457" height="877" alt="image" src="https://github.com/user-attachments/assets/6172e3a6-28c6-4e3f-836b-464c841285cf" />

<img width="902" height="882" alt="image" src="https://github.com/user-attachments/assets/bdd8d39a-3339-44d3-a1c3-be1cdb58021a" />

nadat je de deze gegevens ingevuld hebt kan je je inloggen en dan kom je uit op het dashboard

# de CV pagina

Na het inloggen op de wordpress maakte ik een nieuwe pagina aan om mijn cv op te zetten. dit stond onder het pagina's tabblad bij maak nieuwe pagina aan.

<img width="897" height="682" alt="pagina_toevoegen" src="https://github.com/user-attachments/assets/9c14c77f-59dd-48a6-865f-f0ba467d010f" /> 

dan voegde ik een blok toe met mijn foto door eerst op deze plus te duwen en dan foto selecteren:
<img width="810" height="71" alt="blok toevoegen" src="https://github.com/user-attachments/assets/fbb0f86d-d314-4017-9c23-c39e173e86c6" />
<img width="432" height="367" alt="image" src="https://github.com/user-attachments/assets/114d810f-ea52-4918-9b05-d17a75426868" />




