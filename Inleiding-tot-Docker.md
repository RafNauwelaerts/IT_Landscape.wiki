# Inleiding tot Docker

Docker word gebruikt om softwareapplicaties samen met alle nodige onderliggende onderdelen die deze software nodig heeft om te runnen samen verpakt. Het doet dit met zogenaamde containers die de applicatie samen met de benodigde libraries en instelling verpakt zodat deze applicatie op verschillende computers en OSen kan werken. 

Dit is gelijkaardig aan een virtual machine. Deze werken door virtueel een hele computer systeem met een OS en zijn eigen instellingen te simuleren. Het voordeel aan een docker container is dat deze enkel de onderliggende delen simuleert die nodig zijn om de applicatie te doen werken. Hierdoor zijn containers veel lichter en sneller. Zo kunnen veel meer containers op een server draaien dan dat zou zijn voor VM's.
Nog een voordeel aan containers is dat er makkelijker backups kunnen gemaakt worden van een container dan een VM.


# Installatie Docker
## - **Stap 1: Controleer hardwareVirtualisatie**

Open taakbeheer. Kies Prestaties, processor en controleer of virtualisatie ingeschakeld is.

<img width="600" height="340" alt="virtualisatieAan" src="https://github.com/user-attachments/assets/318a96b5-06fa-47d1-965a-8a2717e9fee2" />

## - **Stap 2: intalleer, controleer, en update wsl**

Open windows terminal of PowerShell. Om wsl te installeren doe: 
`wsl --install`

<img width="1066" height="337" alt="bee02d10-5954-4b1f-8d9b-0dfed3d918cd" src="https://github.com/user-attachments/assets/9965930d-b310-43ef-a9be-223d91496d17" />

controleer de install met:
`wsl --version`

<img width="687" height="230" alt="c76db7d4-b9a3-4e56-940f-bc605ff5edc8" src="https://github.com/user-attachments/assets/6ea18986-934a-4671-b1f7-635925c11655" />

update wsl met:
`wsl --update`

<img width="719" height="104" alt="0de1732b-c069-4869-a599-fc22e693b67e" src="https://github.com/user-attachments/assets/5c569fb2-eb6e-496f-84d3-6466625afe22" />

## - **stap 3: download docker desktop**

Ga naar [de docker website](https://www.docker.com/products/docker-desktop/) en download de juiste versie van docker desktop afhankelijk van je OS en processor (voor de meeste windows pc's zal dit de AMD 64 versie zijn)

<img width="1146" height="695" alt="4655cd56-8935-46c1-bd65-cbf8b2a12e96" src="https://github.com/user-attachments/assets/ab00aad7-ea7b-40ce-9150-b54a4de08503" />

## - **stap 4: start de installatie**

Start de net gedownloade Docker Desktop Installer.exe. Kies de aanbevolen instalatiesettings.

<img width="526" height="409" alt="f0011c9a-2211-4859-9a8c-e003a6681ba2" src="https://github.com/user-attachments/assets/66822c7b-e829-46de-82ae-f21aec07da78" />

## -**Stap 5: Start Docker Desktop**

Start Docker Desktop en accepteer de overeenkomst.

# Docker basis commando's

`docker run -dp 80:80 docker/getting-started`

- docker run: maakt en start een container
- -d: wordt toegevoegd aan het run commando om het in detached mode te starten zodat je de container niet gelinkt is aan je cmd
- -p 80:80: connecteerd een port in je computer aan een port in de container, in dit geval localhost 80 van jouw computer aan port 80 van de container
- docker/getting-started: dit is een voorbeeld van een image dat je zou kunnen opstarten