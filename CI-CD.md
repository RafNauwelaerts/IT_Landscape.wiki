# Wat is CI/CD

CI/CD staat voor continuous integration en continuous deployment. Het is een manier om software automatisch te testen en te updaten.

## CI: continuous integration

Continuous integration gaat in effect tijdens development, wanneer developers hun code naar een repository, zoals GitHub, sturen. Een CI-systeem zal dan automatisch dingen uitvoeren op deze code. Dit kunnen tests zijn of dingen zoals een docker image automatisch maken.

## CD: continuous deployment

Als de tests in continuous integration slagen, kan het systeem overgaan naar de continuous deployment. Dit wil zeggen dat de applicatie automatisch wordt klaargezet voor deployment en dan kan worden gestuurd naar productie.

# Voordelen CI/CD

Door de automatisering van CI/CD kan development veel efficiënter gaan. Manuele tests doen kan lang duren, dus met een CI/CD-systeem worden de standaardtests automatisch gedaan en neemt dit veel minder tijd. Ook kan dit systeem fouten voorkomen of vroeger ontdekken. Omdat de testen vanzelf worden uitgevoerd, is het niet mogelijk dat een developer vergeet testen te doen en zo een bug mist. Een CI/CD-systeem zorgt ook voor een consistent proces. Elke versie van je applicatie wordt op dezelfde manier getest en gedeployed.

# Installatie van CI/CD-pipeline

Om een CI-pipeline aan te maken, kunnen we gebruikmaken van GitHub. GitHub Actions maken het mogelijk om automatisch een image te maken van de applicatie in de repository. Hier is hoe dat werkt:

## -1 Zet een applicatie in GitHub

Begin met de code van je applicatie in een GitHub-repository te zetten, dan kunnen we gebruikmaken van GitHub Actions.

<img width="1162" height="562" alt="first commits" src="https://github.com/user-attachments/assets/c3c9584c-b478-461b-a58e-de5ede9a603e" />

-2 voeg een nieuwe GitHub Action toe

Ga naar het tabblad voor actions en klik op set up a workflow yourself:

<img width="1198" height="387" alt="set up workflow" src="https://github.com/user-attachments/assets/54e849d1-b0d0-4383-858f-444b34e6395b" />

Dit is het document dat we gaan toevoegen:

```

# This workflow uses actions that are not certified by GitHub.

# They are provided by a third-party and are governed by

# separate terms of service, privacy policy, and support

# documentation.

# GitHub recommends pinning actions to a commit SHA.

# To get a newer version, you will need to update the SHA.

# You can also reference a tag or branch, but the action may change without warning.

name: Publish Docker image

on:

  main:

    types: [published]

jobs:

  push_to_registry:

    name: Push Docker image to Docker Hub

    runs-on: ubuntu-latest

    permissions:

      packages: write

      contents: read

      attestations: write

      id-token: write

    steps:

      - name: Check out the repo

        uses: actions/checkout@v6

      - name: Log in to Docker Hub

        uses: docker/login-action@f4ef78c080cd8ba55a85445d5b36e214a81df20a

        with:

          username: ${{ secrets.DOCKER_USERNAME }}

          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Extract metadata (tags, labels) for Docker

        id: meta

        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7

        with:

          images: my-docker-hub-namespace/my-docker-hub-repository

      - name: Build and push Docker image

        id: push

        uses: docker/build-push-action@3b5e8027fcad23fda98b2e3ac259d8d67585f671

        with:

          context: .

          file: ./Dockerfile

          push: true

          tags: ${{ steps.meta.outputs.tags }}

          labels: ${{ steps.meta.outputs.labels }}

      - name: Generate artifact attestation

        uses: actions/attest@v4

        with:

          subject-name: index.docker.io/my-docker-hub-namespace/my-docker-hub-repository

          subject-digest: ${{ steps.push.outputs.digest }}

          push-to-registry: true

```

Zorg ervoor dat 'on: main' overeenkomt met de branch waarvoor je images wilt maken. In dit geval is dat de main branch.

<img width="1012" height="765" alt="workflow file added" src="https://github.com/user-attachments/assets/974f9a97-5785-4e12-8117-9bfa6117ab22" />

-3 Controleer de workflow

Nu zou er in de pagina actions een "run" zichtbaar moeten zijn:

<img width="1230" height="385" alt="git workflow image loading" src="https://github.com/user-attachments/assets/c197a340-b082-4002-86ad-f31c9f57fc0f" />

Er is ook een package zichtbaar op de startpagina van de repository:

<img width="1542" height="667" alt="image" src="https://github.com/user-attachments/assets/727ed672-2794-4d52-a8fb-61a3173459cf" />

-4 De image pullen

In deze package kun je zien hoe je de image rechtstreeks kan pullen met Docker. In mijn geval is dat: 

```

docker pull ghcr.io/rafnauwelaerts/it_landscape:sha256-fbf832f23870ad17e882ca20522a486ae60619fb684ea41eeb83af97b66189a6

```





