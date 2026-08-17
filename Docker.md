# Inleiding tot Docker

Docker wordt gebruikt om softwareapplicaties samen met alle nodige onderliggende onderdelen die deze software nodig heeft om te runnen samen te verpakken. Het doet dit met zogenaamde containers die de applicatie samen met de benodigde libraries en instellingen verpakken, zodat deze applicatie op verschillende computers en OSen kan werken. 

Dit is gelijkaardig aan een virtual machine. Deze werken door virtueel een heel computersysteem met een OS en zijn eigen instellingen te simuleren. Het voordeel van een Docker-container is dat deze enkel de onderliggende delen simuleert die nodig zijn om de applicatie te doen werken. Hierdoor zijn containers veel lichter en sneller. Zo kunnen veel meer containers op een server draaien dan dat zou zijn voor VM's.

Nog een voordeel aan containers is dat er makkelijker backups gemaakt kunnen worden van een container dan van een VM.

# Installatie Docker

## - Stap 1: Controleer hardwarevirtualisatie

Open taakbeheer. Kies Prestaties, processor en controleer of virtualisatie ingeschakeld is.

<img width="600" height="340" alt="virtualisatieAan" src="https://github.com/user-attachments/assets/318a96b5-06fa-47d1-965a-8a2717e9fee2" />

## - Stap 2: installeer, controleer en update wsl

Open Windows Terminal of PowerShell. Om wsl te installeren, doe: 

`wsl --install`

<img width="1066" height="337" alt="bee02d10-5954-4b1f-8d9b-0dfed3d918cd" src="https://github.com/user-attachments/assets/9965930d-b310-43ef-a9be-223d91496d17" />

controleer de install met:

`wsl --version`

<img width="687" height="230" alt="c76db7d4-b9a3-4e56-940f-bc605ff5edc8" src="https://github.com/user-attachments/assets/6ea18986-934a-4671-b1f7-635925c11655" />

update wsl met:

`wsl --update`

<img width="719" height="104" alt="0de1732b-c069-4869-a599-fc22e693b67e" src="https://github.com/user-attachments/assets/5c569fb2-eb6e-496f-84d3-6466625afe22" />

## - stap 3: download Docker Desktop

Ga naar [de Docker-website](https://www.docker.com/products/docker-desktop/) en download de juiste versie van Docker Desktop, afhankelijk van je OS en processor (voor de meeste Windows-pc's zal dit de AMD 64-versie zijn).

<img width="1146" height="695" alt="4655cd56-8935-46c1-bd65-cbf8b2a12e96" src="https://github.com/user-attachments/assets/ab00aad7-ea7b-40ce-9150-b54a4de08503" />

## - stap 4: start de installatie

Start de net gedownloade Docker Desktop Installer.exe. Kies de aanbevolen installatiesettings.

<img width="526" height="409" alt="f0011c9a-2211-4859-9a8c-e003a6681ba2" src="https://github.com/user-attachments/assets/66822c7b-e829-46de-82ae-f21aec07da78" />

## -**Stap 5: Start Docker Desktop**

Start Docker Desktop en accepteer de overeenkomst.

# Docker basiscommando's

`docker run -dp 80:80 docker/getting-started`

- docker run: maakt en start een container

- -d: wordt toegevoegd aan het run-commando om het in detached mode te starten, zodat de container niet gelinkt is aan je cmd

- -p 80:80: connecteert een port in je computer aan een port in de container, in dit geval [localhost](http://localhost/) 80 van jouw computer aan port 80 van de container

- docker/getting-started: dit is een voorbeeld van een image die je zou kunnen opstarten

<img width="792" height="122" alt="image" src="https://github.com/user-attachments/assets/55e0dce4-56cf-43dc-be17-f4827c17f32e" />

Dit zou moeten verschijnen op je Docker Desktop. De naam zal wel anders zijn:

<img width="987" height="47" alt="image" src="https://github.com/user-attachments/assets/f22e1748-6094-4b38-a212-ae5755d18a18" />

´docker stop CONTAINER´ stopt de container met de gegeven ID

<img width="890" height="127" alt="image" src="https://github.com/user-attachments/assets/27ad5c77-0434-41fe-85c8-7ebfcf0c1d47" />

Een gestopte container:

<img width="1005" height="51" alt="image" src="https://github.com/user-attachments/assets/f9fdc8f1-1d84-4f40-be31-da254c72d0cb" />

`docker start CONTAINER` start de container met gegeven ID

<img width="846" height="137" alt="image" src="https://github.com/user-attachments/assets/0df3597e-4407-4845-b8cb-3b11d6bdb054" />

gestarte container:

<img width="996" height="50" alt="image" src="https://github.com/user-attachments/assets/c3b01c5a-9fe5-4b05-98d2-29258c71a791" />

`docker restart CONTAINER` herstart de container met de gegeven ID

<img width="840" height="142" alt="image" src="https://github.com/user-attachments/assets/7d69522e-8e65-47db-b09e-85f55a187c64" />

`docker rm CONTAINER` verwijdert de container met de gegeven ID

<img width="1047" height="155" alt="image" src="https://github.com/user-attachments/assets/f4b1aa1e-977b-4ce5-9920-d696f39930e9" />

`docker ps` toont alle actieve containers

<img width="1047" height="191" alt="image" src="https://github.com/user-attachments/assets/75c19c19-6531-4f93-bd41-470f4f322057" />

`docker ps -a` toont alle containers

<img width="1047" height="577" alt="image" src="https://github.com/user-attachments/assets/cc7d7a68-17bf-48f4-a2af-c5d7b0a2753c" />

# Dockerfile

## Wat is een Dockerfile?

Een Dockerfile is een document met tekst erin die de instructies heeft om een containerimage te maken

## Dockerfile-voorbeeld

```

FROM node:18-alpine

WORKDIR /app

COPY . .

RUN yarn install --production

CMD ["node", "src/index.js"]

```

Dit is een voorbeeld van een Dockerfile voor de installatie van een Node.js. Hier is een uitleg voor wat elke lijn betekent.

- `FROM node:18-alpine`: FROM kiest het startpunt of het basisbesturingssysteem en de basissoftware voor de image. In dit geval bevat dit Node.js 18, npm en Alpine Linux OS.

- `WORKDIR /app`: dit zet `/app` als de working directory binnen in de container

- `COPY . .`: Dit kopieert files van de computer naar de docker image. De eerste `.` betekent de huidige directory op mijn computer. De tweede `.` betekent de huidige directory binnen in de image. Dit is dus: `/app` zoals we in de vorige lijn gespecificeerd hebben.

- `RUN yarn install --production`: RUN voert een commando uit terwijl Docker de image aan het maken is. In dit geval zal het de dependencies installeren die in package.json staan. de `--production` betekent dat het de productie-dependencies zal installeren, maar niet de development-dependencies.

- `CMD ["node", "src/index.js"]`: CMD maakt een commando dat wordt uitgevoerd wanneer een container gestart wordt van deze image. Wanneer je dus de container opstart, voer docker `node src/index.js` uit binnen in de container.

# Docker Compose

## Wat is Docker Compose?

 Docker Compose wordt gebruikt om multi-container-applicaties te maken. Dit is nodig bij applicaties met een database bijvoorbeeld, waarbij de database in een aparte container zou staan dan de applicatie zelf. Docker Compose maakt een YAML-bestand dat alle services bepaalt.

## Voorbeeld YAML-bestand

```

services:

  app:

    image: node:18-alpine

    command: sh -c "yarn install && yarn run dev"

    ports:

      - 3000:3000

    working_dir: /app

    volumes:

      - ./:/app

    environment:

      MYSQL_HOST: mysql

      MYSQL_USER: root

      MYSQL_PASSWORD: secret

      MYSQL_DB: todos

  mysql:

    image: mysql:8.0

    volumes:

      - todo-mysql-data:/var/lib/mysql

    environment: 

      MYSQL_ROOT_PASSWORD: secret

      MYSQL_DATABASE: todos

volumes:

  todo-mysql-data:

```

Dit is een voorbeeld van een YAML-bestand met een Node.js-applicatie en een MySQL-database.

De verschillende containers staan onder services. Er is 1 app, dit is de Node.js-applicatie, en 1 MySQL, dit is de database.

In /app wordt de image gespecificeerd (Node.js 18 met Alpine Linux), dan wordt het commando uitgevoerd, de ports worden gedefinieerd en de working directory en het volume worden bepaald.

In MySQL wordt ook de image gespecificeerd en het volume bepaald.

Op het einde worden ook de volumes in de top-level gedeclareerd.

