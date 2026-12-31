# RAHTI — Architecture du système logiciel

| Élément | Valeur |
|---|---|
| Projet | RAHTI (راحتي) |
| Document | `05_SYSTEM_ARCHITECTURE.md` |
| Identifiant | ARCH-01 |
| Version | 0.1 |
| Statut | DRAFT — À EXAMINER |
| Date | 29/12/2026 |
| Nature | Première proposition de structure logicielle du MVP |
| Références amont | `00_PROJECT_VISION.md` à `04_NON_FUNCTIONAL_REQUIREMENTS.md` — documents validés |

---

## 1. Objet du document

Ce document définit une première proposition d'architecture du système logiciel RAHTI pour son MVP.

Il répond à une question unique :

**Comment construire et organiser le côté logiciel de RAHTI afin de satisfaire les exigences et décisions déjà validées, tout en permettant l'extension du système et la préservation de ses performances ?**

Il ne reformule pas les besoins, les règles métier ou les exigences fonctionnelles et non fonctionnelles. Ces éléments restent définis dans les documents de référence. Le présent document les utilise pour concevoir l'organisation logicielle : parties du logiciel, composants, responsabilités, frontières, dépendances et collaborations.

La conception porte sur la structure logique du logiciel. Elle ne choisit pas les technologies, le matériel, les protocoles de communication, le modèle de données, les API détaillées ou les modalités physiques de déploiement.

Cette version est une proposition soumise à examen. Les éléments présentés ne deviennent des décisions d'architecture validées qu'après acceptation explicite.

## 2. Objectifs architecturaux prioritaires

Les objectifs ci-dessous doivent guider les arbitrages de conception dès le début du chantier.

### 2.1 Capacité d'extension

L'architecture doit permettre de faire évoluer RAHTI au-delà de son périmètre initial de déploiement, sans devoir reconstruire le logiciel ni remettre en cause ses fondations.

Elle doit éviter de rendre la structure logicielle dépendante :
- d'une seule station ;
- d'un nombre fixe de stations ;
- des quatre capsules prévues pour l'installation pilote ;
- d'un nombre fixe de capsules par station ;
- d'une seule configuration d'équipements compatibles ;
- d'une organisation opérationnelle temporaire propre au pilote.

L'architecture doit permettre d'ajouter des stations et des capsules, de faire évoluer les capacités du système et d'intégrer de nouveaux équipements compatibles en limitant les modifications aux parties concernées.

Cette capacité d'extension ne signifie pas que toutes les fonctions futures doivent être développées dans le MVP. Elle signifie que la structure initiale ne doit pas créer de verrouillage injustifié.

### 2.2 Capacité de performance et de montée en charge

L'architecture doit être conçue pour conserver des performances acceptables lorsque le volume d'activité augmente.

La conception doit prendre en compte dès le MVP :
- l'augmentation du nombre de stations et de capsules ;
- l'augmentation du nombre de clients et d'opérations simultanées ;
- l'augmentation des réservations, paiements, sessions et événements ;
- les échanges entre la plateforme centrale et plusieurs environnements locaux ;
- les traitements de supervision, de synchronisation et de reporting ;
- les périodes de forte activité et les traitements consommateurs de ressources.

La structure doit éviter qu'un traitement lourd ou non critique bloque inutilement les opérations essentielles à l'exploitation. Elle doit permettre d'identifier les composants susceptibles de devenir des points de saturation et de faire évoluer leur capacité sans réorganiser l'ensemble du logiciel.

Aucun seuil chiffré de performance ou de capacité n'est fixé dans ce document. Les objectifs mesurables, volumes, temps de réponse et conditions de charge seront définis dans les spécifications et critères de vérification appropriés, conformément au document 04.

### 2.3 Simplicité maîtrisée du MVP

L'architecture doit rester proportionnée au MVP. Elle ne doit pas introduire des composants, des séparations ou des mécanismes complexes sans justification.

La recherche de simplicité ne doit toutefois pas conduire à construire un logiciel indifférencié, difficile à faire évoluer ou dont toutes les responsabilités seraient étroitement liées.

La proposition consiste à établir des frontières logiques claires dès le MVP, tout en laissant ouverte la manière dont les composants seront déployés ou exécutés.

### 2.4 Maintenabilité et maîtrise des dépendances

Chaque composant doit avoir une responsabilité cohérente et identifiable. Les dépendances doivent être explicites et limitées. Une évolution interne à un composant ne doit pas provoquer de modifications généralisées dans les autres composants.

### 2.5 Respect des exigences validées

L'architecture doit réaliser les exigences fonctionnelles et respecter les exigences non fonctionnelles sans réinterpréter les règles métier.

Les documents de référence restent l'autorité pour déterminer ce que le système doit faire. Le présent document détermine uniquement l'organisation logicielle proposée pour le réaliser.

## 3. Références et règles de lecture

La conception s'appuie sur les documents suivants, tous considérés comme validés :

| Référence | Document | Rôle dans la conception |
|---|---|---|
| DOC-00 | `00_PROJECT_VISION.md` | Vision, finalité, objectifs, principes directeurs et orientation d'évolution |
| DOC-01 | `01_PROJECT_SCOPE.md` | Périmètre logiciel et séparation générale entre plateforme centrale, borne locale et équipements |
| DOC-02 | `02_BUSINESS_REQUIREMENTS.md` | Règles et décisions métier qui doivent rester respectées |
| DOC-03 | `03_FUNCTIONAL_REQUIREMENTS.md` | Comportements fonctionnels que les composants doivent prendre en charge |
| DOC-04 | `04_NON_FUNCTIONAL_REQUIREMENTS.md` | Qualités et contraintes auxquelles l'organisation logicielle doit répondre |

Les identifiants `DMB-...`, `FR-...` et `NFR-...` sont les références de traçabilité. Les exigences ne seront pas recopiées dans ce document.

En cas de contradiction entre une proposition architecturale et un document validé, la proposition architecturale doit être corrigée ou soumise à un processus formel de modification des références. Elle ne peut pas modifier implicitement une décision déjà validée.

## 4. Frontières générales du logiciel

La structure proposée distingue trois environnements ou frontières logiques.

### 4.1 Plateforme centrale RAHTI

La plateforme centrale constitue le domaine logiciel de gestion globale du système. Elle héberge les responsabilités communes au réseau RAHTI et celles qui, conformément aux règles métier, doivent rester centralisées.

Son organisation interne doit être modulaire. Les responsabilités fonctionnelles ne doivent pas être confondues dans un bloc unique sans frontières identifiables.

### 4.2 Logiciel local d'une station

Chaque station dispose d'un environnement logiciel local associé à sa borne informatique RAHTI.

Cet environnement assure les responsabilités locales autorisées et l'intermédiation avec les équipements de la station. Il collabore avec la plateforme centrale selon les règles et limites définies dans les documents validés.

La structure logicielle locale doit être reproductible d'une station à l'autre. Elle ne doit pas être conçue comme un logiciel spécifique et différent pour chaque station.

L'organisation locale doit permettre de gérer le nombre de capsules rattachées à la station sans dépendre du nombre initial du pilote.

### 4.3 Équipements des capsules et systèmes externes

Les contrôleurs et équipements des capsules ne sont pas des composants internes du logiciel RAHTI. Ils se situent à sa frontière d'intégration.

Les systèmes externes, tels que les prestataires de paiement ou les services de notification, se situent également à des frontières d'intégration.

Le logiciel RAHTI doit isoler autant que possible les particularités de ces systèmes externes afin d'éviter qu'elles contaminent les responsabilités métier et l'ensemble de l'architecture.

### 4.4 Interfaces destinées aux acteurs

Les interfaces utilisées par les clients, les opérateurs, les employés, les responsables et les administrateurs constituent des points d'accès au logiciel. Elles ne doivent pas porter elles-mêmes les règles métier ni devenir le lieu où se trouvent les traitements centraux.

Le parcours autonome du client utilise son propre smartphone. Le parcours assisté peut être réalisé avec l'intervention d'un opérateur. La borne locale n'est pas une interface générale directement destinée au client.

## 5. Structure logicielle générale proposée

La proposition distingue une plateforme centrale modulaire, un logiciel local modulaire par station et des frontières d'intégration vers les équipements et services externes.

file:///home/mabrouk/T%C3%A9l%C3%A9chargements/mermaid-diagram.png

> Le diagramme est une vue de principe. Il ne constitue pas une décision sur les processus, les services déployables, les réseaux, les protocoles ou les technologies. Les connexions seront précisées pendant la conception détaillée.

### 5.1 Lecture de cette structure

La plateforme centrale et le logiciel local sont deux parties logicielles distinctes qui collaborent. Elles ne doivent pas être confondues en une seule partie indifférenciée.

À l'intérieur de chaque partie, les responsabilités sont réparties entre des composants logiques. Ces composants ne correspondent pas automatiquement à des applications, des serveurs, des processus ou des services indépendamment déployables.

Les équipements et services externes sont accessibles au moyen de frontières d'intégration. Leurs particularités ne doivent pas imposer la structure interne des composants métier.

## 6. Structure logique de la plateforme centrale

La plateforme centrale est proposée comme un ensemble de composants logiques regroupés selon leurs responsabilités.

### 6.1 Composants d'accès et de présentation

Responsabilités :
- fournir les points d'accès logiciel aux différents canaux et catégories d'utilisateurs ;
- recevoir les demandes provenant de ces canaux ;
- présenter les résultats autorisés à chaque catégorie d'utilisateur ;
- transmettre les demandes vers les composants applicatifs appropriés.

Limites :
- ne pas porter les règles métier centrales ;
- ne pas prendre de décisions métier en remplacement des composants responsables ;
- ne pas accéder directement aux équipements des capsules ;
- ne pas contourner les contrôles et autorisations du logiciel central.

Les interfaces client, personnel et administration peuvent être distinctes dans leur présentation et leur usage. Leur organisation technique détaillée est hors du présent document.

### 6.2 Composants applicatifs et de coordination

Responsabilités :
- coordonner l'exécution des opérations du système ;
- organiser la collaboration entre les composants métier concernés ;
- gérer l'enchaînement des traitements nécessaires à une opération ;
- vérifier que les résultats attendus des composants sollicités sont disponibles avant de poursuivre ;
- traiter les résultats incomplets, les échecs et les situations où le résultat d'une opération reste incertain.

Ces composants coordonnent les opérations mais ne doivent pas absorber toutes les règles métier. Les décisions et règles restent rattachées aux responsabilités métier concernées.

### 6.3 Composants métier

Les composants métier regroupent les responsabilités du système selon des frontières cohérentes avec les domaines déjà définis dans les exigences.

Le découpage précis reste à concevoir. Il devra notamment examiner les regroupements et séparations possibles entre les domaines suivants, sans présumer qu'un domaine équivaut à un composant :

- activités commerciales et utilisation du service ;
- gestion des stations, capsules et disponibilités ;
- opérations financières ;
- autorisations et contrôle des accès ;
- gestion du personnel et des habilitations ;
- opérations de station, tâches et interventions ;
- incidents, événements et suivi opérationnel ;
- administration et gouvernance du système.

Le découpage devra éviter deux situations :
1. un composant trop général qui concentre des responsabilités sans cohésion ;
2. une multiplication excessive de composants très petits qui crée des dépendances et des échanges inutiles.

Chaque composant métier devra posséder une responsabilité principale identifiable et une frontière documentée. Les règles métier qui lui sont applicables seront référencées par leurs identifiants DMB et FR, sans être réécrites.

### 6.4 Composants d'intégration avec les services externes

Responsabilités :
- isoler les échanges avec les prestataires et systèmes externes ;
- traduire les échanges externes vers les représentations attendues par RAHTI et inversement ;
- empêcher les particularités d'un prestataire ou fournisseur de se propager dans les composants métier ;
- gérer les résultats et indisponibilités des services externes dans les limites des exigences applicables.

Les intégrations avec les prestataires de paiement, de notification et les autres services externes seront définies par les spécifications correspondantes.

### 6.5 Services transversaux partagés

Les responsabilités transversales nécessaires à plusieurs composants doivent être organisées de manière cohérente et réutilisable.

Elles peuvent notamment concerner les mécanismes communs de contrôle des accès, la traçabilité, la configuration, la gestion des erreurs et la supervision.

Leur rôle est de fournir des capacités communes. Elles ne doivent pas devenir un emplacement indifférencié contenant des règles métier appartenant aux composants fonctionnels.

Le détail de ces services et de leurs mécanismes ne constitue pas encore une décision de cette version.

## 7. Structure logique du logiciel local d'une station

Le logiciel local est organisé autour de responsabilités locales distinctes. Sa structure doit pouvoir être reproduite dans chaque station.

### 7.1 Composant de coordination des opérations locales

Responsabilités :
- coordonner les opérations locales permises ;
- solliciter les composants locaux appropriés ;
- appliquer le cadre de fonctionnement local autorisé ;
- transmettre au logiciel central les informations requises par les règles applicables.

Ce composant ne peut pas redéfinir les règles métier centrales ni élargir de sa propre initiative les opérations autorisées en mode dégradé.

### 7.2 Composant d'intégration avec les équipements

Responsabilités :
- isoler la communication avec les contrôleurs et dispositifs des capsules ;
- présenter aux autres composants locaux une représentation cohérente des capacités et résultats disponibles ;
- distinguer une commande demandée, une commande transmise et un résultat effectivement confirmé ;
- isoler les particularités propres à une famille d'équipements compatible.

Les protocoles, commandes, formats, caractéristiques matérielles et mécanismes d'intégration détaillés seront définis dans des spécifications spécialisées.

### 7.3 Composant de gestion de l'état local et des événements en attente

Responsabilités :
- conserver les informations locales nécessaires aux opérations autorisées ;
- maintenir les événements qui doivent être transmis au central ;
- préserver les informations nécessaires au traitement de la reprise et de la réconciliation ;
- rendre identifiables les informations locales dont l'intégration centrale n'est pas encore confirmée.

Cette définition est architecturale. Elle ne fixe ni le modèle de données, ni le moteur de stockage, ni la durée de conservation, ni la capacité matérielle.

### 7.4 Composant de communication, synchronisation et réconciliation

Responsabilités :
- organiser les échanges entre l'environnement local et la plateforme centrale ;
- transmettre les informations locales destinées au central ;
- recevoir les informations centrales destinées à la station ;
- suivre l'avancement des échanges ;
- collaborer à la reprise et à la réconciliation après interruption de communication.

Il ne doit pas être confondu avec les règles métier qui déterminent quelles opérations sont autorisées pendant une déconnexion ou après un rétablissement.

### 7.5 Composant de surveillance locale

Responsabilités :
- suivre le fonctionnement des composants locaux ;
- identifier les indisponibilités et anomalies locales détectables ;
- fournir les informations nécessaires à la supervision centrale ;
- distinguer l'indisponibilité d'un composant logiciel de celle d'un équipement ou d'une liaison.

### 7.6 Limites de l'environnement local

L'environnement local ne constitue pas une plateforme centrale autonome. Il ne doit pas dupliquer les responsabilités de gouvernance du réseau ou les décisions métier qui relèvent du central.

Il ne doit pas non plus être considéré comme une interface générale directement utilisée par le client.

Les opérations locales et les limites de leur autonomie restent strictement celles des documents métier, fonctionnels et non fonctionnels validés.

## 8. Frontières d'intégration avec les capsules et les services externes

### 8.1 Équipements des capsules

Les composants RAHTI ne doivent pas dépendre directement des détails internes d'un contrôleur particulier.

Une frontière d'intégration doit isoler :
- les particularités de communication de l'équipement ;
- les commandes qu'il permet effectivement ;
- les états et événements qu'il peut fournir ;
- les erreurs et indisponibilités propres à cet équipement.

Cette séparation permet de limiter l'impact du remplacement ou de l'évolution d'un équipement compatible.

Elle ne garantit pas qu'un équipement quelconque sera intégrable : sa compatibilité devra être vérifiée au regard des capacités et interfaces requises.

### 8.2 Services externes

Les échanges avec les services externes doivent être isolés des règles métier centrales.

Le remplacement ou l'évolution d'un prestataire ne devrait pas imposer une modification générale des composants métier lorsque les responsabilités et contrats d'intégration restent équivalents.

Les contrats techniques détaillés seront définis séparément.

## 9. Principes de structuration pour l'extension et la performance

Les objectifs d'extension et de performance doivent se traduire par des propriétés vérifiables de l'organisation logicielle.

### 9.1 Ne pas coder le pilote comme une limite structurelle

Le nombre de stations et de capsules du pilote ne doit pas être inscrit comme une limite intrinsèque de la structure logicielle.

L'ajout d'une station doit principalement relever de son enregistrement, de sa configuration, de la mise en place de son environnement local et de son intégration au réseau RAHTI, selon les procédures qui seront spécifiées.

L'ajout de capsules à une station ne doit pas nécessiter la duplication ou la réécriture des composants centraux.

### 9.2 Limiter le couplage entre composants

Les composants doivent communiquer au travers de frontières explicites. Ils ne doivent pas dépendre directement des détails internes les uns des autres.

Cette règle facilite les évolutions indépendantes et évite qu'une modification locale entraîne des changements en cascade.

### 9.3 Préserver les opérations essentielles

Les opérations essentielles à l'exploitation ne doivent pas être inutilement bloquées par des traitements secondaires ou consommateurs de ressources.

La conception devra examiner en particulier la séparation des responsabilités transactionnelles et des traitements de supervision, de consolidation, de rapports ou d'analyses.

La manière d'exécuter ces traitements — dans le même processus, dans un traitement différé ou dans des unités séparées — reste à décider dans les spécifications ultérieures.

### 9.4 Permettre l'évolution ciblée de capacité

La structure doit permettre d'identifier les composants dont la charge augmente et d'en faire évoluer la capacité de manière ciblée, lorsque les mesures et les besoins le justifient.

Cette possibilité ne signifie pas que chaque composant doit être un service indépendant dès le MVP.

### 9.5 Éviter les dépendances qui traversent inutilement les frontières

Les composants centraux ne doivent pas dépendre des détails propres aux équipements d'une capsule. Les composants métier ne doivent pas être liés à une interface utilisateur particulière. Les composants locaux ne doivent pas dépendre de détails internes non nécessaires de la plateforme centrale.

### 9.6 Concevoir les échanges en tenant compte des interruptions

Les collaborations central/local et les intégrations avec les équipements ne doivent pas supposer que toutes les parties sont disponibles en permanence.

Les composants doivent pouvoir représenter les situations où une demande n'a pas été transmise, où une transmission n'est pas confirmée ou où un état ne peut pas être vérifié.

Les règles précises de reprise et de réconciliation restent celles des documents de référence et des spécifications détaillées.

## 10. Dépendances et règles de collaboration

Les règles structurelles proposées sont les suivantes :

1. Les composants de présentation sollicitent les composants applicatifs ; ils ne portent pas les règles métier.
2. Les composants applicatifs coordonnent les opérations en sollicitant les composants métier concernés.
3. Les composants métier ne doivent pas dépendre directement des interfaces utilisateurs.
4. Les composants métier ne doivent pas dépendre directement des détails des équipements ou des fournisseurs externes.
5. Les intégrations avec les équipements sont isolées dans les composants locaux prévus à cet effet.
6. Les échanges entre plateforme centrale et station passent par une frontière de communication explicite.
7. Les services transversaux fournissent des capacités communes sans absorber les responsabilités métier.
8. Les composants locaux appliquent les opérations autorisées dans leur périmètre et ne deviennent pas une seconde autorité métier centrale.
9. Aucune dépendance circulaire entre composants ne doit être introduite.
10. Toute dépendance structurante doit avoir une justification fonctionnelle, opérationnelle ou non fonctionnelle.

Ces règles sont des principes de conception proposés. Leur traduction précise devra être vérifiée lors de la décomposition détaillée.

## 11. Ce que cette architecture ne décide pas

Le présent document ne décide pas :
- les langages, frameworks, bibliothèques ou outils de développement ;
- le choix entre produits, plateformes ou fournisseurs ;
- l'utilisation obligatoire d'une architecture microservices ;
- le choix définitif d'un monolithe, d'un processus ou d'un nombre de services déployables ;
- les systèmes d'exploitation et environnements d'exécution ;
- les serveurs, réseaux, bornes, contrôleurs et autres caractéristiques matérielles ;
- les protocoles de communication ;
- les contrats et endpoints d'API ;
- le modèle conceptuel, logique ou physique des données ;
- les moteurs de stockage et les technologies de persistance ;
- les mécanismes cryptographiques détaillés ;
- les topologies et procédures de déploiement ;
- les seuils chiffrés de performance, de capacité ou de disponibilité.

Ces sujets seront traités dans les spécifications qui leur sont consacrées, à partir des besoins et frontières identifiés par l'architecture.

## 12. Questions architecturales à examiner dans les étapes suivantes

La présente version établit la structure générale proposée. Les points suivants nécessitent une conception plus détaillée avant de pouvoir être considérés comme décidés :

| Référence | Question à résoudre | Étape concernée |
|---|---|---|
| Q-ARCH-01 | Quel découpage précis des composants métier centraux offre les meilleures frontières de responsabilité ? | Décomposition logique |
| Q-ARCH-02 | Quels domaines doivent être regroupés ou séparés dans le MVP ? | Décomposition logique |
| Q-ARCH-03 | Quelles responsabilités applicatives doivent coordonner plusieurs composants métier ? | Architecture applicative |
| Q-ARCH-04 | Quelles responsabilités communes doivent être fournies par les services transversaux ? | Architecture transversale |
| Q-ARCH-05 | Quel découpage précis des composants locaux est nécessaire au MVP ? | Architecture locale |
| Q-ARCH-06 | Quelles frontières d'intégration sont nécessaires pour les différentes familles d'équipements ? | Architecture d'intégration |
| Q-ARCH-07 | Comment isoler structurellement les traitements transactionnels des traitements lourds ou secondaires ? | Performance et interactions |
| Q-ARCH-08 | Quelles parties doivent pouvoir évoluer indépendamment lorsque la charge augmente ? | Performance et évolutivité |
| Q-ARCH-09 | Quelles dépendances entre central et local sont nécessaires, et lesquelles doivent être évitées ? | Interactions central/local |
| Q-ARCH-10 | Quelles décisions doivent rester communes à toutes les stations et lesquelles peuvent être locales ? | Répartition des responsabilités |

Ces questions ne remettent pas en cause les décisions métier et fonctionnelles validées. Elles concernent l'organisation interne du logiciel.

## 13. Critères de revue de cette première architecture

Cette première proposition pourra être considérée comme cohérente lorsque les points suivants auront été examinés :

- la séparation entre plateforme centrale, environnement logiciel local et frontières d'intégration est claire ;
- la structure proposée ne répète pas les exigences fonctionnelles ou métier ;
- les responsabilités des grandes familles de composants sont compréhensibles ;
- les interfaces utilisateurs ne portent pas les règles métier ;
- les particularités des équipements et services externes sont isolées ;
- la structure n'est pas limitée à une station ou aux quatre capsules du pilote ;
- les objectifs d'extension et de performance influencent réellement les frontières et dépendances ;
- la structure reste suffisamment simple pour le MVP ;
- les sujets non décidés sont identifiés sans choix technique prématuré ;
- aucune contradiction avec les documents validés n'est introduite.

## 14. Statut et validation

Cette version constitue une première proposition d'architecture générale. Elle n'est pas encore validée.

La revue doit permettre de corriger les frontières, responsabilités ou principes structurels qui seraient imprécis, inutiles ou incompatibles avec les documents de référence.

Aucun composant, regroupement ou principe proposé ne doit être considéré comme définitivement adopté avant validation explicite.

## 15. Historique des versions

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 29/12/2026 | Première proposition de structure logicielle générale de RAHTI, avec objectifs prioritaires d'extension et de performance. | DRAFT — À EXAMINER |
