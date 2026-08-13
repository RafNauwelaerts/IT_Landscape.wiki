# Inleiding tot Docker

Docker word gebruikt om softwareapplicaties samen met alle nodige onderliggende onderdelen die deze software nodig heeft om te runnen samen verpakt. Het doet dit met zogenaamde containers die de applicatie samen met de benodigde libraries en instelling verpakt zodat deze applicatie op verschillende computers en OSen kan werken. 

Dit is gelijkaardig aan een virtual machine. Deze werken door virtueel een hele computer systeem met een OS en zijn eigen instellingen te simuleren. Het voordeel aan een docker container is dat deze enkel de onderliggende delen simuleert die nodig zijn om de applicatie te doen werken. Hierdoor zijn containers veel lichter en sneller. Zo kunnen veel meer containers op een server draaien dan dat zou zijn voor VM's.
Nog een voordeel aan containers is dat er makkelijker backups kunnen gemaakt worden van een container dan een VM.


# Installatie Docker
- **Stap 1: Controleer hardwareVirtualisatie**

Open taakbeheer. Kies Prestaties, processor en controleer of virtualisatie ingeschakeld is.

<img width="600" height="340" alt="virtualisatieAan" src="https://github.com/user-attachments/assets/318a96b5-06fa-47d1-965a-8a2717e9fee2" />

- **Stap 2: intalleer, controleer, en update wsl**

Open windows terminal of PowerShell. Om wsl te installeren doe: 
`wsl --install`

<img width="1066" height="337" alt="bee02d10-5954-4b1f-8d9b-0dfed3d918cd" src="https://github.com/user-attachments/assets/9965930d-b310-43ef-a9be-223d91496d17" />

controleer de install met:
`wsl --version`

<img width="687" height="230" alt="c76db7d4-b9a3-4e56-940f-bc605ff5edc8" src="https://github.com/user-attachments/assets/6ea18986-934a-4671-b1f7-635925c11655" />

update wsl met:
`wsl --update`

<img width="719" height="104" alt="0de1732b-c069-4869-a599-fc22e693b67e" src="https://github.com/user-attachments/assets/5c569fb2-eb6e-496f-84d3-6466625afe22" />

- **stap 3: download docker desktop**

Ga naar [de docker website](https://www.docker.com/products/docker-desktop/)

