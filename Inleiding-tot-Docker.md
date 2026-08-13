# Inleiding tot Docker

Docker word gebruikt om softwareapplicaties samen met alle nodige onderliggende onderdelen die deze software nodig heeft om te runnen samen verpakt. Het doet dit met zogenaamde containers die de applicatie samen met de benodigde libraries en instelling verpakt zodat deze applicatie op verschillende computers en OSen kan werken. 

Dit is gelijkaardig aan een virtual machine. Deze werken door virtueel een hele computer systeem met een OS en zijn eigen instellingen te simuleren. Het voordeel aan een docker container is dat deze enkel de onderliggende delen simuleert die nodig zijn om de applicatie te doen werken. Hierdoor zijn containers veel lichter en sneller. Zo kunnen veel meer containers op een server draaien dan dat zou zijn voor VM's.
Nog een voordeel aan containers is dat er makkelijker backups kunnen gemaakt worden van een container dan een VM.


# Installatie Docker
- **Stap 1: Controleer hardwareVirtualisatie**

Open taakbeheer. Kies Prestaties, processor en controleer of virtualisatie ingeschakeld is.

<img width="600" height="340" alt="virtualisatieAan" src="https://github.com/user-attachments/assets/318a96b5-06fa-47d1-965a-8a2717e9fee2" />

- **Stap 2: intalleer, controleer, en update wsl**

Open windows terminal of PowerShell. Om wsl te installeren doe: `wsl --install`
