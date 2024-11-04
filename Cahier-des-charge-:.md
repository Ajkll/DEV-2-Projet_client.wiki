Cahier des Charges Demande de M. Scott
1. Présentation du client

Monsieur Scott D. est enquêteur dans un commissariat. Il travaille dans un service spécialisé dans les enquêtes criminelles. De ce fait, M. Scott évolue dans un environnement basé sur un ordre hiérarchique strict. Les supérieurs de son service sont soumis au secret professionnel. Mon client collabore directement avec les hautes institutions de justice de notre pays.
2. Intervenants

Le particulier Jacobs A., informaticien en formation, est le prestataire pour le client, Monsieur Scott D.
3. Présentation et objectif du projet

M. Scott, en sa qualité d'enquêteur, évolue dans un environnement où les informations sont souvent dispersées entre dossiers papier et fichiers informatiques, avec des formats de documents variés.

Le projet de M. Scott D. consiste donc en la création d'un logiciel de gestion des enquêtes criminelles, visant à centraliser et organiser en toute sécurité les informations pertinentes et souvent sensibles pour chaque affaire. Ce système permettrait de regrouper, dans un tableau de bord unique, les détails de chaque dossier : suspects, témoins, preuves, rapports, alibis et autres informations essentielles (voir section des demandes fonctionnelles). L'outil faciliterait la consultation et la mise à jour des données pour suivre le déroulement des enquêtes de manière structurée et rapide.

L’objectif est d’offrir un accès immédiat aux informations clés et la possibilité de générer des rapports automatiques, des points essentiels pour le client. Le logiciel aidera également à organiser et analyser des dossiers parfois interconnectés, en reliant automatiquement des éléments communs entre plusieurs affaires. Les données doivent donc être appropriées pour le travail du client.
4. Utilisateurs et confidentialité

Les utilisateurs ciblés par le projet sont principalement les enquêteurs criminels du commissariat, y compris le client, pour qui le logiciel servira d'outil de gestion centralisée des dossiers. Ces enquêteurs auront un accès complet aux dossiers en écriture et en lecture, incluant l’ajout, la modification et l’archivage de preuves, de suspects et de témoignages, avec une traçabilité détaillée de chaque action.

Les supérieurs hiérarchiques, comme les chefs de section ou les directeurs, seront également utilisateurs du système, mais avec un accès en lecture seule. Ils pourront consulter l’avancement global des enquêtes pour faciliter la prise de décisions et les suivis, sans interférer dans les détails de l’investigation.

Enfin, des experts externes, tels que les légistes ou les analystes, auront un accès restreint. Un légiste pourra uniquement consulter des rapports d’autopsie sans voir l’intégralité des informations du dossier, garantissant une compartimentation stricte des données en fonction des besoins de chaque utilisateur et de la sécurité des informations sensibles.
6. Demandes fonctionnelles

b. Tableau de bord centralisé des enquêtes :

    Utilisation appropriée de classes pour centraliser dans une architecture orientée objet toutes les informations.
    Chaque dossier doit contenir plusieurs sections modulaires, incluant des champs spécifiques pour :
        Suspects : Nom, prénom, alias, âge, description physique, liens avec d’autres dossiers.
        Témoins : Informations d’identité, témoignages enregistrés (format texte/audio).
        Preuves : Description, type (photo, document, vidéo), date de saisie, lien vers l’affaire.
        Rapports : Synthèse des informations collectées, observations et hypothèses, accessibles uniquement aux enquêteurs principaux.
        Alibis et contre-enquêtes : Lien vers les témoignages et preuves associés à un alibi, avec statut d'authenticité.

c. Historique et traçabilité des modifications

d. Recherche avancée et filtrage par critères

    Le point c et d nécessiteraient idéalement une base de données.

e. Automatisation et génération de rapports

f. Visualisation en temps réel de l'état des enquêtes

    Basé sur les classes définies.

g. Connexion logique entre dossiers pour aider à la résolution de celles-ci
5. Contraintes

    Sécurité : Les accès restreints seront conformes aux demandes du client :
        Enquêteurs : Accès total.
        Supérieur du client : Accès en lecture seule sur l'ensemble des données applicatives.
        Prestataires externes : Accès limités au minimum pour accomplir leurs fonctions.
        Autres : Aucun accès, les données sont confidentielles au service et leur manipulation est à la discrétion exclusive du client et de ses supérieurs.
        Interface CRUD (back-end approprié) avec contrôle de l'utilisateur sur ces points.
    Légal : Les données du client sont confidentielles et nécessitent une manipulation sûre et protégée. La protection des données personnelles et sensibles est essentielle.
    Ergonomie :
        Le client souhaite une interface utilisateur simple et intuitive.
        Le client souhaite une navigation fluide pour ses utilisateurs.
        Contrôle d'accès.

Mr. Scott souhaite que l'application soit codée en Python, avec une architecture modulaire permettant sa modification et sa pérennité dans le temps.
6. Informations manipulées

Les informations manipulées dans ce logiciel concernent l’intégralité des données liées aux enquêtes criminelles en cours ou passées. Elles incluent, mais ne se limitent pas à :

    Dossiers d’affaires : Identifiants des affaires, descriptions des crimes, dates, et statuts.
    Suspects et témoins : Informations d'identité, antécédents judiciaires, alibis, relations et liens avec d’autres affaires.
    Preuves : Évidences physiques, photographies, résultats d’analyse en laboratoire, rapports d'autopsie, et autres preuves techniques.

7. Planning

La démarche agile a été privilégiée par le client, permettant une flexibilité et des ajustements rapides en fonction des retours.
Une première version totalement fonctionnelle est attendue dans un délai de 3 à 4 mois.
Les sprints seront d’une durée d'une semaine.
Un MVP sera donc présenté au client dans la première semaine.
8. MVP

Le MVP consiste en une version initiale permettant de centraliser les dossiers d'enquêtes et de gérer de manière simple les suspects et les preuves, avec une interface intuitive pour une consultation rapide.
9. Budget

Le budget proposé est établi en fonction des demandes spécifiques de M. Scott. Les honoraires sont basés sur un modèle de rémunération par fonctionnalité ajoutée. Voici le détail :

    Honoraires : Entre 100 et 200 euros par ajout complet et fonctionnel, chaque fonctionnalité étant définie en amont comme « ajout complet » par accord entre le prestataire et le client.
    Estimation initiale : Un budget progressif, évoluant en fonction de chaque sprint et des ajustements nécessaires.

Ce modèle permet au client de gérer les coûts de manière progressive et d'évaluer le besoin.

Note: mis en page et correction orthographique par chatgpt.