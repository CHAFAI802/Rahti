# TEC_IMP_001 — Architecture technique et principes d’implémentation de la plateforme centrale RAHTI

| Métadonnée | Valeur |
|---|---|
| Identifiant | TEC_IMP_001 |
| Projet | RAHTI — راحتي |
| Document | Architecture technique et principes d’implémentation de la plateforme centrale |
| Version | 1.0 |
| Statut | **VALIDATED** |
| Date | 31/12/2026 |
| Décision architecturale de référence | `DEC-IMP-001` — Choix du style architectural de la plateforme centrale RAHTI |
| Référentiel complémentaire | `DEC_IMP_002.md` et `DEC_IMP_002_M01.md` à `DEC_IMP_002_M10.md` |
| Document technique suivant | `TEC_IMP_002` — Conception technique détaillée des dix modules |

---

## 1. Objet du document

Le présent document définit la manière dont l’architecture hybride validée dans `DEC-IMP-001` doit être réalisée techniquement pour la plateforme centrale RAHTI.

Il transforme le choix architectural en une organisation technique concrète : structure de l’application centrale, frontières entre modules, modes d’exécution, circulation des appels et des événements, accès aux données, intégration avec les composants externes, exploitation et règles de déploiement.

La cible est une plateforme centrale construite autour d’un **monolithe modulaire**, complété par des **unités d’exécution séparées uniquement lorsque la nature des traitements le justifie**. Les unités séparées utilisent le même socle applicatif et les mêmes frontières modulaires. Elles ne transforment pas automatiquement les modules en services indépendants.

Le document fixe les règles techniques communes aux dix modules. Il ne remplace pas leurs spécifications détaillées : celles-ci seront établies dans `TEC_IMP_002`.

## 2. Autorité documentaire et hiérarchie

La conception technique est encadrée par les documents suivants :

| Référence | Document | Autorité dans la conception |
|---|---|---|
| DOC-00 | `00_PROJECT_VISION.md` — version 1.0 | Vision, finalité, principes directeurs et objectifs d’évolution du système. |
| DOC-01 | `01_PROJECT_SCOPE.md` — version 1.1 | Périmètre du système et séparation entre plateforme centrale, borne locale et équipements des capsules. |
| DOC-02 | `02_BUSINESS_REQUIREMENTS.md` — version 1.0 | Règles métier et décisions DMB validées. |
| DOC-03 | `03_FUNCTIONAL_REQUIREMENTS.md` — version 1.0 | Comportements fonctionnels et exigences FR validés. |
| DOC-04 | `04_NON_FUNCTIONAL_REQUIREMENTS.md` — version 1.0 | Contraintes de performance, disponibilité, intégrité, sécurité, confidentialité, évolutivité et maintenabilité. |
| DEC-IMP-001 | Choix du style architectural de la plateforme centrale | Décision obligatoire : architecture hybride fondée sur un monolithe modulaire et une séparation ciblée de l’exécution. |
| DEC_IMP_002 | Décomposition de la plateforme centrale en modules logiciels | Découpage validé en dix modules et responsabilités générales. |
| DEC_IMP_002_M01 à M10 | Spécifications détaillées des dix modules | Frontières, responsabilités, règles de collaboration et comportements attendus de chaque module. |

Les documents DOC-00 à DOC-04 restent les références normatives pour les besoins, les règles métier et les exigences. Les documents DEC définissent l’architecture et les frontières fonctionnelles validées. Le présent document définit leur réalisation technique commune.

En cas de contradiction, le présent document doit être corrigé pour s’aligner sur les références validées. Il ne peut pas modifier implicitement une règle métier, une exigence fonctionnelle ou une décision architecturale.

## 3. Périmètre et limites

### 3.1 Périmètre couvert

Le présent document couvre l’architecture technique de la **plateforme logicielle centrale RAHTI**, notamment :

- l’application centrale et son organisation en modules ;
- les composants techniques communs aux modules ;
- les appels internes et les échanges asynchrones ;
- les principes d’accès et de propriété des données centrales ;
- l’exécution séparée de certains traitements ;
- les frontières d’intégration avec les bornes locales et les services externes ;
- les principes communs de sécurité, de résilience, d’observabilité, de test et de déploiement ;
- les possibilités d’évolution de capacité et d’extraction future d’un module.

### 3.2 Éléments hors périmètre détaillé

Le présent document ne définit pas :

- la conception interne détaillée de M01 à M10, qui relève de `TEC_IMP_002` ;
- le langage, le framework, les bibliothèques et leurs versions ;
- le moteur de base de données, le système de messagerie ou le fournisseur de stockage ;
- les modèles conceptuel, logique et physique des données ;
- les endpoints, schémas de requêtes et réponses ou contrats API détaillés ;
- les protocoles de communication avec les bornes, les contrôleurs et les prestataires ;
- les mécanismes cryptographiques et la gestion détaillée des certificats ;
- les caractéristiques matérielles, les systèmes d’exploitation ou l’infrastructure d’hébergement ;
- les seuils chiffrés de performance, de capacité, de disponibilité et de rétention qui restent à spécifier et à approuver.

Ces sujets devront être traités dans les spécifications techniques spécialisées et les décisions d’implémentation correspondantes. Leur absence ici ne signifie pas qu’ils sont facultatifs : ils devront être décidés avant la réalisation des composants qui en dépendent.

## 4. Architecture technique cible

### 4.1 Décision de réalisation

La plateforme centrale sera réalisée sous la forme :

1. d’un **socle applicatif central unique**, organisé en dix modules métier clairement délimités ;
2. d’un **point d’entrée applicatif contrôlé** pour les interfaces et les systèmes autorisés ;
3. d’un **espace de persistance central transactionnel**, avec propriété des données attribuée aux modules ;
4. de **processus d’exécution différés ou spécialisés**, lancés séparément lorsque les traitements sont longs, asynchrones, volumineux ou susceptibles de perturber les opérations interactives ;
5. de **frontières d’intégration explicites** vers les bornes locales et les services externes.

Le socle applicatif central demeure une seule application métier. Les dix modules ne sont pas dix applications distribuées.

### 4.2 Traduction technique de l’architecture hybride

L’architecture hybride de RAHTI repose sur deux dimensions distinctes :

- **Unité de conception :** les responsabilités métier sont organisées dans les dix modules du monolithe modulaire.
- **Unité d’exécution :** certains traitements peuvent être exécutés dans des processus séparés du processus qui traite les requêtes interactives.

Une séparation d’exécution ne crée pas, à elle seule, une nouvelle frontière métier. Un processus de travail peut exécuter des traitements appartenant à plusieurs modules, à condition de passer par leurs interfaces internes autorisées.

Les processus applicatifs et les processus de travail utilisent le même socle de code et respectent les mêmes règles de propriété des données. Ils peuvent être lancés, redémarrés et dimensionnés séparément, sans que chaque module reçoive son propre déploiement.

### 4.3 Structure générale

```mermaid
flowchart TB
    subgraph ACTEURS["Canaux et acteurs autorisés"]
        CLIENT["Client — smartphone personnel"]
        STAFF["Opérateur et personnel de station"]
        ADMIN["Responsables et administration"]
    end

    EDGE["Point d'entrée central\ncontrôle des requêtes et routage"]

    subgraph CENTRAL["Socle applicatif central unique — monolithe modulaire"]
        ACCESS["Interfaces applicatives\nprésentation et accès"]
        APP["Couche applicative\ncoordination des cas d'utilisation"]
        subgraph MODULES["Frontières métier internes"]
            M01["M01"]
            M02["M02"]
            M03["M03"]
            M04["M04"]
            M05["M05"]
            M06["M06"]
            M07["M07"]
            M08["M08"]
            M09["M09"]
            M10["M10"]
        end
        CROSS["Capacités techniques communes\nconfiguration, sécurité, journalisation, observabilité"]
        ACCESS --> APP
        APP --> MODULES
        CROSS --- ACCESS
        CROSS --- APP
        CROSS --- MODULES
    end

    subgraph EXEC["Unités d'exécution séparées — même socle applicatif"]
        WORKERS["Processus de travail\ntraitements différés et spécialisés"]
        QUEUE["Mécanisme durable de tâches et événements"]
        WORKERS <--> QUEUE
    end

    DB[("Persistance centrale\npropriété des données par module")]
    LOCAL["Logiciel de borne locale\nune instance par station"]
    EQUIP["Contrôleurs et équipements\ndes capsules"]
    EXT["Services externes\npaiement, notification, autres"]

    CLIENT --> EDGE
    STAFF --> EDGE
    ADMIN --> EDGE
    EDGE --> ACCESS
    MODULES <--> DB
    MODULES --> QUEUE
    WORKERS --> MODULES
    M10 <--> LOCAL
    LOCAL <--> EQUIP
    M10 <--> EXT
```

Le diagramme représente les frontières logiques et les unités d’exécution. Il ne fixe pas le nombre d’instances, les produits logiciels, l’hébergement ni les protocoles détaillés.

### 4.4 Conséquences obligatoires

- Le cœur métier central doit rester dans un seul socle applicatif modulaire pour le périmètre initial.
- Les échanges entre modules du monolithe sont des appels internes contrôlés, et non des appels réseau entre microservices.
- Les modules ne peuvent pas accéder librement aux fonctions internes ou aux données privées d’un autre module.
- Les traitements séparés doivent répondre à un besoin identifié et avoir des mécanismes explicites de suivi, d’échec et de reprise.
- Le déploiement d’un module indépendamment des autres n’est pas le mode normal de réalisation du MVP.

## 5. Structure technique interne du monolithe modulaire

### 5.1 Organisation en couches

Chaque module s’inscrit dans une organisation technique commune, adaptée à sa responsabilité :

| Couche | Responsabilité | Limites |
|---|---|---|
| Interface d’entrée | Recevoir et valider techniquement les demandes provenant des canaux ou des systèmes autorisés. | Ne porte pas les règles métier. |
| Couche applicative | Exécuter les cas d’utilisation, coordonner les modules concernés et définir les limites des transactions. | Ne remplace pas les règles métier des modules propriétaires. |
| Couche métier du module | Appliquer les règles, contrôles et invariants relevant du module. | Ne dépend pas des interfaces utilisateurs ni des fournisseurs externes. |
| Couche de persistance du module | Lire et enregistrer les données dont le module est propriétaire. | Ne permet pas à un autre module d’écrire directement dans ces données. |
| Adaptateurs techniques | Isoler les systèmes externes, mécanismes de stockage, files, services ou équipements raccordés. | Ne prennent pas de décision métier à la place du module propriétaire. |

Cette organisation constitue une règle de conception. Elle n’impose pas une structure de répertoires, de classes ou de bibliothèques avant le choix de la pile technique.

### 5.2 Frontière publique de chaque module

Chaque module doit exposer une interface interne contrôlée permettant aux autres parties du système de solliciter ses capacités.

Cette interface constitue la seule voie normale d’accès à ses opérations métier. Elle doit masquer les détails internes du module et ne présenter que les opérations, données d’entrée, résultats et erreurs nécessaires aux collaborations autorisées.

Les autres modules ne doivent pas :

- appeler directement une fonction interne non exposée ;
- modifier directement les tables ou objets persistants dont ils ne sont pas propriétaires ;
- reproduire localement une règle métier appartenant au module responsable ;
- dépendre de la structure interne, du nom des classes ou de l’organisation de stockage d’un autre module.

### 5.3 Dépendances entre modules

Les dépendances doivent être explicites, justifiées et orientées. Les dépendances circulaires sont interdites.

Une collaboration entre deux modules doit emprunter l’un des mécanismes suivants, selon la nature de l’opération :

- appel synchrone à l’interface interne du module propriétaire lorsque le résultat est nécessaire immédiatement ;
- événement ou tâche asynchrone lorsque le traitement peut être différé sans enfreindre les règles métier ;
- coordination applicative explicite lorsque plusieurs modules doivent participer à un même cas d’utilisation.

Les événements ne doivent pas devenir le mécanisme systématique de tous les échanges. Un appel interne direct et contrôlé est préférable lorsque le traitement doit produire immédiatement un résultat cohérent dans le même processus.

### 5.4 Coordination applicative

La couche applicative coordonne les cas d’utilisation qui traversent plusieurs modules. Elle organise les appels dans l’ordre requis, contrôle les préconditions et traite les résultats incomplets ou incertains.

Elle ne doit pas devenir un module métier général qui absorbe les responsabilités de M01 à M10. Les décisions métier restent prises et conservées par les modules propriétaires.

Lorsqu’une opération implique plusieurs modules, la conception doit identifier :

- le module propriétaire de chaque donnée modifiée ;
- le module responsable de chaque décision métier ;
- l’ordre des opérations ;
- les conditions de réussite et d’échec ;
- les effets qui doivent être atomiques ;
- les actions de reprise ou de compensation lorsque l’atomicité globale n’est pas possible.

## 6. Organisation des dix modules dans le socle central

Les frontières suivantes doivent être matérialisées dans le code et dans les interfaces internes du monolithe :

| Module | Responsabilité validée | Principe de réalisation technique |
|---|---|---|
| M01 | Gestion du réseau et des équipements | Possède le référentiel central des stations, capsules, équipements et rattachements. |
| M02 | Gestion des clients, réservations et sessions | Possède les demandes, réservations, disponibilités commerciales et cycles de session. |
| M03 | Gestion commerciale et financière | Possède les règles et données commerciales et financières, transactions et rapprochements. |
| M04 | Gestion des autorisations et des accès | Possède les autorisations logiques, leur cycle de vie et les éléments de contrôle d’accès relevant du central. |
| M05 | Gestion de l’exploitation technique des capsules | Possède les états techniques, indisponibilités, incidents, nettoyages et maintenances. |
| M06 | Gestion des opérations quotidiennes et des tâches | Possède les journées d’exploitation, transmissions, tâches et leur cycle de vie. |
| M07 | Gestion du personnel et des ressources humaines opérationnelles | Possède les données et opérations RH relevant du périmètre RAHTI. |
| M08 | Administration et gouvernance du système | Possède les comptes professionnels, permissions et responsabilités de gouvernance applicative. |
| M09 | Supervision, audit, alertes et rapports | Possède les fonctions de supervision, d’audit, de notification logique et de reporting prévues. |
| M10 | Intégration et coordination des communications | Possède la coordination technique des échanges avec les bornes et les services externes. |

Cette table rappelle les frontières. Elle ne remplace pas les spécifications validées `DEC_IMP_002_M01` à `DEC_IMP_002_M10` et ne préjuge pas de leurs composants internes, qui seront précisés dans `TEC_IMP_002`.

## 7. Persistance et propriété des données

### 7.1 Principe de persistance centrale

Le cœur métier central doit utiliser une persistance transactionnelle commune permettant de préserver la cohérence des opérations qui doivent être traitées ensemble.

Pour le MVP, la cible est une base de données centrale logique, utilisée par l’application centrale et les processus de travail autorisés. Le choix du moteur, de la version, du schéma physique et de l’infrastructure reste à fixer dans une spécification technique dédiée.

Cette persistance commune ne signifie pas que les dix modules partagent librement toutes les données.

### 7.2 Propriété logique des données

Chaque donnée métier possède un module responsable. Ce module est l’autorité pour sa création, sa modification, sa validation et son cycle de vie.

Les règles suivantes s’appliquent :

1. Un module écrit uniquement dans les données dont il est propriétaire.
2. Un autre module obtient les informations nécessaires par l’interface interne du propriétaire ou par une projection de lecture explicitement autorisée.
3. Une projection de lecture ne donne aucun droit de modifier la donnée source.
4. Les références intermodules utilisent des identifiants stables et ne transfèrent pas la propriété des objets référencés.
5. Aucun module ne doit contourner les contrôles métier du propriétaire en modifiant directement son stockage.

### 7.3 Transactions et cohérence

Les opérations métier qui doivent être atomiques doivent être exécutées dans une limite transactionnelle explicitement définie.

La présence d’une base centrale commune permet d’utiliser une transaction de base de données lorsque plusieurs modifications doivent réellement être validées ensemble. Cette possibilité ne doit toutefois pas devenir un prétexte à des accès directs et non contrôlés aux données d’autres modules.

La conception de chaque cas d’utilisation doit préciser si :

- l’opération est atomique dans une transaction centrale ;
- l’opération est coordonnée par plusieurs étapes avec états intermédiaires ;
- l’opération dépend d’un système externe et doit traiter un résultat incertain ;
- une reprise ou une compensation est nécessaire après un échec partiel.

Aucune opération financière, réservation, autorisation ou session ne doit être considérée comme réussie sur la seule base d’une réponse technique non confirmée par le module propriétaire.

### 7.4 Séparation des données locales

La borne locale dispose de son propre environnement de conservation des données nécessaires à ses fonctions autorisées. Elle ne partage pas directement la base de données centrale.

Les échanges entre le central et la borne passent par la frontière d’intégration prévue. Les données locales en attente de transmission doivent rester identifiables jusqu’à confirmation de leur intégration ou de leur traitement central.

## 8. Exécution des traitements et architecture hybride

### 8.1 Traitement interactif

Les requêtes qui nécessitent une réponse immédiate sont traitées par le processus applicatif central. Ce chemin d’exécution est réservé aux contrôles et opérations nécessaires au parcours concerné.

Les traitements non indispensables à la réponse interactive ne doivent pas être exécutés de manière bloquante lorsqu’ils peuvent être différés sans compromettre les règles métier.

### 8.2 Traitements exécutés séparément

Des processus de travail distincts peuvent être utilisés pour les catégories de traitements suivantes, après confirmation de leur pertinence dans les spécifications des modules :

- traitements longs ou consommateurs de ressources ;
- génération de rapports et d’exports volumineux ;
- traitements périodiques et tâches planifiées ;
- transmission, reprise et traitement différé des échanges avec les bornes ;
- traitement différé des événements reçus ;
- diffusion de notifications ;
- opérations de consolidation ou de maintenance logicielle qui ne doivent pas bloquer les requêtes interactives.

Cette liste identifie des catégories candidates. Elle ne signifie pas que chacun de ces traitements doit obligatoirement être asynchrone, ni qu’un processus distinct doit être créé pour chaque module.

### 8.3 Règles de séparation des processus

Tout traitement exécuté dans un processus séparé doit disposer d’une définition documentée comprenant au minimum :

- son déclencheur ;
- le module propriétaire du traitement et des données concernées ;
- les données ou références nécessaires ;
- son mode de prise en charge et de suivi ;
- les états de progression utiles ;
- son comportement en cas d’arrêt, de délai dépassé ou d’échec ;
- les règles de nouvelle tentative ;
- la détection des doublons ;
- les conditions de reprise et de clôture.

Le processus de travail ne devient pas propriétaire des règles métier simplement parce qu’il exécute le traitement.

### 8.4 Même socle applicatif

Les processus applicatifs et les processus de travail doivent utiliser le même socle applicatif et les interfaces publiques des modules.

Ils peuvent être lancés comme des processus ou unités de déploiement distincts pour permettre l’isolation des ressources et le redémarrage ciblé. Ils ne doivent pas être conçus comme dix services autonomes indépendants.

### 8.5 Files, tâches et événements

Le système doit disposer d’un mécanisme durable permettant de prendre en charge les tâches et événements différés lorsque leur nature l’exige.

Les caractéristiques attendues sont :

- conservation d’une tâche tant que son traitement n’est pas confirmé ou clôturé selon les règles ;
- identification stable des messages et événements ;
- distinction entre réception technique et intégration métier ;
- suivi des états en attente, en cours, terminés ou en échec ;
- reprise contrôlée après interruption ;
- prévention des doubles effets lors des retransmissions ;
- possibilité d’isoler les traitements lourds des tâches prioritaires.

Le produit de messagerie ou de gestion de file, le format des messages et les politiques chiffrées de reprise seront décidés dans les spécifications correspondantes.

### 8.6 Fiabilité des effets asynchrones

La transmission d’une tâche ou d’un événement ne constitue pas une preuve que son effet métier a été réalisé.

Les opérations qui produisent un effet métier doivent être idempotentes ou protégées par un mécanisme équivalent permettant de reconnaître une répétition. Une réponse incertaine ne doit jamais déclencher une répétition aveugle susceptible de produire un double paiement, une double réservation, une double autorisation ou une double opération.

La conception détaillée devra retenir des mécanismes adaptés, notamment une conservation transactionnelle des événements à publier, un suivi des événements reçus et une déduplication fondée sur des identifiants stables lorsque cela est nécessaire.

## 9. Interfaces et intégrations

### 9.1 Interfaces destinées aux acteurs

Les interfaces client, personnel, opérateur, responsable de station et administration sont des canaux d’accès à la plateforme. Elles ne portent pas les règles métier et ne constituent pas les autorités de validation des opérations.

Les parcours client restent ceux définis par les documents validés : parcours autonome depuis le smartphone personnel ou parcours assisté. La borne locale n’est pas transformée en interface générale directement destinée au client.

Les interfaces transmettent les demandes au point d’entrée central. Celui-ci applique les contrôles techniques d’entrée et dirige les demandes vers les cas d’utilisation appropriés.

### 9.2 Frontière central–borne locale

Les échanges entre la plateforme centrale et les bornes locales sont pris en charge par M10 et les adaptateurs techniques associés.

La borne locale reste l’intermédiaire entre la plateforme centrale et les équipements des capsules. La plateforme centrale ne communique pas directement avec les contrôleurs des capsules dans l’architecture de référence.

La séparation doit permettre de distinguer au minimum :

- la demande d’une opération ;
- sa transmission vers la borne ;
- la réception technique du message ;
- son acceptation ou son rejet métier par le module propriétaire ;
- son application effective dans l’environnement local, lorsqu’une confirmation d’application est requise ;
- le résultat effectivement observé ou confirmé par l’équipement lorsque cette preuve est disponible.

Ces états ne doivent pas être confondus. Un accusé technique de réception n’équivaut ni à une validation métier, ni à une exécution physique confirmée.

### 9.3 Fonctionnement dégradé et reconnexion

Le logiciel central ne doit pas supposer que la borne est constamment connectée. Il doit pouvoir représenter l’état de connexion et de synchronisation de chaque station.

En cas de coupure, la borne poursuit uniquement les opérations locales autorisées par DOC-01, DOC-02 et DOC-03, avec les données et paramètres préalablement autorisés et encore valides. Elle ne devient pas une autorité commerciale autonome et ne peut pas modifier les règles centrales.

Après reconnexion, M10 coordonne le transport et le suivi de synchronisation. Les modules propriétaires réalisent les contrôles métier et la réconciliation relevant de leurs données. La station ne doit pas être réintroduite dans les nouvelles disponibilités distantes avant la confirmation de synchronisation et de réconciliation exigée par les références validées.

Les scénarios de perte Internet, de perte de communication borne–capsule, de perte de communication avec un dispositif d’accès et de défaillance de la borne doivent rester distincts.

### 9.4 Services externes

Les intégrations avec les prestataires de paiement, de notification ou d’autres services externes doivent passer par des adaptateurs techniques contrôlés.

Les adaptateurs isolent les formats et particularités des fournisseurs. Ils ne prennent pas la décision métier : M03 reste propriétaire du statut financier, M09 reste propriétaire des notifications et de leur logique, et les autres modules conservent leurs responsabilités respectives.

Les indisponibilités et réponses incertaines des fournisseurs doivent être représentées explicitement. Une réponse technique positive ne devient pas automatiquement une confirmation métier.

## 10. Sécurité et contrôle des accès

### 10.1 Sécurité transversale

La sécurité doit être intégrée au point d’entrée, à la couche applicative, aux modules, aux processus de travail, à la persistance et aux interfaces externes.

Les contrôles techniques communs peuvent être fournis par le socle applicatif, mais ils ne remplacent pas les contrôles métier et les permissions qui relèvent des modules propriétaires.

### 10.2 Authentification et permissions

Les mécanismes techniques d’authentification établissent l’identité ou le contexte technique de l’acteur ou du composant qui effectue une demande.

M08 reste propriétaire des comptes professionnels et des permissions applicatives conformément à sa spécification. Les modules doivent vérifier les permissions et périmètres nécessaires avant d’exécuter les opérations qui leur appartiennent.

L’existence d’un contrôle commun ne permet pas à une interface ou à un autre module de contourner les règles de permission du propriétaire.

### 10.3 Identité client et minimisation

L’architecture centrale doit préserver les décisions validées relatives à l’absence d’obligation de compte client ou de collecte systématique du nom, du numéro de téléphone, de l’adresse électronique ou d’une pièce d’identité.

Les références opérationnelles anonymes nécessaires au parcours, à la réservation ou à la session ne doivent pas être transformées en identité civile par commodité technique.

### 10.4 Identité des bornes et composants techniques

Les bornes et composants techniques autorisés doivent pouvoir être reconnus et rattachés à leur station. Les échanges doivent permettre de vérifier leur origine et leur intégrité selon un mécanisme qui sera spécifié.

Un composant technique ne doit recevoir que les droits nécessaires à son rôle. Les secrets et informations d’authentification ne doivent pas être enregistrés dans les journaux ordinaires.

### 10.5 Sécurité des personnes

Aucun mécanisme logiciel central ou local ne doit empêcher ou conditionner la sortie physique d’un occupant en situation d’urgence. Les mécanismes d’évacuation restent indépendants de la plateforme, du paiement et des autorisations logicielles.

## 11. Disponibilité, résilience et gestion des erreurs

### 11.1 Confinement des défaillances

La conception doit distinguer les défaillances de l’application centrale, des processus de travail, de la persistance, des communications, de la borne locale, des dispositifs d’accès et des équipements des capsules.

Une défaillance d’un traitement différé ne doit pas bloquer automatiquement les opérations interactives qui n’en dépendent pas. Une défaillance locale ne doit pas être assimilée automatiquement à une défaillance de toutes les capsules de la station ou du réseau.

### 11.2 Comportement explicite en cas d’échec

Chaque composant doit produire un résultat exploitable en cas d’échec : refus contrôlé, état en attente, indisponibilité, résultat incertain, reprise nécessaire ou intervention requise.

Le système ne doit pas transformer l’absence de réponse en succès. Il ne doit pas supprimer silencieusement une tâche, un événement, une confirmation ou une anomalie.

### 11.3 Reprises

Les nouvelles tentatives doivent être contrôlées et adaptées à la nature de l’opération. Elles doivent éviter les effets en double, conserver la traçabilité et permettre l’identification des traitements qui ne peuvent pas être repris automatiquement.

Les politiques de délais, de nombre de tentatives, de temporisation et de traitement manuel restent à définir selon les opérations et les risques associés.

### 11.4 Sauvegarde et restauration

Les données centrales nécessaires à l’activité, aux transactions, à la traçabilité et à la reconstitution de l’historique doivent être couvertes par une stratégie de sauvegarde et de restauration documentée.

Les tâches et événements non encore traités doivent être pris en compte dans les mécanismes de reprise. Les procédures de restauration devront vérifier la cohérence entre les données persistées, les tâches en attente et les échanges externes déjà effectués.

Les objectifs de perte de données, délais de reprise, fréquences et durées de conservation seront définis et approuvés dans les documents d’exploitation et de continuité correspondants.

## 12. Performance, capacité et évolutivité

### 12.1 Séparation des charges

Les opérations interactives, les échanges techniques et les traitements lourds doivent pouvoir être identifiés et mesurés séparément.

Les traitements consommateurs de ressources doivent pouvoir être exécutés dans des processus de travail distincts lorsque cela protège les opérations essentielles. Leur concurrence et leur capacité doivent être contrôlées afin d’éviter qu’ils saturent la persistance ou les ressources centrales.

### 12.2 Montée en charge du socle central

Le socle applicatif doit éviter de dépendre d’un état de session conservé uniquement dans la mémoire d’un processus, afin de permettre l’exécution de plusieurs instances applicatives lorsque les besoins le justifient.

La capacité peut évoluer en agissant séparément sur :

- le nombre d’instances du processus applicatif central ;
- le nombre ou la capacité des processus de travail ;
- la répartition des catégories de tâches ;
- les ressources et l’optimisation de la persistance centrale ;
- les mécanismes de cache ou de lecture spécialisée, uniquement lorsqu’un besoin mesuré les justifie.

L’augmentation de capacité ne doit pas imposer automatiquement une séparation des modules en microservices.

### 12.3 Évolutivité du réseau

La structure logicielle ne doit pas inscrire le nombre de stations ou de capsules du pilote comme une limite intrinsèque. L’ajout de stations et d’équipements compatibles doit principalement relever du référentiel, de la configuration, de l’intégration et des capacités de traitement, sans duplication des modules centraux.

### 12.4 Seuils et dimensionnement

Aucun seuil chiffré ne doit être inventé dans le présent document. Les volumes de stations, capsules, utilisateurs simultanés, opérations, événements, temps de réponse et objectifs de disponibilité doivent être établis dans les spécifications de capacité et les critères de vérification associés à DOC-04.

## 13. Observabilité et traçabilité techniques

### 13.1 Journaux techniques

Les composants centraux et les processus de travail doivent produire des journaux permettant de comprendre les opérations significatives, les erreurs, les changements d’état et les résultats des traitements.

Les journaux techniques doivent être distingués des journaux métier et des traces d’audit. Ils ne doivent pas remplacer les enregistrements dont les modules sont propriétaires.

### 13.2 Corrélation des opérations

Les demandes, opérations coordonnées, tâches différées et échanges central–borne doivent pouvoir être reliés à l’aide de références de corrélation adaptées.

Les informations de corrélation doivent permettre de suivre un parcours sans rendre obligatoire l’identification civile du client.

### 13.3 Indicateurs de fonctionnement

La plateforme doit permettre d’observer au minimum les catégories suivantes :

- disponibilité et état de santé des processus centraux ;
- état des processus de travail et volume de tâches en attente ;
- erreurs, reprises et traitements durablement bloqués ;
- état des communications avec les stations ;
- avancement des synchronisations ;
- erreurs d’intégration avec les services externes ;
- capacité et état de la persistance centrale.

Les seuils d’alerte et tableaux de bord métier relèvent des spécifications correspondantes, notamment de M09.

### 13.4 Protection des informations de diagnostic

Les journaux, traces et indicateurs ne doivent pas exposer de secrets, données de paiement sensibles ou données personnelles non nécessaires. Les habilitations, durées de conservation et modalités de consultation doivent être définies dans les politiques applicables.

## 14. Déploiement et exploitation du socle central

### 14.1 Unité de livraison

Le monolithe modulaire constitue une unité cohérente de construction, de versionnement et de livraison pour le MVP. Les processus applicatifs et de travail sont issus du même socle logiciel et doivent rester compatibles avec une même version de l’application et de ses interfaces internes.

Le lancement dans des processus ou unités de déploiement séparés sert à isoler l’exécution et les ressources ; il ne constitue pas une livraison indépendante de chaque module.

### 14.2 Configuration

La configuration technique de l’environnement doit être séparée du code. Les paramètres propres à l’environnement ne doivent pas être codés en dur dans les modules.

Les paramètres métier centraux, les paramètres d’exploitation et les secrets techniques doivent être distingués. Leur modification doit être contrôlée, tracée et limitée aux responsabilités autorisées.

La borne locale ne peut pas modifier les règles métier ou paramètres commerciaux centraux. Elle applique uniquement les paramètres locaux qui lui ont été transmis et qui restent valides dans les conditions prévues.

### 14.3 Migrations et compatibilité

Toute modification de la persistance centrale doit être versionnée et accompagnée d’une procédure de migration vérifiable.

Les changements doivent préserver la compatibilité nécessaire entre l’application centrale, les processus de travail et les tâches déjà en attente. Une mise à jour ne doit pas rendre silencieusement illisibles ou exécutables de manière incorrecte les événements en attente.

### 14.4 Environnements

Les environnements de développement, de test, de qualification et de production doivent être distingués. Les secrets, données et accès de production ne doivent pas être réutilisés sans contrôle dans les environnements non productifs.

La topologie d’hébergement, le nombre d’instances, les mécanismes de haute disponibilité et les procédures opérationnelles détaillées feront l’objet de spécifications de déploiement et d’exploitation.

## 15. Exigences de qualité et vérification de l’architecture

La conformité de la réalisation à ce document devra être vérifiée au moyen de contrôles adaptés :

1. **Contrôle des frontières :** chaque module possède une interface interne identifiée et une propriété claire de ses données.
2. **Contrôle des dépendances :** aucune dépendance circulaire ni accès direct non autorisé aux internes d’un autre module.
3. **Contrôle des transactions :** les opérations critiques préservent l’atomicité ou documentent leurs états intermédiaires et reprises.
4. **Contrôle des processus séparés :** les traitements isolés possèdent un déclencheur, un suivi, une gestion des erreurs et une stratégie de reprise.
5. **Contrôle d’idempotence :** une retransmission ne produit pas de double effet métier.
6. **Contrôle de charge :** les traitements lourds ne dégradent pas au-delà des objectifs approuvés les opérations interactives.
7. **Contrôle de résilience :** les scénarios de coupure, d’indisponibilité et de reconnexion sont testés distinctement.
8. **Contrôle de sécurité :** les permissions et les périmètres sont appliqués sans contournement par les interfaces ou les processus de travail.
9. **Contrôle de traçabilité :** une opération peut être suivie sans exposer de données ou secrets non nécessaires.
10. **Contrôle d’évolutivité :** l’ajout d’une station ou d’une capsule compatible ne nécessite pas de dupliquer le cœur métier central.
11. **Contrôle de déploiement :** les processus applicatifs et de travail restent compatibles après une livraison et une migration.
12. **Contrôle de non-régression :** une modification d’un module ne rompt pas les contrats internes des autres modules.

Les objectifs quantitatifs et les environnements de mesure doivent être approuvés séparément. Le présent document n’invente aucun seuil d’acceptation.

## 16. Registre des décisions techniques restant à prendre

Les éléments suivants restent ouverts et doivent être décidés dans les spécifications techniques correspondantes :

| Référence | Sujet à décider | Étape ou document concerné |
|---|---|---|
| TEC-OD-001 | Langage, framework et versions du socle applicatif central | Décision de pile technique |
| TEC-OD-002 | Organisation concrète du code et règles d’application des frontières modulaires | Conception du socle et TEC_IMP_002 |
| TEC-OD-003 | Moteur de persistance, schémas, migrations et stratégie d’indexation | Spécification de persistance et TEC_IMP_002 |
| TEC-OD-004 | Technologie de gestion des tâches, files et événements différés | Spécification d’exécution asynchrone |
| TEC-OD-005 | Règles de transaction, d’outbox/inbox, de déduplication et d’idempotence | Spécifications des modules et des échanges |
| TEC-OD-006 | Contrats d’API, formats, versionnement et mécanismes d’accès aux interfaces | Spécification des interfaces |
| TEC-OD-007 | Protocoles et mécanismes de communication central–borne | Spécification technique de M10 |
| TEC-OD-008 | Authentification technique des bornes et gestion des identités de service | Spécification de sécurité et de M10 |
| TEC-OD-009 | Intégration des prestataires de paiement et notification | Spécifications de M03, M09 et M10 |
| TEC-OD-010 | Hébergement, topologie, réseau, nombre d’instances et haute disponibilité | Architecture de déploiement |
| TEC-OD-011 | Sauvegarde, restauration, objectifs de reprise et rétention | Spécification de continuité et d’exploitation |
| TEC-OD-012 | Observabilité, outils de journalisation, métriques et traces | Spécification d’exploitation |
| TEC-OD-013 | Objectifs chiffrés de performance, capacité et disponibilité | Paramètres et critères de vérification DOC-04 |
| TEC-OD-014 | Modèles de données, contrats internes et structure détaillée de chaque module | TEC_IMP_002 et spécifications associées |

L’ouverture d’un point ne doit pas être interprétée comme une autorisation de choisir une valeur arbitraire pendant le développement. Chaque choix doit être motivé, tracé et validé dans le chantier approprié.

## 17. Relation avec TEC_IMP_002

`TEC_IMP_001` fixe le cadre technique commun du système central. `TEC_IMP_002` en sera le prolongement direct et devra détailler, pour chacun des dix modules :

- son organisation technique interne ;
- ses composants et sous-composants ;
- ses responsabilités de traitement ;
- ses interfaces internes ;
- ses données et sa propriété de persistance ;
- ses traitements synchrones et asynchrones ;
- ses échanges avec les autres modules ;
- ses interactions avec M10 et les composants externes, lorsque cela s’applique ;
- ses erreurs, reprises, contrôles de sécurité et mécanismes de traçabilité ;
- ses vérifications et tests techniques.

`TEC_IMP_002` devra appliquer les règles du présent document. Il pourra préciser les mécanismes propres à un module, mais ne pourra pas introduire une architecture concurrente, transformer systématiquement les modules en microservices ou déplacer les responsabilités validées.

## 18. Critères de revue et de validation

`TEC_IMP_001` pourra être validé lorsque les points suivants auront été examinés et acceptés :

- la réalisation proposée correspond exactement à l’architecture hybride de `DEC-IMP-001` ;
- le monolithe modulaire constitue bien le cœur métier central ;
- les processus séparés sont des unités d’exécution ciblées issues du même socle applicatif ;
- les dix modules gardent leurs responsabilités et leurs frontières validées ;
- les règles de dépendance et de propriété des données sont suffisamment précises ;
- la cohérence des opérations critiques est préservée ;
- les traitements différés disposent de principes de fiabilité, de reprise et de traçabilité ;
- la frontière entre central, borne locale et équipements est respectée ;
- les exigences validées de sécurité, de confidentialité, de disponibilité et d’évolutivité ne sont pas affaiblies ;
- les sujets non décidés sont identifiés sans choix technologique arbitraire ;
- le périmètre réservé à `TEC_IMP_002` est clairement séparé.

## 19. Enregistrement de la validation et historique

La revue finale de cohérence n’a identifié aucun point bloquant par rapport à `DEC-IMP-001`, à la décomposition validée de `DEC_IMP_002` et aux responsabilités définies pour la plateforme centrale, la borne locale et les équipements des capsules dans les documents de référence.

Le présent document réalise techniquement le choix architectural validé : monolithe modulaire pour le cœur métier central, complété par des unités d’exécution séparées lorsque la nature des traitements le justifie. Les points techniques restant à décider sont explicitement répertoriés à la section 16 et ne remettent pas en cause la validation du cadre technique commun.

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 31/12/2026 | Première architecture technique de réalisation du monolithe modulaire central et de ses unités d’exécution séparées, soumise à revue. | DRAFT — À REVUE |
| 1.0 | 31/12/2026 | Version finale après revue de cohérence avec les décisions architecturales et les documents de référence validés. | VALIDATED |

**Date de validation : 31/12/2026.**

**Statut du document : VALIDATED — VERSION 1.0.**

**Fin du document — `TEC_IMP_001.md`**
