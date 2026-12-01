## Salut, moi c'est Alexandre

Je suis développeur MuleSoft chez CGI, à Lyon. J'ai passé ces quatre dernières années en mission chez Cegid à construire et remettre d'aplomb des API MuleSoft, côté DataWeave comme côté CI/CD. À côté, je fais pas mal de Java / Spring Boot et d'Angular.

Avant ça, j'ai été menuisier ébéniste pendant neuf ans. Je me suis reconverti en 2021 et je n'ai pas regretté.

Je suis certifié MuleSoft Developer (MCD), et en ce moment je suis ouvert à une nouvelle mission ou à une nouvelle opportunité.

### Mon parcours, en diagramme d'états

```mermaid
stateDiagram-v2
    state "Dinosaure" as Dino
    state "Menuisier ébéniste" as Menuisier
    state "Reconversion à la Wild Code School" as WCS
    state "CGI, en mission chez Cegid" as CGI {
        state "Alternance Wild Code School" as Alternant
        state "Alternance OpenClassrooms" as Master
        state "Développeur MuleSoft" as Dev
        Alternant : Concepteur développeur d'application
        Master : Master Full-Stack Java / Angular
        Dev : Certification MuleSoft MCD
        [*] --> Alternant
        Alternant --> Master : 2023
        Master --> Dev : 2024
    }
    state "Prochaine mission" as Next
    Menuisier : Neuf ans de mobilier sur mesure
    WCS : Formation Java / Angular
    WCS : Stage dev mobile chez Quarz

    [*] --> Dino : il y a 65 millions d'années
    Dino --> Menuisier : 2011
    Menuisier --> WCS : 2021
    WCS --> CGI : 09/2022
    CGI --> Next : 11/2026
    Next --> [*] : on en parle ?
```

### Ce sur quoi je travaille

**[Inventaire des flux MuleSoft](https://alexandremazoyer.com/projets/cartographie-flux-mulesoft)**
Une appli qui cartographie toute une architecture d'intégration, pour savoir en un clic ce qui casse si on modifie une API. Je l'ai lancée de ma propre initiative, et je la fais évoluer pour qu'elle s'adapte à n'importe quelle architecture MuleSoft. Java, Spring Boot, Angular, API Anypoint Platform. Il y a une vidéo de démo sur la fiche.

**[Mystery Query](https://alexandremazoyer.com/projets/mystery-query)**
Un jeu d'enquête pour apprendre le SQL : on écrit de vraies requêtes pour trouver le coupable, et quand une requête est fausse, le jeu explique pourquoi. Il est en ligne sur [mysteryquery.fr](https://mysteryquery.fr/).

**[Outil de chiffrement](https://alexandremazoyer.com/projets/outil-chiffrement-donnees)**
Une petite appli Windows en C# autour du secure-properties-tool de MuleSoft, pour chiffrer et déchiffrer sans passer par la ligne de commande.

La plupart de mes dépôts sont privés, mais chaque projet est présenté sur mon portfolio avec des captures.

### Pour me joindre

- Portfolio : [alexandremazoyer.com](https://alexandremazoyer.com/)
- LinkedIn : [Alexandre Mazoyer](https://www.linkedin.com/in/alexandre-mazoyer-1583b2114/)
- Ou directement via le [formulaire de contact](https://alexandremazoyer.com/contact)

*English and Japanese versions of my portfolio are available on the site.*
