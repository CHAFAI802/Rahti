00 — PROJECT VISION
Système logiciel de gestion et d'exploitation des capsules de repos RAHTI
Métadonnée	Valeur
Identifiant	DOC-00
Document	PROJECT VISION
Projet	RAHTI — راحتي
Version	1.0
Statut	VALIDATED
Date de validation	17 décembre 2026
Propriétaire du document	À définir
1. Objet du document
Le présent document définit la vision générale du projet logiciel RAHTI, destiné à la gestion et à l'exploitation d'un réseau de capsules individuelles de repos implantées dans des stations-service.

Il constitue le document de référence initial pour les phases d'analyse, de spécification, de conception, de développement, de vérification et de déploiement du système.

Il définit notamment :
- le contexte commercial du projet ;
- la finalité et les objectifs du système logiciel ;
- les catégories d'utilisateurs et les acteurs concernés ;
- les grandes capacités fonctionnelles attendues ;
- le périmètre général du logiciel ;
- les principes directeurs de sa conception ;
- les contraintes générales à prendre en compte ;
- les perspectives d'évolution.
Ce document exprime une vision globale. Il ne constitue ni une spécification fonctionnelle détaillée, ni une architecture technique détaillée, ni un contrat d'interface avec les équipements physiques.

Les caractéristiques précises seront définies dans les documents spécialisés.
2. Contexte du projet
2.1 Contexte commercial
Le projet RAHTI consiste à créer et exploiter un service de repos individuel destiné aux voyageurs.

Le service repose sur l'installation de capsules individuelles dans des stations-service situées le long de l'autoroute Est-Ouest en Algérie.

Les capsules doivent offrir aux voyageurs un espace individuel, confortable, accessible et adapté à des périodes de repos de durées flexibles.

Le modèle économique envisagé repose sur les principes suivants :
- l'entreprise porte le projet ;
- l'entreprise finance les installations ;
- l'entreprise possède les capsules ;
- l'entreprise assure l'exploitation commerciale du service ;
- Naftal est le partenaire d'implantation envisagé pour accueillir les installations dans ses stations-service, sous réserve des accords nécessaires.
Le projet commencera par une installation pilote composée de quatre capsules. Cette installation doit permettre de valider le fonctionnement commercial, technique et opérationnel du service.

Cette première expérience doit fournir les éléments nécessaires à une éventuelle extension progressive vers d'autres stations.
2.2 Nécessité d'un système logiciel
L'exploitation commerciale de plusieurs capsules nécessite une gestion coordonnée des réservations, des disponibilités, des paiements, des accès et des opérations quotidiennes.

Une gestion exclusivement manuelle deviendrait rapidement difficile à maintenir dès que le nombre de capsules et de stations augmenterait.

Le projet nécessite donc un système logiciel capable de centraliser la gestion de l'activité tout en assurant les interactions nécessaires avec les équipements physiques.

Le système devra être conçu dès le départ pour accompagner le développement du réseau, sans imposer une reconstruction complète lors du passage de la station pilote à plusieurs installations.
3. Vision du produit
3.1 Vision générale
Concevoir un système logiciel professionnel, fiable, sécurisé et évolutif permettant de gérer et d'automatiser l'exploitation commerciale et opérationnelle d'un réseau de capsules individuelles de repos.

Le système devra permettre à l'entreprise de superviser son activité, de gérer ses installations, de contrôler les opérations et de disposer d'une vision précise de son exploitation.

Il devra également faciliter l'accès des voyageurs au service et garantir une expérience d'utilisation simple et cohérente.
3.2 Finalité
Le logiciel RAHTI ne doit pas être considéré comme une simple application de réservation. Il constitue le système de gestion et d'exploitation de l'activité commerciale.

Sa responsabilité couvre la coordination entre :
1. les clients et les services proposés ;
2. les réservations et les disponibilités ;
3. les transactions financières ;
4. les capsules et les dispositifs de contrôle ;
5. les opérations réalisées sur les installations ;
6. les responsables et les équipes d'exploitation ;
7. les différentes stations composant le réseau.
4. Objectifs du projet
4.1 Objectifs commerciaux
Le système doit contribuer à :
- rendre le service accessible aux voyageurs ;
- faciliter l'utilisation des capsules ;
- permettre une exploitation commerciale structurée ;
- assurer le suivi des revenus ;
- réduire les interventions manuelles inutiles ;
- faciliter l'ouverture de nouvelles installations ;
- donner à l'entreprise une vision consolidée de son activité.
4.2 Objectifs opérationnels
Le système doit permettre :
- de connaître l'état de chaque capsule ;
- de connaître les disponibilités, selon les informations effectivement remontées par le système ;
- d'organiser les réservations et les utilisations sans réservation préalable ;
- de contrôler les périodes d'utilisation ;
- d'organiser les opérations de nettoyage ;
- de suivre les interventions de maintenance ;
- de détecter et de signaler les incidents ;
- de contrôler les opérations quotidiennes ;
- de conserver l'historique des événements importants.
4.3 Objectifs techniques
Le logiciel devra être :
- modulaire ;
- évolutif ;
- sécurisé ;
- maintenable ;
- testable ;
- documenté ;
- interopérable avec différents équipements ;
- adaptable à plusieurs configurations d'installation.
Les choix technologiques devront répondre aux besoins réels du projet et ne pas être imposés prématurément.
5. Acteurs du système
Les principales catégories d'acteurs identifiées sont les suivantes.
5.1 Client
Personne utilisant le service de repos.

Le client doit pouvoir accéder aux informations nécessaires à l'utilisation du service et effectuer les opérations autorisées par le système.

Les parcours clients, les canaux de réservation et les modalités détaillées d'utilisation seront définis dans les spécifications fonctionnelles.
5.2 Administrateur de l'entreprise
Personne disposant des autorisations nécessaires à l'administration générale du système.

Il peut notamment gérer les paramètres généraux, les comptes autorisés et les différentes installations selon ses permissions.
5.3 Responsable d'exploitation
Personne chargée de superviser l'activité commerciale et opérationnelle.

Il doit disposer des informations nécessaires au suivi des capsules, des réservations, des paiements et des incidents.
5.4 Personnel opérationnel
Personnel chargé des opérations sur les installations.

Ses interventions peuvent notamment concerner :
- le nettoyage ;
- la préparation des capsules ;
- les vérifications opérationnelles ;
- la maintenance ;
- le traitement des incidents.
5.5 Partenaire d'implantation
Partenaire accueillant les installations dans ses infrastructures.

Le système pourra prévoir des fonctionnalités de consultation ou de suivi adaptées à ses responsabilités contractuelles. Les droits exacts de cet acteur restent à définir.
5.6 Services externes
Le système pourra interagir avec différents services externes, notamment :
- les prestataires de paiement ;
- les services de notification ;
- les services de communication ;
- les éventuels systèmes partenaires.
Les intégrations nécessaires seront identifiées dans les spécifications correspondantes.
6. Grandes capacités fonctionnelles attendues
Cette section identifie les principaux domaines fonctionnels du futur logiciel. Elle ne constitue pas encore une spécification détaillée de leurs fonctionnalités.
6.1 Gestion des installations
Le système devra permettre de représenter et de gérer les différentes installations.

Chaque installation devra être associée à une station et contenir les équipements qui lui sont rattachés.

La gestion devra être suffisamment flexible pour prendre en charge plusieurs stations et plusieurs configurations.
6.2 Gestion des capsules
Le système devra permettre d'identifier chaque capsule et de suivre son état opérationnel.

Les états devront notamment permettre de distinguer une capsule :
- disponible ;
- réservée ;
- en cours d'utilisation ;
- en attente de nettoyage ;
- en nettoyage ;
- en maintenance ;
- hors service.
La liste définitive des états et les règles de transition seront définies ultérieurement.
6.3 Gestion des réservations
Le système devra prendre en charge les utilisations avec réservation préalable ainsi que les utilisations sans réservation préalable.

Il devra assurer la cohérence entre les réservations, les disponibilités, les périodes d'utilisation et les contraintes opérationnelles.
6.4 Gestion des tarifs
Le système devra permettre de configurer les tarifs applicables aux différentes durées d'utilisation.

Il devra également permettre une évolution de la politique tarifaire sans nécessiter de modification du code métier.

Les règles de tarification seront définies dans une spécification dédiée.
6.5 Gestion des paiements
Le système devra permettre de suivre les paiements associés aux utilisations du service.

Il devra notamment assurer la traçabilité des transactions, leur état et leur association avec les opérations commerciales correspondantes.

Les moyens de paiement et les prestataires seront définis après analyse des contraintes du marché algérien.
6.6 Gestion des accès
Le système devra permettre de contrôler l'accès des clients aux capsules selon les droits et les conditions d'utilisation applicables.

La vision prévoit la prise en charge de deux mécanismes d'identification et d'accès :
- un accès au moyen d'un QR Code ;
- un accès au moyen d'un code personnel.
Ces deux mécanismes sont retenus au niveau de la vision du produit. Leurs modalités de fonctionnement, leur éventuelle utilisation simultanée et les dispositifs physiques nécessaires seront précisés dans les spécifications fonctionnelles et techniques.

Le contrôle d'accès devra être coordonné avec l'état de réservation et les périodes d'utilisation.
6.7 Gestion des équipements et communications
Le logiciel devra disposer de mécanismes permettant de communiquer avec les équipements physiques.

Il devra notamment permettre de transmettre les commandes autorisées et de recevoir les informations nécessaires à la supervision.

La nature des équipements, les protocoles de communication, les commandes disponibles et les responsabilités respectives du système central, de la borne locale et des capsules seront précisés dans les documents techniques.
6.8 Gestion du nettoyage et de la maintenance
Le système devra intégrer les opérations nécessaires au maintien des capsules en état d'exploitation.

Il devra permettre de suivre les interventions, leur attribution, leur réalisation et leur historique.
6.9 Gestion des incidents
Le système devra permettre de détecter, enregistrer et suivre les incidents susceptibles d'affecter l'exploitation.

Il devra conserver les informations nécessaires à leur analyse et à leur résolution.
6.10 Administration et supervision
Le système devra proposer un espace d'administration permettant de superviser l'activité.

Les responsables devront pouvoir consulter les informations correspondant à leurs autorisations.
6.11 Rapports et indicateurs
Le système devra permettre de produire des informations utiles à la gestion commerciale et opérationnelle.

Ces informations pourront notamment concerner :
- le taux d'utilisation des capsules ;
- les périodes de disponibilité et d'indisponibilité ;
- les réservations ;
- les revenus ;
- les paiements ;
- les interventions ;
- les incidents ;
- les performances des différentes installations.
7. Périmètre général du système logiciel
Le système RAHTI est envisagé comme un ensemble de composants logiciels collaborant pour assurer l'exploitation du service.
7.1 Système central de gestion
Le système central constitue le point de gestion général de l'activité.

Il devra assurer notamment :
- la gestion des installations ;
- la gestion des clients ;
- la gestion des réservations ;
- la gestion commerciale ;
- la gestion des utilisateurs et des permissions ;
- la supervision générale ;
- la consolidation des données ;
- les rapports et les statistiques.
Il devra être conçu pour gérer plusieurs stations.
7.2 Borne locale RAHTI
L'architecture de RAHTI intégrera un dispositif informatique local, désigné borne locale RAHTI.

Cette borne assurera la communication et la coordination avec les capsules ainsi que la liaison avec le système central.

Ses responsabilités générales comprendront notamment :
- la communication avec les capsules ;
- la transmission des commandes autorisées ;
- la récupération et la transmission des états des capsules ;
- la coordination des opérations locales relevant de son périmètre ;
- l'échange d'informations avec le système central RAHTI via Internet.
La borne locale est retenue comme principe d'architecture. Son matériel, son système d'exploitation, les protocoles utilisés, les règles de fonctionnement en cas de perte de connexion et la répartition détaillée des responsabilités seront définis dans les documents d'architecture et les contrats techniques.
7.3 Équipements physiques connectés
Le logiciel devra pouvoir interagir avec les équipements physiques nécessaires à l'exploitation.

Ces équipements pourront comprendre :
- les capsules ;
- les bornes et dispositifs de service ;
- les dispositifs de contrôle d'accès ;
- les dispositifs de détection et de remontée d'informations ;
- les équipements de communication.
Les détails de leur fonctionnement physique et électronique ne relèvent pas directement de ce document.

Leur intégration logicielle devra néanmoins être prise en compte dès la conception générale du système.
8. Principes directeurs de conception
Les principes suivants guideront les décisions d'architecture et de développement.
8.1 Indépendance vis-à-vis des fabricants
Le système logiciel ne devra pas être conçu exclusivement pour un fabricant particulier de capsules.

Dans la mesure où les équipements proposent des interfaces compatibles avec les besoins du système, il devra être possible d'intégrer différents modèles ou fournisseurs sans reconstruire l'ensemble du logiciel.
8.2 Séparation des responsabilités
Les responsabilités du système central, de la borne locale et des capsules devront être clairement séparées.

Cette séparation devra éviter les dépendances techniques inutiles et faciliter la maintenance.
8.3 Évolutivité
Le système devra être conçu pour évoluer :
- d'une station pilote à plusieurs stations ;
- de quatre capsules initiales à un parc plus important ;
- d'une exploitation simple à une exploitation multi-sites ;
- d'une première version fonctionnelle à des fonctionnalités plus avancées.
8.4 Fiabilité opérationnelle
Le logiciel devra prendre en compte les contraintes d'une exploitation réelle.

Les erreurs de communication, les interruptions de connexion, les équipements indisponibles et les incidents opérationnels devront faire partie des scénarios de conception et de test.
8.5 Sécurité
La sécurité devra être prise en compte dès la conception.

Elle concernera notamment :
- l'authentification ;
- les autorisations ;
- les communications ;
- la protection des données ;
- la traçabilité des opérations ;
- la protection contre les accès non autorisés.
8.6 Maintenabilité
Le logiciel devra être organisé de manière à faciliter la compréhension, la correction et l'évolution de son code.

L'architecture, les interfaces et les responsabilités des composants devront être documentées.
8.7 Traçabilité
Les opérations importantes devront laisser des traces exploitables.

Le système devra notamment permettre de retrouver les événements liés aux réservations, aux paiements, aux accès, aux équipements et aux interventions.
8.8 Simplicité d'exploitation
Les interfaces destinées aux clients et au personnel devront être adaptées à leurs usages respectifs.

La complexité technique interne ne devra pas se traduire par une complexité inutile pour les utilisateurs.
9. Contraintes et environnement du projet
La conception devra tenir compte des caractéristiques particulières du projet.
9.1 Environnement géographique et commercial
Le projet est destiné à être exploité en Algérie, dans des stations-service situées sur l'autoroute Est-Ouest.

Les contraintes locales concernant les moyens de paiement, les communications, les infrastructures disponibles et les obligations réglementaires devront être étudiées.
9.2 Connectivité
Les installations devront être conçues en tenant compte des éventuelles interruptions de connexion Internet.

Les conséquences d'une interruption sur les réservations, les accès, les paiements et la supervision devront être analysées et traitées dans l'architecture détaillée.
9.3 Dépendance aux équipements physiques
Le logiciel dépendra des possibilités offertes par les équipements sélectionnés.

Les interfaces disponibles, les protocoles, les commandes autorisées et les informations accessibles devront être documentés avant leur intégration.
9.4 Déploiement progressif
Le système devra permettre de commencer avec une installation pilote de quatre capsules.

Les choix d'architecture devront toutefois éviter de limiter inutilement son évolution vers un réseau plus important.
10. Limites de la vision logicielle
Le projet logiciel couvre la gestion et l'exploitation informatisée du service.

Les activités suivantes constituent des domaines connexes qui ne sont pas directement traités par le présent document :
- la conception mécanique des capsules ;
- la fabrication des capsules ;
- la conception détaillée des installations électriques ;
- la conception des systèmes physiques de ventilation et de climatisation ;
- la construction des infrastructures d'accueil ;
- les négociations commerciales et contractuelles avec les partenaires.
Ces domaines doivent néanmoins fournir au logiciel les contraintes et interfaces nécessaires à son intégration.
11. Critères généraux de réussite
Le projet logiciel sera considéré comme répondant à sa vision lorsqu'il permettra :
1. de gérer une installation pilote de quatre capsules dans des conditions réelles d'exploitation ;
2. de gérer les capsules et leurs états opérationnels ;
3. d'assurer la cohérence des réservations et des utilisations ;
4. de suivre les paiements associés au service ;
5. de contrôler les accès selon les règles définies ;
6. de superviser les équipements et les incidents ;
7. de faciliter les opérations de nettoyage et de maintenance ;
8. de fournir des informations fiables pour le suivi commercial ;
9. de supporter l'ajout de nouvelles installations sans refonte générale ;
10. d'être maintenu et développé dans des conditions professionnelles.
Les indicateurs quantitatifs, les seuils de performance et les critères détaillés d'acceptation seront établis dans les documents dédiés.
12. Perspectives d'évolution
La première version du logiciel devra répondre aux besoins réels de l'installation pilote.

L'architecture devra cependant permettre d'envisager les évolutions suivantes :
- la multiplication des stations ;
- l'augmentation du nombre de capsules ;
- la gestion centralisée de l'ensemble du réseau ;
- l'extension des moyens de réservation et de paiement ;
- l'amélioration de l'automatisation ;
- l'intégration de nouveaux fabricants et équipements ;
- le développement de fonctionnalités avancées d'analyse ;
- la mise en place de nouvelles catégories de services.
Ces perspectives constituent des orientations architecturales et ne signifient pas que toutes ces fonctionnalités devront être développées dans la première version.
13. Points restant à préciser
Les sujets suivants nécessitent des décisions ou des études spécifiques dans les documents ultérieurs :
ID	Sujet	Document ou phase concerné
V01	Canaux de réservation et parcours clients	Spécifications fonctionnelles
V02	Politique tarifaire détaillée	Spécifications commerciales et fonctionnelles
V03	Moyens de paiement et prestataires disponibles	Analyse des intégrations
V04	Matériel et système d'exploitation de la borne locale	Architecture système
V05	Protocoles de communication entre la borne et les capsules	Architecture réseau et contrats techniques
V06	Fonctionnement en cas de perte d'Internet	Architecture système
V07	Interfaces disponibles sur les capsules sélectionnées	Analyse des équipements
V08	Gestion détaillée des utilisateurs et permissions	Spécifications fonctionnelles
V09	Politique de conservation et de protection des données	Sécurité et conformité
V10	Indicateurs et objectifs mesurables	Critères d'acceptation
V11	Modalités détaillées d'utilisation du QR Code et du code personnel	Spécifications fonctionnelles et techniques
V12	Droits et périmètre d'accès du partenaire d'implantation	Spécifications fonctionnelles et organisationnelles
Ces sujets ne constituent pas des défauts du présent document. Ils correspondent à des éléments qui seront traités dans les phases appropriées.
14. Relation avec les documents suivants
Ce document constitue la référence de départ pour les documents du projet RAHTI.

Les documents suivants devront détailler progressivement les éléments identifiés ici :
- 01_PROJECT_SCOPE.md : périmètre fonctionnel et limites du projet ;
- 02_BUSINESS_REQUIREMENTS.md : besoins commerciaux et opérationnels ;
- 03_FUNCTIONAL_REQUIREMENTS.md : exigences fonctionnelles ;
- 04_NON_FUNCTIONAL_REQUIREMENTS.md : exigences de qualité et contraintes non fonctionnelles.
Les documents d'architecture et les spécifications techniques seront élaborés après validation du cadrage et analyse des exigences.

Toute décision technique devra être cohérente avec la vision définie dans ce document ou faire l'objet d'une décision formellement documentée si elle conduit à faire évoluer cette vision.
15. Historique des versions
Version	Date	Description	Statut
0.1	17/12/2026	Première rédaction de la vision générale du projet	DRAFT — EN REVUE
1.0	17/12/2026	Intégration des décisions R01 à R04 et validation formelle de la vision	VALIDATED
16. Validation du document

| Élément | Valeur |
|---|---|
| Version validée | 1.0 |
| Statut | VALIDATED |
| Date de validation | 17/12/2026 |
| Revue globale | Terminée |

### 16.1 Décisions validées et intégration

Les décisions suivantes ont été examinées et validées au cours de l'élaboration de la vision du projet.

| Référence | Décision validée | Intégration dans le document |
|---|---|---|
| R01 | Identité du projet : RAHTI (راحتي) | En-tête, sections 1 et 2 |
| R02 | Installation pilote initiale de quatre capsules | Sections 2.1, 8.3, 9.4 et 11 |
| R03 | Architecture intégrant une borne informatique locale RAHTI | Sections 6.7 et 7.2 |
| R04 | Accès client par QR Code et code personnel | Section 6.6 |

Les quatre décisions R01 à R04 sont validées et intégrées dans le présent document. Le tableau ci-dessus assure leur traçabilité documentaire.

### 16.2 Portée de la validation

La validation de ce document signifie que la vision générale, les objectifs, le périmètre conceptuel et les principes directeurs sont acceptés comme références pour la suite du projet.

Elle ne signifie pas que les choix fonctionnels et techniques encore ouverts sont définitivement arrêtés. Ceux-ci devront être spécifiés, examinés et validés dans les documents qui leur sont consacrés.
