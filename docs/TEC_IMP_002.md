# TEC_IMP_002 — Conception technique détaillée des dix modules de la plateforme centrale RAHTI

| Métadonnée | Valeur |
|---|---|
| Identifiant | TEC_IMP_002 |
| Projet | RAHTI — راحتي |
| Document | Conception technique détaillée des dix modules de la plateforme centrale |
| Version | 0.1 |
| Statut | **DRAFT — À REVUE** |
| Date | 31/12/2026 |
| Architecture technique de référence | `TEC_IMP_001.md` — version 1.0 VALIDATED |
| Décision architecturale parente | `DEC-IMP-001` — version 1.0 VALIDATED |
| Décision de décomposition | `DEC_IMP_002.md` — version 1.0 VALIDATED |
| Spécifications fonctionnelles de modules | `DEC_IMP_002_M01.md` à `DEC_IMP_002_M10.md` — versions validées |
| Documents normatifs | `00_PROJECT_VISION.md` à `04_NON_FUNCTIONAL_REQUIREMENTS.md` — versions validées |

---

## 1. Objet du document

Le présent document définit comment les dix modules de la plateforme centrale RAHTI doivent être réalisés techniquement, à partir de la décomposition validée dans `DEC_IMP_002.md` et du cadre technique commun fixé dans `TEC_IMP_001.md`.

Il fait le lien entre les responsabilités fonctionnelles des modules et leur réalisation logicielle. Il précise, pour chaque module :

- les composants techniques internes nécessaires ;
- la répartition des responsabilités entre ces composants ;
- les principaux traitements à implémenter ;
- les données dont le module est propriétaire ;
- les interfaces à exposer aux autres modules ;
- les dépendances et collaborations autorisées ;
- les traitements synchrones et asynchrones pertinents ;
- les contrôles d'intégrité, de sécurité et de cohérence à appliquer ;
- les erreurs, reprises et résultats incertains à gérer ;
- les vérifications techniques à réaliser.

Le document ne se limite donc pas à rappeler les fonctions métier. Il décrit l'organisation logicielle à construire pour que les responsabilités validées puissent être développées, testées et exploitées.

Les dix modules restent des frontières métier internes au **monolithe modulaire central**. Les sous-domaines présentés dans ce document sont des composants logiques internes ; ils ne deviennent pas automatiquement des applications, des microservices, des processus ou des unités de déploiement indépendantes.

## 2. Autorité documentaire et règles de conception

### 2.1 Références applicables

| Référence | Rôle dans TEC_IMP_002 |
|---|---|
| DOC-00 — `00_PROJECT_VISION.md` | Finalité du système, acteurs, capacités générales et principes directeurs. |
| DOC-01 — `01_PROJECT_SCOPE.md` | Périmètre logiciel et répartition des responsabilités entre central, borne locale et équipements des capsules. |
| DOC-02 — `02_BUSINESS_REQUIREMENTS.md` | Règles métier DMB qui doivent être respectées par les traitements. |
| DOC-03 — `03_FUNCTIONAL_REQUIREMENTS.md` | Comportements fonctionnels FR à réaliser et à vérifier. |
| DOC-04 — `04_NON_FUNCTIONAL_REQUIREMENTS.md` | Contraintes transversales de performance, disponibilité, intégrité, sécurité, confidentialité, évolutivité et maintenabilité. |
| `DEC-IMP-001` | Choix obligatoire de l'architecture hybride fondée sur un monolithe modulaire. |
| `DEC_IMP_002.md` | Découpage validé de la plateforme centrale en dix modules et frontières générales. |
| `DEC_IMP_002_M01` à `M10` | Responsabilités, sous-domaines, comportements attendus et interactions détaillés de chaque module. |
| `TEC_IMP_001.md` | Règles techniques communes du socle central : couches, dépendances, persistance, exécution, intégration, sécurité, exploitation et vérification. |

### 2.2 Hiérarchie et résolution des contradictions

Les documents DOC-00 à DOC-04 définissent les besoins, les règles métier, les comportements fonctionnels et les exigences non fonctionnelles. Les décisions DEC définissent les responsabilités et frontières validées. `TEC_IMP_001` et le présent document précisent leur réalisation technique.

En cas de contradiction, le présent document doit être corrigé pour s'aligner sur les références validées. Il ne peut pas modifier implicitement une règle métier, une exigence fonctionnelle, une responsabilité de module ou une décision architecturale.

### 2.3 Architecture cible obligatoire

La réalisation suit les principes suivants :

1. Les dix modules sont implémentés dans un même socle applicatif central.
2. Chaque module possède une frontière technique identifiable et une interface interne contrôlée.
3. Les échanges entre modules se font par ces interfaces, jamais par accès libre aux détails internes d'un autre module.
4. Chaque module est propriétaire de ses données et de ses règles métier.
5. Une persistance centrale transactionnelle commune peut être utilisée, sans supprimer la propriété logique des données par module.
6. Les traitements longs, différés ou consommateurs de ressources peuvent être exécutés dans des processus de travail séparés, issus du même socle applicatif.
7. Les intégrations avec les bornes locales et les services externes passent par les frontières dédiées, principalement M10.
8. Aucun découpage systématique en microservices n'est introduit pour le MVP.
9. Toute évolution vers un service autonome nécessite une décision architecturale distincte.

### 2.4 Distinction entre responsabilité métier et composant technique

Un composant technique exécute ou facilite une responsabilité ; il ne devient pas propriétaire d'une règle métier simplement parce qu'il participe à son traitement.

Exemples :

- M10 transporte une confirmation de paiement ; M03 décide si le paiement est effectivement confirmé.
- M09 reçoit un événement de fin d'occupation ; M02 reste propriétaire de la session et M05 du processus de nettoyage déclenché ensuite.
- M08 vérifie les permissions informatiques ; M07 reste propriétaire des habilitations professionnelles.
- M01 identifie une capsule ; M05 détient son état technique et M02 sa disponibilité commerciale.

### 2.5 Statut des choix techniques

Les composants et mécanismes décrits ici constituent la cible logique d'implémentation. Ils ne fixent pas les technologies concrètes qui restent à sélectionner dans les décisions techniques spécialisées : langage, framework, bibliothèques, moteur de base de données, système de messagerie, fournisseur de paiement, protocoles, hébergement, mécanismes cryptographiques et matériel.

Aucun seuil numérique, délai, durée de rétention ou volume maximal non approuvé ne doit être introduit par le développeur.

## 3. Périmètre et limites

### 3.1 Périmètre couvert

Le document couvre la réalisation technique des modules M01 à M10 dans la plateforme centrale : composants internes, traitements, données propriétaires, interfaces internes, collaborations, exécution différée, contrôles et tests.

Il décrit aussi les échanges de modules avec la borne locale et les services externes dans la mesure nécessaire à la conception centrale.

### 3.2 Éléments hors périmètre détaillé

Le présent document ne fixe pas :

- le langage de programmation, le framework ou les versions de bibliothèques ;
- les classes, fonctions, noms de fichiers ou arborescences définitives du dépôt ;
- le schéma physique de la base de données, les types de colonnes ou les index concrets ;
- les endpoints, schémas JSON ou contrats réseau complets ;
- les protocoles central–borne, borne–capsule ou prestataires ;
- les fabricants, modèles de contrôleurs ou capacités matérielles ;
- les algorithmes cryptographiques, la gestion de certificats ou le fournisseur d'identité ;
- les seuils numériques de performance, de capacité, de disponibilité, de temporisation et de rétention ;
- les procédures détaillées d'exploitation et de déploiement propres à une infrastructure qui n'a pas encore été choisie.

Ces choix restent obligatoires avant la réalisation des parties qui en dépendent. Ils devront être établis dans des spécifications ou décisions spécialisées et reliés aux exigences correspondantes.

## 4. Modèle commun de réalisation des modules

### 4.1 Structure interne commune

Chaque module est construit dans le respect des couches techniques définies par `TEC_IMP_001` :

| Couche | Application à chaque module |
|---|---|
| Interface interne du module | Expose les opérations métier autorisées aux autres modules et à la couche applicative. |
| Couche applicative du module | Exécute les cas d'utilisation propres au module, organise les validations et délimite les transactions. |
| Couche métier | Porte les règles, calculs, états et invariants dont le module est propriétaire. |
| Couche de persistance | Lit et écrit les données propriétaires du module. |
| Adaptateurs techniques | Isolent les mécanismes techniques externes ou transversaux sans prendre les décisions métier. |

Cette structure peut être matérialisée par des packages, espaces de noms, répertoires ou autres mécanismes du langage retenu. Le nommage exact sera fixé au moment du choix de la pile technique, mais la séparation des responsabilités est obligatoire.

### 4.2 Interface interne du module

Chaque module expose une interface interne composée, selon les besoins, de :

- **commandes** : demandes qui peuvent modifier l'état propriétaire du module ;
- **consultations** : demandes de lecture retournant des informations autorisées ;
- **événements publiés** : faits confirmés dont les autres modules ont besoin ;
- **résultats explicites** : succès, refus métier, données manquantes, état en attente ou erreur technique.

L'interface doit masquer les structures de stockage et les composants internes du module. Elle doit vérifier les entrées, appliquer les contrôles métier, respecter les permissions et produire un résultat suffisamment précis pour que l'appelant sache s'il peut poursuivre.

### 4.3 Règles d'appel entre modules

Un module appelant doit passer par l'interface du module propriétaire. Il ne doit jamais contourner l'interface en accédant directement à ses fonctions privées ou à ses tables d'écriture.

L'appel synchrone est utilisé lorsque le résultat du module appelé est indispensable à la décision ou à la réponse immédiate. L'échange asynchrone est utilisé lorsque le traitement peut être différé sans compromettre l'invariant métier ni présenter un état non confirmé comme acquis.

Les appels doivent être orientés et ne pas créer de dépendances circulaires. Si deux modules ont besoin de données l'un de l'autre, la collaboration doit être réexaminée afin de définir le propriétaire de chaque information et l'ordre approprié des appels ou événements.

### 4.4 Propriété et accès aux données

Chaque module possède la responsabilité exclusive de créer, modifier, valider et faire évoluer les données de son domaine.

Un autre module peut :

- demander une information au module propriétaire par son interface de consultation ;
- consommer une projection ou une information publiée, lorsque ce mécanisme est prévu ;
- conserver une référence stable vers l'objet propriétaire, sans en recopier la responsabilité métier.

Un autre module ne peut pas modifier directement les données privées du propriétaire. La présence d'une base centrale commune ne constitue pas une autorisation d'accès transversal.

### 4.5 Transactions et cohérence

Les opérations qui modifient des données appartenant à un seul module doivent être validées dans une transaction cohérente au sein de ce module.

Lorsqu'un cas d'utilisation implique plusieurs modules :

1. la couche applicative identifie le propriétaire de chaque donnée ;
2. elle appelle les interfaces concernées dans l'ordre correspondant aux préconditions métier ;
3. chaque module confirme explicitement le résultat de son opération ;
4. l'opération globale n'est présentée comme achevée que lorsque les confirmations requises sont obtenues ;
5. si une atomicité globale ne peut pas être assurée, les états intermédiaires, actions compensatoires et possibilités de reprise sont définis et tracés.

Aucun module ne doit prétendre avoir effectué une opération relevant d'un autre module. Les transactions distribuées ne sont pas introduites comme mécanisme général du monolithe.

### 4.6 Événements et tâches différées

Un événement représente un fait confirmé par son module propriétaire. Une tâche représente un traitement à exécuter. Les deux notions doivent être distinguées.

Lorsqu'une opération métier doit publier un événement de manière fiable, la conception doit garantir que la modification métier et l'enregistrement de l'événement à transmettre ne peuvent pas être dissociés silencieusement. Le mécanisme concret sera choisi dans la pile technique, en respectant le principe de publication fiable défini dans `TEC_IMP_001`.

Chaque événement ou tâche différée doit disposer d'une référence stable, d'une origine, d'un contexte de corrélation et d'un état de traitement. La retransmission d'un même message ne doit pas produire deux effets métier.

### 4.7 Traitements interactifs et travailleurs

Les opérations courtes nécessaires à une réponse immédiate restent dans le flux interactif du monolithe.

Les opérations longues ou différables — génération périodique, recalcul de rapports, diffusion, consolidation, reprises techniques ou synchronisation — peuvent être confiées à des processus de travail séparés issus du même socle applicatif.

La séparation d'exécution ne crée pas une nouvelle frontière métier. Un travailleur doit appeler l'interface interne du module propriétaire et respecter les mêmes contrôles que le traitement interactif.

### 4.8 Gestion uniforme des erreurs

Chaque module doit distinguer au minimum :

- erreur de validation de la demande ;
- refus métier lié à une précondition non satisfaite ;
- ressource ou référence inexistante ;
- état incompatible ou conflit de concurrence ;
- dépendance temporairement indisponible ;
- résultat externe ou local incertain ;
- erreur technique inattendue.

Une erreur ne doit jamais être convertie automatiquement en succès. Les états inconnus ou incertains restent identifiables et ne déclenchent pas une répétition aveugle susceptible de produire un doublon.

### 4.9 Sécurité commune

Toutes les commandes et consultations destinées à un utilisateur professionnel passent par les contrôles d'accès applicatifs de M08 et les contrôles métier du module propriétaire.

Lorsque l'opération exige une compétence professionnelle, le module métier concerné vérifie également l'habilitation détenue par M07. La permission informatique et l'habilitation professionnelle sont deux contrôles distincts.

Les appels entre modules doivent être authentifiés dans leur contexte d'exécution logique, protégés contre l'usurpation et limités aux opérations nécessaires. Les détails techniques de ces mécanismes seront choisis dans la spécification de sécurité.

---

## 5. Carte des dix modules et de leurs frontières

| Module | Nom validé | Propriété principale | Ne doit pas devenir propriétaire de |
|---|---|---|---|
| M01 | Gestion du réseau et des équipements | Identité et structure du parc : stations, capsules, bornes et équipements référencés. | États techniques, disponibilité commerciale, paiements, réservations ou autorisations. |
| M02 | Gestion des clients, réservations et sessions | Demandes, références anonymes, disponibilité commerciale, réservations et sessions. | Paiements, règles tarifaires, autorisations logiques ou états techniques. |
| M03 | Gestion commerciale et financière | Tarifs, évaluations, transactions, remboursements, recettes et rapprochements. | Cycle de réservation/session, transport prestataire ou exécution physique. |
| M04 | Gestion des autorisations et des accès | Autorisations logiques, moyens associés, validité, révocation et tentatives. | Paiement, réservation ou exécution physique de l'accès. |
| M05 | Gestion de l'exploitation technique des capsules | États techniques, indisponibilités, incidents, nettoyage, maintenance et rétablissement. | Disponibilité commerciale, cycle des tâches ou identité du parc. |
| M06 | Gestion des opérations quotidiennes et des tâches | Journées, transmissions, définitions de tâches, occurrences et cycle des tâches. | Dossiers RH, habilitations professionnelles ou incidents techniques sources. |
| M07 | Gestion du personnel et des ressources humaines opérationnelles | Dossiers, affectations, horaires, présence, absences, temps de travail, badges et habilitations. | Comptes et permissions informatiques ou cycle métier des tâches. |
| M08 | Administration et gouvernance du système | Comptes professionnels, rôles, permissions et périmètres applicatifs. | Dossiers RH, habilitations professionnelles et décisions métier des autres modules. |
| M09 | Supervision, audit, alertes et rapports | Journal d'audit, alertes, notifications logiques, tableaux de bord et rapports. | Données sources métier et décisions de résolution appartenant aux modules propriétaires. |
| M10 | Intégration et coordination des communications | Transport, réception, routage, connectivité, synchronisation et adaptateurs externes. | Règles métier, décisions financières, autorisations logiques ou états opérationnels propriétaires. |

Les frontières détaillées des modules sont définies dans `DEC_IMP_002.md` et `DEC_IMP_002_M01.md` à `DEC_IMP_002_M10.md`. Les développements doivent conserver ces frontières même lorsque plusieurs modules utilisent le même processus ou la même base centrale.

---

## 6. Implémentation technique de M01 — Gestion du réseau et des équipements

### 6.1 Rôle technique

M01 constitue le référentiel central d'identité et de structure du parc RAHTI. Il fournit aux autres modules des références stables pour les stations, capsules, bornes et équipements associés.

M01 ne déduit pas de la présence d'un objet dans son référentiel qu'il est installé, connecté, techniquement opérationnel ou commercialement disponible.

### 6.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M01.1 — Référentiel des stations | Création, identification, consultation, modification descriptive contrôlée et cycle administratif des stations. |
| M01.2 — Référentiel des capsules | Création, identification, rattachement à une station, consultation et modification descriptive contrôlée des capsules. |
| M01.3 — Référentiel des équipements et de la structure de l'installation | Enregistrement des bornes et équipements référencés, rattachements structurels et représentation de la topologie de l'installation. |
| Interface de référence M01 | Fourniture des identifiants stables, fiches de référence et relations structurelles aux autres modules. |
| Adaptateur d'audit M01 | Publication des événements de création, modification, rattachement et changement administratif vers M09. |

Ces composants restent internes à M01. Ils ne doivent pas être livrés comme trois services indépendants.

### 6.3 Données propriétaires

M01 est propriétaire des informations d'identité et de structure :

- références stables des stations ;
- références stables des capsules ;
- références des bornes locales ;
- références des équipements individuellement recensés ;
- catégories et informations descriptives retenues ;
- relations station–borne, station–capsule et capsule/borne–équipements ;
- historique des changements de rattachement et d'identification lorsque requis.

Les identifiants RAHTI doivent rester stables et uniques. Les références fabricant ou fournisseur, lorsqu'elles existent, sont des attributs externes et ne remplacent pas l'identifiant RAHTI.

Les formats, règles exactes de génération, cardinalités au-delà du pilote et catégories d'équipements recensées restent à spécifier. Le code ne doit pas coder le pilote comme limite structurelle.

### 6.4 Traitements à implémenter

1. **Créer une station** : vérifier les permissions M08, valider les informations requises, contrôler les conflits d'identité, enregistrer la référence et publier l'événement de création.
2. **Créer une capsule** : vérifier la station cible, l'unicité de la référence et la cohérence du rattachement avant enregistrement.
3. **Enregistrer une borne ou un équipement** : vérifier sa catégorie, sa référence d'identité et le rattachement structurel.
4. **Modifier une fiche** : distinguer les attributs descriptifs modifiables des identifiants et relations qui nécessitent une procédure contrôlée.
5. **Modifier un rattachement** : vérifier les préconditions, préserver l'historique et empêcher les associations contradictoires.
6. **Consulter le référentiel** : appliquer les périmètres M08 pour les utilisateurs et fournir aux autres modules uniquement les informations de référence nécessaires.
7. **Retirer ou remplacer un élément** : conserver les références historiques utilisées par les réservations, incidents, autorisations et événements antérieurs ; ne pas supprimer les traces liées.

### 6.5 Règles d'interface et de collaboration

M01 fournit des références à tous les modules qui doivent rattacher une opération à une station, une capsule ou un équipement.

Les autres modules utilisent ces références sans répliquer la propriété du référentiel. En particulier :

- M02 consulte les identités et rattachements pour ses demandes et sessions ;
- M05 utilise les références pour enregistrer les états techniques et incidents ;
- M04 les utilise pour rattacher une autorisation à une capsule ;
- M10 les utilise pour authentifier et router les échanges d'une borne ;
- M06 et M07 utilisent les références de station pour leurs opérations ;
- M08 et M09 s'en servent pour délimiter les périmètres et organiser la supervision.

M01 ne fournit pas à la place de M02 la disponibilité commerciale, ni à la place de M05 l'état technique ou la connectivité.

### 6.6 Exécution et cohérence

Les opérations de création et de rattachement sont synchrones lorsqu'une confirmation immédiate est nécessaire. Toute écriture conserve l'auteur, l'horodatage et le résultat conformément aux règles d'audit.

Les références déjà utilisées par d'autres modules ne sont pas réattribuées à un autre objet. Les demandes répétées à la suite d'une interruption ne doivent pas créer de doublons involontaires. Les conflits de rattachement sont refusés plutôt que corrigés silencieusement.

### 6.7 Erreurs et contrôles

M01 doit refuser notamment : référence dupliquée, station inexistante, rattachement incohérent, acteur non autorisé, modification d'un attribut non modifiable ou équipement non reconnu comme catégorie gérée.

L'enregistrement d'une station ou d'une capsule ne doit jamais être interprété comme une preuve de mise en service physique.

### 6.8 Tests techniques ciblés

- unicité et stabilité des identifiants ;
- cohérence des rattachements ;
- conservation de l'historique après modification ou remplacement ;
- absence de mélange entre identité, état technique et disponibilité commerciale ;
- contrôle des permissions et périmètres ;
- comportement correct en cas de requête répétée ou de conflit concurrent.

---

## 7. Implémentation technique de M02 — Gestion des clients, réservations et sessions

### 7.1 Rôle technique

M02 porte le cycle opérationnel du client, depuis sa demande jusqu'à la clôture de sa session. Il est le propriétaire des demandes, références opérationnelles anonymes, disponibilités commerciales, réservations et sessions.

Il orchestre les interactions métier avec M03, M04, M05 et M10, sans absorber leurs responsabilités.

### 7.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M02.1 — Contexte client et demandes | Enregistre l'origine de la demande, le canal, le parcours assisté ou autonome et son suivi. |
| M02.2 — Disponibilité commerciale | Calcule les capsules candidates à partir des réservations/sessions M02 et des restrictions techniques M05, avec les références M01 et l'état de connectivité M10. |
| M02.3 — Cycle des réservations | Crée, immobilise, confirme, suit, expire et traite les réservations. |
| M02.4 — Cycle des sessions | Enregistre l'occupation effective, les événements de début et de fin, le suivi temporel et la clôture. |
| M02.5 — Prolongations et transferts | Vérifie les disponibilités et conditions d'une prolongation ou d'un transfert, puis coordonne les confirmations. |
| M02.6 — Références opérationnelles anonymes | Génère et gère les références temporaires permettant au client de retrouver sa demande ou son espace de consultation. |
| Coordinateur de cas d'utilisation M02 | Enchaîne les appels nécessaires à une opération de réservation, démarrage, prolongation, transfert ou clôture. |

Les six sous-domaines ne sont pas six services. Ils restent une organisation interne d'un seul module M02.

### 7.3 Données propriétaires

M02 est propriétaire des demandes client, références anonymes opérationnelles, informations de parcours, réservations, immobilisations temporaires de créneau, disponibilités commerciales calculées, sessions et événements de cycle client.

Les références vers M01, les états techniques M05, les états financiers M03 et les autorisations M04 sont conservés comme références ou résultats reçus ; M02 ne devient pas propriétaire des données sources de ces modules.

Le contexte client doit respecter l'anonymat validé : pas de compte client nominatif obligatoire, pas de collecte obligatoire de numéro de téléphone, adresse électronique ou identité civile. La référence d'espace client, le code/QR d'accès et le QR de paiement sont des objets distincts.

### 7.4 Traitements à implémenter

#### 7.4.1 Enregistrement d'une demande

- recevoir une demande via un canal autorisé ;
- identifier son origine et le mode assisté ou autonome ;
- créer le contexte opérationnel anonyme ;
- vérifier les données nécessaires sans demander d'identité civile non prévue ;
- retourner une référence de suivi appropriée.

La borne locale n'est pas une interface générale destinée au client. Le parcours autonome utilise le smartphone personnel du client ; le parcours assisté s'effectue avec l'aide du personnel.

#### 7.4.2 Calcul de disponibilité commerciale

Le calcul doit être réalisé par M02, en combinant :

- identité et rattachement de la capsule provenant de M01 ;
- réservations et sessions détenues par M02 ;
- restrictions techniques et opérationnelles de M05 ;
- état de connectivité et conditions de synchronisation fournis par M10.

Le résultat est une décision commerciale de M02. Un état technique disponible ne suffit pas à conclure qu'une capsule est commercialement disponible.

Le contrôle final avant réservation doit être effectué de manière cohérente avec les réservations concurrentes. Une simple recherche préalable ne suffit pas à garantir l'exclusivité d'un créneau.

#### 7.4.3 Création et immobilisation d'une réservation

- vérifier la période demandée et les références ;
- effectuer le contrôle de disponibilité ;
- créer la réservation et l'immobilisation temporaire selon les paramètres approuvés ;
- solliciter M03 pour l'évaluation tarifaire et le suivi du paiement ;
- maintenir les distinctions entre réservation créée, paiement confirmé et autorisation d'accès ;
- confirmer ou expirer la réservation conformément aux résultats et règles métier.

La réservation non payée ne déclenche aucune autorisation d'accès. Le délai d'immobilisation reste un paramètre central à spécifier, non une valeur à inventer.

#### 7.4.4 Début et fin effective d'une session

M02 distingue la réservation, la confirmation financière, l'autorisation logique et l'occupation réelle. Une session ne commence pas simplement parce qu'une réservation existe ou qu'une autorisation a été envoyée. Le démarrage s'appuie sur un événement effectif confirmé par les composants locaux compétents.

La fin d'une durée réservée ou l'expiration d'une autorisation ne constitue pas à elle seule une preuve de fin physique d'occupation. M02 enregistre la fin effective à partir du résultat confirmé et le transmet à M05 pour déclencher le processus de nettoyage post-occupation.

#### 7.4.5 Prolongation et transfert

Avant une prolongation, M02 vérifie la disponibilité de la capsule actuelle sur la période supplémentaire. Si elle n'est pas disponible, M02 recherche une solution de transfert selon les règles validées.

M03 fournit les évaluations financières nécessaires. Pour une réservation déjà payée, le tarif applicable demeure figé conformément à DMB-14. M04 met à jour l'autorisation après confirmation des préconditions. M02 demeure propriétaire de la décision relative au cycle de réservation/session et au transfert.

### 7.5 Interfaces avec les autres modules

| Module | Échange avec M02 | Règle de propriété |
|---|---|---|
| M01 | Identité et rattachement station/capsule. | M01 possède le référentiel. |
| M03 | Évaluation tarifaire, état de transaction et confirmation financière. | M03 possède tarifs et faits financiers. |
| M04 | Demande de création/mise à jour/révocation d'autorisation et résultat logique. | M04 possède les autorisations. |
| M05 | États techniques, indisponibilités, restrictions et fin de nettoyage. | M05 possède l'état technique. |
| M09 | Événements à notifier et informations autorisées destinées au client. | M09 produit notifications et visibilité. |
| M10 | État de connectivité, transmission d'événements locaux et synchronisation. | M10 transporte et coordonne la synchronisation. |

### 7.6 Modes d'exécution

Les vérifications de disponibilité, la création d'une réservation, la vérification de préconditions et les transitions critiques de session s'effectuent dans le flux interactif ou dans une transaction contrôlée lorsque le résultat doit être immédiatement connu.

L'expiration de réservations, les traitements périodiques, la réception différée d'événements locaux et certaines tâches de rapprochement peuvent être exécutés par les processus de travail. Ils doivent réutiliser les interfaces et règles de M02.

### 7.7 Intégrité et concurrence

Les opérations qui peuvent attribuer le même créneau doivent être protégées contre les mises à jour concurrentes. Le contrôle de disponibilité et l'enregistrement de l'immobilisation doivent être cohérents ; une situation concurrente incompatible doit produire un refus explicite ou une nouvelle recherche, pas une double réservation.

Chaque demande et opération répétable doit porter une référence permettant d'éviter la duplication lors d'une reprise. Les transitions de réservation et de session doivent être contrôlées et historisées. Une session active ne peut pas être clôturée artificiellement par la clôture d'une journée opérationnelle.

### 7.8 Erreurs et contrôles

M02 doit traiter les références inconnues, les créneaux devenus indisponibles, les paiements en attente, les résultats d'accès incertains, les données locales contradictoires et les interruptions de synchronisation.

Un résultat incertain ne peut pas être interprété comme une confirmation. Lorsqu'une station est déconnectée ou en synchronisation, M02 applique les conséquences validées sur les nouvelles réservations distantes. La station ne redevient éligible qu'après confirmation de synchronisation et de réconciliation par les modules propriétaires.

### 7.9 Tests techniques ciblés

- anonymat et séparation des trois catégories de références ;
- concurrence sur un même créneau ;
- distinction réservation/paiement/autorisation/session ;
- prolongation avec tarif gelé ;
- transfert lorsque la capsule actuelle n'est plus disponible ;
- démarrage et fin effective sur événements confirmés ;
- coupure, reconnexion et réconciliation sans doublons ;
- absence de réouverture distante prématurée.

---

## 8. Implémentation technique de M03 — Gestion commerciale et financière

### 8.1 Rôle technique

M03 est l'autorité centrale pour les tarifs et les faits financiers RAHTI. Il possède les versions tarifaires, évaluations, demandes de paiement, transactions, confirmations, remboursements, recettes et rapprochements.

Les prestataires externes ne prennent pas les décisions financières métier. M10 assure le transport des échanges techniques ; M03 vérifie le résultat et décide de l'état financier.

### 8.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M03.1 — Référentiel tarifaire | Stocke les formules et versions, dates d'effet, activation et désactivation. |
| M03.2 — Évaluation tarifaire | Sélectionne la version applicable, calcule le montant et conserve la justification. |
| M03.3 — Orchestration des paiements | Crée les demandes et coordonne les moyens de paiement via M10. |
| M03.4 — Transactions et confirmations | Vérifie les résultats reçus, gère les états financiers, incertitudes et historiques. |
| M03.5 — Remboursements | Enregistre les demandes, contrôle les décisions préalables, coordonne l'exécution et trace le résultat. |
| M03.6 — Recettes et rapprochement | Calcule les recettes, organise leur ventilation et rapproche les encaissements et opérations reçus. |

### 8.3 Données propriétaires

M03 possède les versions des tarifs, les évaluations tarifaires, les références des demandes de paiement, les transactions, les montants attendus et confirmés, les statuts financiers, les demandes et résultats de remboursement, les recettes et les éléments de rapprochement.

M03 conserve la référence de réservation/session fournie par M02 et les références externes utiles, sans devenir propriétaire du cycle client.

### 8.4 Traitements à implémenter

#### 8.4.1 Administration tarifaire

- permettre à un acteur central autorisé de créer une formule ;
- créer une nouvelle version lors d'une modification sans écraser les versions antérieures ;
- enregistrer les dates d'effet et paramètres de programmation ;
- appliquer une tarification centrale unifiée, sans tarif propre à une station ;
- conserver l'historique et la traçabilité des opérations.

Une réservation payée conserve sa référence tarifaire et son montant de référence pour les prolongations et transferts concernés. Les modifications tarifaires ne doivent pas réécrire rétroactivement les opérations déjà confirmées.

#### 8.4.2 Évaluation du tarif

M02 transmet le contexte de prestation et les informations nécessaires. M03 vérifie leur cohérence, sélectionne la version applicable et retourne le montant ainsi que la référence de la formule et les éléments utiles à son explication.

Une évaluation tarifaire ne crée pas de réservation et ne confirme aucun paiement.

#### 8.4.3 Création et suivi d'une transaction

M02 transmet la prestation et les références nécessaires. M03 crée une transaction identifiable, liée au contexte client/prestation, puis utilise M10 pour les échanges techniques avec le prestataire lorsque le canal le nécessite.

L'état financier ne passe à confirmé qu'après vérification d'un résultat effectif et cohérent avec la transaction, la prestation, le montant et le canal attendus. Une demande initiée, un accusé technique ou une réponse non vérifiable ne vaut pas paiement confirmé.

Un résultat inconnu reste dans un état incertain ou en attente conformément aux règles financières validées. Le logiciel ne doit pas lancer une nouvelle collecte aveugle qui pourrait produire un double paiement.

#### 8.4.4 Remboursements

Le module conserve séparément la demande de remboursement, la décision de remboursement, l'ordre transmis au prestataire et le résultat de l'exécution. La décision dépend du motif et des règles métier, et non du canal de paiement. Un abandon volontaire ne doit pas être traité comme un motif donnant automatiquement droit au remboursement.

#### 8.4.5 Recettes et rapprochement

M03 calcule les recettes à partir des transactions et encaissements dont le statut est établi. Il distingue montant attendu, montant confirmé, encaissement physique déclaré et résultat de rapprochement.

Les événements financiers locaux transmis après une coupure sont confrontés aux transactions déjà connues. Les retransmissions sont reconnues, les incohérences restent identifiables et une intégration ne doit pas doubler une recette.

### 8.5 Interfaces avec les autres modules

| Module | Échange avec M03 | Règle de propriété |
|---|---|---|
| M02 | Contexte de prestation, montant demandé, réservation/session et état financier. | M02 possède le cycle client. |
| M10 | Demandes/réponses de paiement, notifications de prestataire et événements financiers locaux. | M10 assure le transport. |
| M01 | Références de station/capsule nécessaires au rattachement financier. | M01 possède l'identité du parc. |
| M09 | Données financières confirmées pour rapports, indicateurs et audit. | M09 présente et audite, sans modifier les transactions sources. |

### 8.6 Modes d'exécution

L'évaluation tarifaire et les contrôles financiers nécessaires à une décision immédiate sont synchrones. Le traitement de retours prestataires, les rapprochements périodiques, les consolidations et les rapports peuvent utiliser les travailleurs du socle central.

### 8.7 Intégrité et sécurité financières

Les transactions doivent avoir une référence stable et un historique non destructif. Les opérations de confirmation, remboursement et rapprochement doivent être idempotentes. Les montants, devises et règles d'arrondi devront être spécifiés avant développement sans en inventer ici les valeurs.

Les données de paiement sensibles ne doivent pas être copiées dans les journaux techniques ou les événements de supervision. Les droits d'accès aux opérations financières sont contrôlés par M08 ; les règles de décision demeurent dans M03.

### 8.8 Tests techniques ciblés

- versionnement tarifaire et dates d'effet ;
- tarif unifié entre stations ;
- gel du tarif d'une réservation payée ;
- paiement initié versus paiement confirmé ;
- réponse prestataire tardive ou incertaine ;
- absence de double transaction lors de retransmission ;
- remboursement selon le motif ;
- rapprochement des événements financiers locaux après reconnexion.

---

## 9. Implémentation technique de M04 — Gestion des autorisations et des accès

### 9.1 Rôle technique

M04 est propriétaire de la décision logique qui détermine si une utilisation peut accéder à une capsule, dans quelles conditions et pendant quelle période. Il gère le cycle de l'autorisation, le moyen associé, les tentatives et la révocation.

Il distingue l'autorisation logique centrale de sa transmission à la borne et de l'exécution physique par le dispositif local. La sortie physique d'urgence reste indépendante du logiciel et du contrôle d'accès normal.

### 9.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M04.1 — Éligibilité | Vérifie les préconditions issues de M02, M03, M01, M05 et M10. |
| M04.2 — Cycle de vie de l'autorisation | Crée, valide, actualise, révoque et désactive les autorisations logiques. |
| M04.3 — Moyens d'accès | Associe le code personnel ou le QR Code choisi à une autorisation unique et gère leur remplacement. |
| M04.4 — Tentatives et protection | Contrôle les tentatives, journalise les résultats et applique les protections configurées. |
| M04.5 — Coordination locale | Demande à M10 la transmission des éléments d'autorisation, suit les résultats et rapproche les événements locaux après reconnexion. |

### 9.3 Données propriétaires

M04 possède les autorisations logiques, périodes de validité, états de révocation/désactivation, associations aux moyens d'accès, tentatives et résultats logiques de contrôle.

Il conserve les références vers la réservation/session M02, la transaction M03, la capsule M01 et les restrictions M05, sans devenir propriétaire de ces données.

### 9.4 Vérification d'éligibilité

Avant création ou actualisation d'une autorisation, M04 doit disposer d'éléments vérifiables :

- réservation ou session valide fournie par M02 ;
- capsule correctement identifiée et rattachée via M01 ;
- confirmation du paiement intégral fournie par M03 en fonctionnement connecté ;
- absence de restriction technique/opérationnelle bloquante connue de M05 ;
- état de connectivité et possibilités de transmission connues via M10 ;
- absence d'autorisation incompatible déjà active.

Une réservation seule, un paiement initié, partiel, en attente ou incertain ne permet pas de créer une autorisation d'accès.

### 9.5 Cycle d'autorisation et gestion du moyen

Le module exécute les traitements suivants :

1. recevoir de M02 le contexte d'utilisation et la capsule cible ;
2. obtenir les confirmations financières nécessaires de M03 ;
3. contrôler les restrictions et la validité ;
4. créer une autorisation logique unique ;
5. associer le moyen d'accès choisi : code personnel **ou** QR Code ;
6. transmettre les informations requises à la borne par M10 ;
7. suivre séparément l'émission logique, la transmission, la réception locale et le résultat physique ;
8. désactiver ou révoquer l'autorisation selon le cycle de session ou une décision valide.

Le moyen d'accès est réutilisable pendant la session selon les règles validées. En cas de perte, le moyen remplacé est révoqué ; le nouveau moyen ne doit pas laisser l'ancien utilisable. Le moyen d'accès ne doit pas être confondu avec la référence de consultation client ou le QR Code de paiement.

### 9.6 Tentatives et protection

Chaque tentative doit être associée au contexte d'autorisation et de capsule, puis classée comme acceptée ou rejetée selon les résultats disponibles. Les tentatives invalides sont journalisées. Les seuils et durées de blocage restent configurables selon les décisions métier et les paramètres approuvés.

La protection ne doit pas entraîner l'annulation automatique d'une autorisation légitime ni empêcher la sortie physique de l'occupant.

### 9.7 Fonctionnement dégradé

En mode dégradé, la borne peut produire une autorisation locale limitée uniquement en appliquant le processus, les règles et paramètres préalablement autorisés par le central et encore valides. Cette capacité ne donne à la borne aucun pouvoir discrétionnaire.

M04 doit intégrer les événements reçus après reconnexion, vérifier les références et rapprocher les autorisations locales avec les réservations/sessions M02 et les événements financiers M03. M10 transporte les événements ; il ne décide pas de la validité métier.

### 9.8 Interfaces et limites

| Interlocuteur | Échange | Limite |
|---|---|---|
| M01 | Identité et rattachement station/capsule. | M01 détient le référentiel. |
| M02 | Réservation, session, capsule cible, fin effective et contexte de transfert. | M02 détient le cycle client. |
| M03 | Confirmation du paiement intégral et événements financiers rapprochés. | M03 détient les transactions. |
| M05 | Restrictions techniques/opérationnelles. | M05 détient incidents et états techniques. |
| M08 | Permission de l'acteur professionnel. | M08 détient les permissions applicatives. |
| M09 | Tentatives suspectes, refus répétés et résultats d'accès à superviser. | M09 centralise et alerte. |
| M10 | Transmission des autorisations et transport des résultats d'accès/événements locaux. | M10 transporte sans prendre la décision d'accès. |

### 9.9 Tests techniques ciblés

- refus si paiement non intégral ou incertain ;
- autorisation associée à une seule capsule et à une période valide ;
- code et QR comme moyens alternatifs d'un même droit ;
- remplacement et révocation de l'ancien moyen ;
- réutilisation pendant la session lorsque permise ;
- protection des tentatives et blocage selon seuil configuré ;
- séparation autorisation logique/transmission/exécution physique ;
- fonctionnement dégradé encadré et réconciliation ;
- sortie de secours indépendante de M04 et du logiciel.

---

## 10. Implémentation technique de M05 — Gestion de l'exploitation technique des capsules

### 10.1 Rôle technique

M05 est propriétaire des états techniques et opérationnels, incidents, indisponibilités, nettoyages, maintenances, interventions et rétablissements des capsules et équipements concernés.

M05 informe M02 des restrictions qui affectent la disponibilité commerciale. M02 reste seul propriétaire du calcul de cette disponibilité.

### 10.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M05.1 — États techniques et indisponibilités | Reçoit, interprète et conserve les états et restrictions techniques ou déclarés. |
| M05.2 — Incidents et anomalies | Enregistre, qualifie, suit et clôture les incidents. |
| M05.3 — Nettoyage et vérification | Gère les processus post-occupation, étapes et preuves de nettoyage. |
| M05.4 — Maintenance préventive | Gère les calendriers, échéances, alertes et indisponibilités planifiées. |
| M05.5 — Maintenance corrective et rétablissement | Suit les interventions et vérifications techniques avant rétablissement. |
| M05.6 — Événements de sécurité et évacuation | Gère l'indisponibilité après alerte/évacuation et la vérification requise avant réouverture. |

### 10.3 Données propriétaires

M05 possède les états techniques connus, indisponibilités, incidents, interventions, processus de nettoyage, calendriers de maintenance, résultats de vérification et décisions de rétablissement.

M05 utilise les références d'identité M01 et les événements transportés par M10. Il ne crée pas d'identité concurrente pour un équipement.

### 10.4 Réception et traitement des états

M10 transmet les événements de borne/capsule avec leur origine, station, équipement et horodatage disponible. M05 :

1. vérifie l'identité et le rattachement au moyen de M01 ;
2. confronte l'information au dernier état connu, aux incidents et interventions en cours ;
3. distingue les données confirmées, les déclarations humaines et les informations incertaines ;
4. enregistre l'état ou l'événement sans extrapoler une mesure absente ;
5. crée ou met à jour une indisponibilité lorsqu'une restriction est justifiée ;
6. informe M02 et émet les événements utiles à M09.

L'absence de communication ou d'information récente ne doit pas être convertie en état technique « opérationnel ».

### 10.5 Incidents et rétablissement

Un incident reçoit une référence, une origine, une date/heure, une station, un équipement, une nature, une gravité disponible, un état de traitement, des responsables et les résultats de résolution.

Une anomalie affectant la sécurité ou l'exploitation peut entraîner une mise en indisponibilité immédiate selon les règles validées. La mise hors service ne confère pas automatiquement le droit de remettre en service.

Le rétablissement doit contrôler les preuves et conditions techniques requises. La clôture administrative d'une intervention ne remet pas automatiquement une capsule en disponibilité. M05 confirme le rétablissement technique puis informe M02, qui recalcule la disponibilité commerciale.

### 10.6 Nettoyage et vérification post-occupation

Le processus est déclenché par la fin effective de la session confirmée par M02, non par la seule expiration de la durée réservée.

M05 crée le processus post-occupation et rend la capsule indisponible pendant celui-ci. M06 peut gérer l'attribution et le cycle des tâches d'exécution, mais M05 reste propriétaire du processus technique et de ses critères de validation.

Lorsque la règle validée exige une preuve provenant du capteur ou du dispositif technique, une simple déclaration humaine ne peut pas valider le nettoyage ni rendre la capsule disponible. Le résultat technique attendu doit être reçu, vérifié et rattaché au processus. Aucune transition manuelle ne doit contourner cette validation.

### 10.7 Maintenance préventive et corrective

M05 enregistre les programmes centraux et leurs versions, calcule les échéances selon les paramètres approuvés, déclenche les alertes via M09 et communique les indisponibilités à M02.

Pour une intervention corrective, M05 vérifie les références de l'équipement, le personnel compétent via M07 et la permission applicative via M08. Il conserve les travaux effectués, résultats et preuves. Le rétablissement n'est autorisé qu'après les contrôles techniques requis.

### 10.8 Évacuation et événements de sécurité

Une capsule évacuée reste indisponible jusqu'à la vérification requise et au rétablissement contrôlé. M09 assure la visibilité et la traçabilité centrale de l'alerte ; M05 détient l'état technique et le processus de remise en service.

Aucun traitement central ne doit retarder une action locale d'urgence ou conditionner la sortie physique des occupants.

### 10.9 Interfaces avec les autres modules

| Module | Échange | Limite |
|---|---|---|
| M01 | Identité et rattachement des équipements. | M01 possède le référentiel. |
| M02 | Fin effective de session, restrictions et disponibilité technique. | M02 calcule la disponibilité commerciale. |
| M06 | Tâches d'exécution liées au nettoyage/maintenance. | M06 possède le cycle des tâches ; M05 garde le processus technique. |
| M07 | Disponibilité et habilitations professionnelles. | M07 possède les données RH. |
| M08 | Permissions des acteurs intervenant sur le module. | M08 possède les permissions informatiques. |
| M09 | Événements, alertes et indicateurs. | M09 supervise sans résoudre à la place de M05. |
| M10 | Transport des états et événements des équipements. | M10 transporte sans décider de l'état technique. |

### 10.10 Tests techniques ciblés

- réception d'états avec source et rattachement vérifiés ;
- distinction état confirmé/information inconnue ;
- création et historique des incidents ;
- mise en indisponibilité et rétablissement avec preuves ;
- nettoyage déclenché après fin effective ;
- validation par preuve technique lorsque requise ;
- tâche d'exécution M06 séparée du processus propriétaire M05 ;
- défaillance isolée d'une capsule sans indisponibilité automatique de toutes les autres ;
- vérification obligatoire après évacuation.

---

## 11. Implémentation technique de M06 — Gestion des opérations quotidiennes et des tâches

### 11.1 Rôle technique

M06 organise et suit le travail opérationnel quotidien : journées d'exploitation, transmissions entre équipes, catalogue de tâches, occurrences, attribution, exécution, justificatifs et clôture.

M06 possède le cycle de vie des tâches et les journées opérationnelles. Il ne devient pas propriétaire des incidents et états techniques M05, des dossiers RH M07 ou des permissions applicatives M08.

### 11.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M06.1 — Journée d'exploitation | Applique la configuration d'horaires, ouvre et clôture la journée et prépare le bilan par station. |
| M06.2 — Transmission entre équipes | Enregistre les passations, informations transmises, consultation et prise en compte. |
| M06.3 — Catalogue de tâches | Gère les définitions centrales, fréquences, échéances, priorités, compétences et preuves requises. |
| M06.4 — Planification et attribution | Génère les occurrences, affecte et réaffecte les tâches dans le périmètre autorisé. |
| M06.5 — Exécution et cycle de vie | Gère les états, retards, blocages, justificatifs et clôtures. |
| M06.6 — Contrôle et suivi | Vérifie les conditions d'attribution et de clôture et publie les événements à superviser. |

### 11.3 Données propriétaires

M06 possède les configurations de journée applicables, journées ouvertes/closes, transmissions, définitions de tâches, occurrences, affectations de tâches, états, échéances et justificatifs ou références de preuves.

M06 conserve des références vers les objets M01, M02, M05 et M07, mais ne modifie pas directement leurs données.

### 11.4 Journées d'exploitation

L'heure de début et l'heure de clôture sont définies centralement et appliquées par station. M06 conserve la version et la période d'effet de la configuration.

À l'ouverture, M06 rassemble les états connus de capsules, incidents et maintenances via M05/M10, ainsi que les réservations et sessions actives via M02. Les données absentes ou incertaines restent marquées comme telles ; le système ne présume pas qu'un équipement est opérationnel.

À la clôture, M06 rassemble les recettes/transactions nécessaires auprès de M03, les réservations et sessions auprès de M02, les incidents et indisponibilités auprès de M05, ainsi que les tâches et transmissions ouvertes. La clôture ne doit jamais interrompre une session client active.

Les journées peuvent traverser minuit. L'attribution des événements à la journée correspondante suit la configuration temporelle approuvée et ne modifie pas la continuité des sessions.

### 11.5 Transmissions entre équipes

M06 construit le contexte de relève à partir des informations disponibles : capsules occupées ou indisponibles, incidents non résolus, maintenances, tâches ouvertes et observations utiles.

L'équipe sortante complète la transmission. M06 conserve l'auteur, l'heure, le contenu et la prise en compte par l'équipe entrante. Une transmission n'achève ni une tâche ni un incident ; elle assure la continuité de l'information.

### 11.6 Catalogue et occurrences de tâches

Les définitions communes et obligatoires sont créées ou modifiées par l'administration centrale habilitée. M06 conserve leur version, leur auteur, leur date d'effet, leur fréquence, échéance, priorité, compétences requises et justificatifs attendus.

Les occurrences sont générées à partir d'un calendrier, d'une échéance ou d'un événement métier. Elles sont identifiées séparément de leur définition et rattachées à la station, capsule, équipement, incident ou opération concernés lorsque nécessaire.

Une tâche obligatoire définie centralement ne peut pas être supprimée ou neutralisée localement.

### 11.7 Attribution, habilitations et permissions

Le chef de station attribue ou réattribue les tâches de son périmètre dans le respect des conditions applicables.

Avant attribution, M06 :

1. vérifie que l'employé est identifié et affecté de manière compatible selon M07 ;
2. vérifie sa disponibilité auprès de M07 ;
3. vérifie les compétences et habilitations professionnelles nécessaires auprès de M07 ;
4. vérifie séparément la permission applicative de l'acteur via M08 ;
5. enregistre l'attribution, son auteur et son horodatage.

Une habilitation absente, expirée ou incompatible entraîne le refus de l'attribution. Une permission informatique ne remplace pas une habilitation professionnelle.

### 11.8 Exécution et cycle de vie

M06 applique les états métier validés : à attribuer, à effectuer, en cours, en attente, bloquée et terminée. Le retard est détecté à partir de l'échéance ; sa représentation comme indicateur ou état distinct doit suivre l'arbitrage approuvé et ne doit pas être inventée ici.

Chaque changement d'état conserve l'auteur et l'horodatage. Une tâche bloquée exige un motif. Une tâche en attente ne peut pas être clôturée comme terminée.

La clôture vérifie la présence et la nature des justificatifs définis. Lorsque la tâche exige une preuve technique, M06 attend le résultat fourni par M05, M10 ou l'équipement compétent ; une déclaration humaine seule ne suffit pas.

### 11.9 Absences et heures supplémentaires : frontière avec M07

M06 utilise les informations de présence, disponibilité, affectation et habilitation fournies par M07 pour attribuer les tâches. Il ne gère pas les dossiers d'absence ou les heures supplémentaires comme propriétaire RH.

M07 conserve les absences et les événements de temps de travail, applique les compétences et contrôles requis et met les disponibilités à disposition de M06. La gestion opérationnelle des heures supplémentaires relève du chef de station dans les limites des règles applicables, avec conservation des demandes, décisions et temps effectivement réalisés selon les responsabilités validées. Le traitement des absences doit appliquer les contrôles de compétence pertinents lorsqu'un remplacement ou une réorganisation des tâches est nécessaire.

### 11.10 Interfaces avec les autres modules

| Module | Échange | Limite |
|---|---|---|
| M01 | Références de station, capsule et équipement. | M01 détient le référentiel. |
| M02 | Réservations/sessions actives et contexte d'occupation. | M02 détient le cycle client. |
| M03 | Données financières nécessaires au bilan de journée. | M03 détient les recettes et transactions. |
| M05 | Incidents, indisponibilités, nettoyage, maintenance et preuves techniques. | M05 détient les processus techniques. |
| M07 | Employés, affectations, disponibilités et habilitations. | M07 détient les données RH. |
| M08 | Permissions de l'acteur. | M08 détient les permissions logicielles. |
| M09 | Événements de journée, tâches, retards et transmissions. | M09 produit les alertes et rapports. |
| M10 | Événements techniques et informations synchronisées. | M10 transporte les événements. |

### 11.11 Modes d'exécution et tests

L'ouverture/clôture de journée, la génération récurrente des occurrences, le calcul des retards et certaines consolidations peuvent être planifiés ou exécutés par les travailleurs. L'attribution, les transitions et la clôture d'une tâche sont contrôlées immédiatement.

Les tests doivent couvrir les journées traversant minuit, la clôture sans interruption de session, les tâches obligatoires, l'attribution selon habilitation et permission, les transitions impossibles, les justificatifs techniques absents et la conservation de l'historique des réattributions.

---

## 12. Implémentation technique de M07 — Gestion du personnel et des ressources humaines opérationnelles

### 12.1 Rôle technique

M07 gère les informations et processus nécessaires à l'organisation opérationnelle du personnel : dossiers, affectations, horaires, présence, pointage, anomalies, absences, temps de travail, badges, codes personnels, formations et habilitations professionnelles.

M07 n'est pas un système complet de paie et ne gère pas les comptes ou permissions applicatives, qui relèvent de M08.

### 12.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M07.1 — Dossiers et affectations | Dossiers employés, situation administrative, fonctions et affectations avec historique. |
| M07.2 — Horaires et présence | Horaires applicables, événements de pointage, présences et anomalies. |
| M07.3 — Absences et temps de travail | Absences, remplacements, pauses et suivi des heures supplémentaires. |
| M07.4 — Identification du personnel | Badges, mouvements de stock, associations, activation/révocation et codes de pointage. |
| M07.5 — Compétences et habilitations | Formations, qualifications, dates d'effet, expiration, renouvellement et révocation. |
| M07.6 — Contrôles complémentaires de présence | Suivi de contrôles visuels ponctuels lorsque les conditions de conformité sont réunies. |

### 12.3 Données propriétaires

M07 possède les dossiers employés et identifiants internes, affectations administratives, horaires, événements de présence/pointage intégrés, anomalies, absences, temps de travail, badges, codes personnels sous forme protégée, formations et habilitations professionnelles.

M07 ne possède pas les comptes professionnels et permissions d'accès au logiciel. M08 les administre séparément.

### 12.4 Dossiers et affectations

La création d'un dossier est réservée aux acteurs centraux autorisés. M07 vérifie l'unicité de l'identifiant interne, la complétude et conserve l'auteur ainsi que l'historique.

L'administration centrale décide des affectations administratives, mutations et suspensions dans les cas définis. Le chef de station peut soumettre une proposition ou signaler un besoin, mais ne transforme pas une proposition en affectation centrale effective.

Une suspension ou un départ produit un événement destiné à M08 pour désactiver séparément le compte applicatif et les permissions à la date d'effet. Les badges et codes de pointage sont traités par M07 selon la procédure correspondante.

### 12.5 Horaires, pointages et présence

Les horaires sont définis et modifiés par l'administration centrale. M07 conserve les versions et dates d'effet.

Les événements de pointage sont reçus depuis les dispositifs locaux, avec employé, station, terminal/source, date, heure et référence d'événement. M07 vérifie la source, le rattachement, la cohérence temporelle et le caractère répétitif avant intégration.

Les horaires applicables sont comparés aux pointages afin de détecter les anomalies : pointage manquant, prise ou fin sans événement correspondant, événements successifs incohérents ou pointage hors horaire. Une correction exceptionnelle de pointage est distincte du pointage normal, autorisée par le responsable compétent, motivée, tracée et conservée avec son lien vers l'événement initial.

Les événements réalisés localement pendant une coupure sont transmis par M10. Les répétitions ne créent pas plusieurs pointages. Un événement absent n'est jamais inventé par le central.

### 12.6 Absences, remplacements et heures supplémentaires

M07 enregistre et suit les absences et les événements de temps de travail, avec l'acteur compétent, la période, le motif et les justificatifs applicables selon les règles validées.

Le chef de station gère les heures supplémentaires de sa station dans le périmètre de compétence qui lui est attribué. M07 met à sa disposition les horaires applicables, les pointages et le décompte des dépassements. Le système distingue le dépassement calculé, le traitement ou la décision du chef de station et les heures effectivement réalisées. Il conserve l'auteur, la période, le motif et les éléments de suivi. Un dépassement constaté ne doit pas être transformé silencieusement en temps validé. Le traitement ne doit pas être transféré à l'administration centrale par défaut lorsqu'il relève de la compétence du chef de station.

Le chef de station enregistre et gère les absences constatées dans les limites de sa responsabilité opérationnelle. Lorsqu'une absence entraîne un remplacement ou une réorganisation des tâches, M07 fournit les informations de disponibilité et d'habilitation ; le contrôle des compétences applicables au remplaçant doit être réalisé selon la même règle que pour une attribution normale de tâche. Une absence ne doit pas permettre d'attribuer une activité réglementée ou technique à un employé non qualifié.

Les demandes de renfort qui relèvent d'une décision centrale restent soumises à cette décision ; elles ne créent pas d'affectation administrative automatiquement.

### 12.7 Badges et codes personnels

M07 conserve le référentiel central des badges et les mouvements de stock locaux. Le chef de station peut remettre un badge de remplacement provenant du stock de sa station et transmettre son identifiant. Il ne peut pas associer ni activer le badge : l'association et l'activation sont centralisées.

Un badge est considéré opérationnel localement uniquement après confirmation d'application requise. En cas de déconnexion, une activation centrale non confirmée reste en attente.

Le code personnel de pointage est unique à l'échelle du réseau RAHTI et confidentiel. M07 contrôle l'unicité sans révéler le titulaire d'un code déjà utilisé, ne restitue jamais l'ancien code en clair et protège son stockage selon le mécanisme de sécurité à décider.

Après le nombre maximal de tentatives incorrectes défini par configuration centrale, M07 bloque temporairement la fonction de pointage, alerte le chef de station et conserve l'historique du blocage et du déblocage. Le compte professionnel de l'employé n'est pas automatiquement suspendu par ce mécanisme. Le déblocage suit une procédure contrôlée et tracée.

### 12.8 Compétences, formations et habilitations

M07 est la source d'autorité des compétences et habilitations professionnelles. Il conserve leurs conditions, périodes de validité, échéances, renouvellements et révocations.

M06 consulte M07 avant d'attribuer une tâche qui exige une compétence. M05 vérifie les qualifications nécessaires pour les interventions techniques. Une habilitation expirée ou absente entraîne le refus de l'activité qui l'exige.

La présence à une formation ne confère pas automatiquement une habilitation si une validation ou un résultat complémentaire est requis.

### 12.9 Contrôles visuels ponctuels

Les contrôles visuels aléatoires ne sont pas une télésurveillance continue. Ils ne peuvent être activés que lorsque les conditions juridiques, d'information et de conformité prévues sont satisfaites.

M07 conserve une référence et un horodatage du contrôle, son résultat et les éléments nécessaires. Une absence de réponse ou une anomalie technique ne doit pas entraîner automatiquement une conclusion d'absence ou une sanction.

### 12.10 Interfaces avec les autres modules

| Module | Échange | Limite |
|---|---|---|
| M01 | Références de station et, si nécessaire, d'équipement de pointage. | M01 possède le référentiel du parc. |
| M06 | Identité opérationnelle, présence, disponibilité et habilitations pour tâches. | M06 possède le cycle des tâches. |
| M08 | Événements d'état administratif et références nécessaires au compte applicatif. | M08 possède comptes et permissions. |
| M09 | Événements RH, anomalies de pointage, échéances et contrôles autorisés. | M09 assure audit/alertes. |
| M10 | Transport et intégration des pointages, badges et événements locaux. | M10 transporte ; M07 valide les faits RH. |

### 12.11 Tests techniques ciblés

- unicité et confidentialité du code de pointage ;
- activation centralisée d'un badge et confirmation locale ;
- stock local de badges et traçabilité des mouvements ;
- synchronisation des pointages sans doublons ;
- détection et correction contrôlée des anomalies ;
- blocage temporaire de la seule fonction de pointage après seuil ;
- séparation compte applicatif M08 / dossier RH M07 ;
- vérification des habilitations lors des absences, remplacements et tâches ;
- traitement des heures supplémentaires par le responsable compétent ;
- absence de surveillance continue au titre des contrôles ponctuels.

---

## 13. Implémentation technique de M08 — Administration et gouvernance du système

### 13.1 Rôle technique

M08 administre les utilisateurs professionnels et contrôle leurs accès aux fonctions et informations de la plateforme centrale selon les rôles, permissions, responsabilités et périmètres attribués.

M08 ne gère ni le dossier administratif ni les habilitations professionnelles : ces responsabilités relèvent de M07. Il ne remplace pas non plus la décision métier du module qui exécute une opération.

### 13.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M08.1 — Comptes professionnels | Cycle de vie des comptes applicatifs : création, activation, suspension, désactivation et révocation. |
| M08.2 — Rôles et permissions | Catalogue des permissions et attribution contrôlée des droits. |
| M08.3 — Responsabilités et périmètres | Association des droits aux responsabilités et périmètres réseau/station explicitement autorisés. |
| M08.4 — Contrôle d'autorisation applicatif | Vérification des droits avant consultation, commande, export ou action protégée. |
| M08.5 — Gouvernance et audit des accès | Traçabilité des opérations administratives sensibles et publication des événements vers M09. |

### 13.3 Données propriétaires

M08 possède les comptes professionnels RAHTI, leurs états applicatifs, rôles, permissions, attributions, périmètres d'accès, décisions de suspension/révocation applicative et tentatives d'accès logiciel.

M08 conserve les références aux dossiers employés M07, aux stations M01 et aux opérations métier des modules, sans posséder leurs règles.

### 13.4 Création et cycle de vie d'un compte

La création d'un compte doit être rattachée à un utilisateur professionnel reconnu par M07. M08 vérifie le demandeur, l'existence de la référence RH et la cohérence de l'état administratif avant activation.

Les rôles et permissions initiaux doivent être explicites. Un compte ne doit pas recevoir implicitement des droits globaux par défaut.

Lorsqu'il reçoit de M07 une décision de suspension ou de départ avec date d'effet, M08 traite la désactivation du compte et l'invalidation des accès applicatifs selon le mécanisme qui sera spécifié. La désactivation du compte ne supprime pas le dossier RH ni les historiques opérationnels.

### 13.5 Attribution des permissions et périmètres

Les permissions et responsabilités sont attribuées par des acteurs autorisés, avec auteur, date d'effet et historique. Les délégations ne sont jamais supposées implicites : elles nécessitent une règle explicite et une trace.

Un périmètre peut limiter l'accès à une station, à un ensemble de stations ou au réseau, selon les droits validés. Les restrictions sont appliquées aux consultations, recherches, détails, commandes et exports, pas seulement à l'affichage des interfaces.

Le modèle précis des rôles et permissions et la méthode d'authentification restent à choisir, sans réduire le principe du moindre privilège.

### 13.6 Contrôle d'accès à une fonction ou une donnée

Avant une opération protégée, M08 vérifie :

1. l'existence et l'état actif du compte ;
2. la validité de la session d'authentification selon le mécanisme retenu ;
3. la permission correspondant à l'action demandée ;
4. le périmètre autorisé pour la station ou les données visées ;
5. la responsabilité attribuée lorsque la fonction l'exige ;
6. les restrictions d'état administratif reçues de M07.

Si un contrôle requis échoue ou ne peut pas être vérifié, l'action est refusée. Le module métier propriétaire vérifie ensuite ses propres préconditions métier. Une permission M08 n'autorise donc pas, à elle seule, un remboursement, une intervention, une réservation ou une autorisation d'accès.

### 13.7 Séparation permission / compétence

Une permission logicielle ne prouve pas une compétence professionnelle. Une habilitation M07 ne confère pas automatiquement une permission logicielle. Lorsqu'une activité exige les deux, les deux contrôles doivent être réalisés et tracés séparément.

### 13.8 Interfaces et tests

M08 fournit aux modules un service interne de contrôle des permissions et périmètres. Il reçoit de M07 les changements d'état administratif et émet vers M09 les événements sensibles de création, attribution, modification, refus, suspension et révocation.

Les tests doivent couvrir le refus par défaut, l'expiration/suspension de compte, les périmètres station, les recherches et exports hors périmètre, la distinction compétence/permission, les événements de désactivation et la résistance aux changements de droits concurrents.

---

## 14. Implémentation technique de M09 — Supervision, audit, alertes et rapports

### 14.1 Rôle technique

M09 fournit la visibilité consolidée sur l'activité RAHTI. Il collecte des événements, alimente le journal d'audit, génère les alertes et notifications logiques, suit les alertes, construit les tableaux de bord et produit les rapports/exports.

M09 ne devient pas propriétaire des données sources ni des décisions de résolution. Il consomme les informations publiées par les modules responsables et conserve les références vers leur origine.

### 14.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M09.1 — Collecte des événements et journal d'audit | Réception, contrôle, déduplication, conservation et consultation des événements sensibles. |
| M09.2 — Moteur de règles d'alerte et de notification | Évaluation des déclencheurs approuvés et création des alertes/notifications. |
| M09.3 — Suivi des alertes | Suivi de l'émission, prise en compte, affectation et clôture de visibilité. |
| M09.4 — Tableaux de bord | Agrégation et présentation d'indicateurs de réseau et d'exploitation. |
| M09.5 — Rapports et exports | Production de rapports sur période et génération des formats autorisés. |
| M09.6 — Diffusion | Planification et suivi de la diffusion, en coordination avec M10. |

### 14.3 Données propriétaires

M09 possède les entrées du journal d'audit central, alertes et notifications logiques, états de suivi des alertes, définitions d'indicateurs, résultats de calcul, rapports, exports et demandes/résultats de diffusion.

Les transactions restent la propriété de M03, les sessions de M02, les incidents de M05, les tâches de M06, les données RH de M07 et les permissions de M08.

### 14.4 Collecte et journal d'audit

Chaque module source publie les événements pertinents avec au minimum une référence stable, l'origine, le module émetteur, la date/heure, le type, le contexte de station si applicable et la référence de l'objet métier.

M09 contrôle la complétude et l'origine logique, reconnaît les retransmissions et conserve le lien vers la source. Le journal est non destructif pour les utilisateurs ordinaires : une correction doit être enregistrée comme un nouvel événement lié à la trace initiale, sans effacer silencieusement l'historique.

L'accusé de réception de l'événement par M09 ne signifie pas que M09 valide le fait métier. La confirmation métier reste celle du module propriétaire.

### 14.5 Alertes et notifications

M09 reçoit un événement confirmé par le module propriétaire, identifie la règle de notification/alerte active, détermine les destinataires logiques et crée une alerte ou notification traçable.

M09 garde la responsabilité du contenu et de la génération métier des notifications. M10 effectue le transport technique et retourne le résultat disponible. Une demande d'envoi ou un accusé technique ne doit pas être présenté comme une preuve de livraison.

Les catégories client, opérationnelle et supervision sont séparées. Les notifications client doivent respecter l'anonymat validé et ne pas présumer d'un numéro de téléphone ou d'une adresse électronique.

### 14.6 Alertes d'urgence

Les premières actions locales d'urgence ne dépendent pas de la disponibilité de la plateforme centrale ni de M09. M09 reçoit l'information lorsque la communication est disponible, la rattache à la station/capsule, déclenche la visibilité centrale et conserve les événements de suivi.

M09 ne retarde pas l'intervention locale et ne décide pas seul de la remise en disponibilité technique : M05 ou le module opérationnel propriétaire traite le processus concerné.

### 14.7 Tableaux de bord et rapports

Les indicateurs et rapports sont calculés à partir des données confirmées et des événements provenant des modules propriétaires. M09 doit distinguer les données complètes, partielles, en retard ou non disponibles afin de ne pas présenter un agrégat incomplet comme un résultat complet.

Les rapports et exports sont soumis aux permissions et périmètres M08 à chaque étape : sélection, consultation, génération, téléchargement et diffusion. Les rapports financiers utilisent les données confirmées de M03 et ne modifient jamais les transactions sources.

Les calculs lourds, rapports périodiques, exports volumineux et diffusions peuvent être réalisés par les travailleurs du socle central.

### 14.8 Interfaces avec les autres modules

M09 reçoit les événements des modules M01 à M08 et coordonne les diffusions avec M10. Il consulte les données propriétaires nécessaires aux rapports par les interfaces autorisées. M08 fournit les permissions et périmètres de consultation.

### 14.9 Tests techniques ciblés

- collecte d'événements avec origine et référence ;
- absence de doublons lors de retransmission ;
- journal non destructif et corrections traçables ;
- séparation événement source / entrée d'audit / alerte / notification ;
- alertes calculées à partir de règles approuvées ;
- génération de rapports à partir de données confirmées ;
- filtrage des consultations et exports par M08 ;
- distinction demande d'envoi / résultat de transport / livraison lorsque disponible ;
- traitement central différé des alertes d'urgence sans dépendance de l'action locale.

---

## 15. Implémentation technique de M10 — Intégration et coordination des communications

### 15.1 Rôle technique

M10 est la frontière d'intégration et de transport de la plateforme centrale. Il assure les échanges avec les bornes locales et les services externes, l'identification technique des stations, la réception et le routage des événements, la transmission des informations centrales, la surveillance des connexions et la coordination de la synchronisation après reconnexion.

M10 ne prend pas les décisions métier des modules propriétaires. Dans l'architecture de référence, les communications centrales avec les contrôleurs de capsules passent par la borne locale ; la plateforme centrale ne dialogue pas directement avec chaque contrôleur de capsule.

### 15.2 Composants internes

| Composant | Fonction technique |
|---|---|
| M10.1 — Connexions des stations | Identifie les bornes, suit l'état de connexion et détecte les ruptures/rétablissements. |
| M10.2 — Réception des événements locaux | Reçoit les messages, vérifie leur origine/structure, déduplique et route vers les modules propriétaires. |
| M10.3 — Transmission centrale vers borne | Achemine les autorisations, paramètres et configurations émis par les modules propriétaires. |
| M10.4 — Synchronisation et réconciliation | Coordonne la transmission différée et suit les confirmations d'intégration des modules propriétaires. |
| M10.5 — Intégration des services externes | Adapte les échanges avec les prestataires de paiement, notification et autres systèmes externes. |
| M10.6 — Gestion des erreurs d'échange | Suit les échecs, réponses incertaines, reprises, messages en attente et diagnostics d'intégration. |

Ces composants restent internes à M10 et ne sont pas des services déployables séparément par défaut.

### 15.3 Identité technique et vérification des messages

Chaque échange provenant d'une borne doit être rattaché à une borne et à une station reconnues par M01. M10 contrôle la cohérence du rattachement, l'authenticité et l'intégrité selon le mécanisme de sécurité qui sera décidé, le type d'échange autorisé et les références stables nécessaires au suivi.

Un message dont l'origine ou l'intégrité ne peut pas être vérifiée est rejeté ou placé dans un traitement de quarantaine contrôlé ; il n'est pas acheminé comme fait métier confirmé.

### 15.4 Réception et routage des événements

M10 réalise les contrôles techniques suivants :

1. réception du message de la borne ;
2. vérification de l'identité station/borne via M01 ;
3. validation de la structure selon le contrat d'échange applicable ;
4. contrôle de la référence stable et détection d'une retransmission ;
5. rattachement aux références d'équipement via M01 lorsque nécessaire ;
6. détermination du module propriétaire selon le type d'événement ;
7. remise de l'événement au module propriétaire ;
8. conservation de l'état technique d'acheminement ;
9. distinction entre accusé technique de réception et résultat d'intégration métier ;
10. retour à la borne du statut qui peut réellement être confirmé.

Le routage n'altère pas la propriété métier. Un état technique est transmis à M05, un événement financier à M03, une tentative d'accès à M04, une demande/session à M02 et un événement RH à M07. M10 ne décide pas de leur validité métier.

### 15.5 Transmission des informations centrales vers la borne

Les modules propriétaires demandent à M10 de transmettre les informations destinées à une station : autorisations, configurations, paramètres et informations nécessaires au fonctionnement local autorisé.

M10 vérifie la station et la borne, le type de transmission, la version et les conditions de validité nécessaires, puis suit séparément :

- la demande de transmission ;
- l'envoi technique ;
- la réception par la borne ;
- l'application locale lorsque cette confirmation est requise.

Une information ne peut pas être présentée comme appliquée localement sans confirmation correspondante. La borne ne peut ni inventer ni modifier de sa propre initiative les règles métier centrales.

### 15.6 Surveillance de la connectivité

M10 conserve l'état de connectivité selon les catégories validées : connectée et opérationnelle, déconnectée, reconnectée avec synchronisation en cours, reconnectée avec synchronisation terminée.

En cas de perte de communication, M10 conserve le dernier état connu, horodate la transition et informe les modules concernés. M02 applique la suspension des nouvelles réservations distantes ; M09 reçoit les informations d'audit et d'alerte. Le référentiel M01 n'est pas supprimé ni modifié du seul fait de la déconnexion.

### 15.7 Synchronisation et réconciliation après reconnexion

À la reconnexion :

1. M10 identifie le retour de la borne et passe la station en synchronisation ;
2. la borne transmet les événements conservés depuis la rupture et son état opérationnel local actuel ;
3. M10 contrôle l'origine, les références, l'intégrité et la continuité de la transmission ;
4. M10 remet chaque événement au module propriétaire ;
5. chaque module propriétaire intègre et réconcilie ses propres données ;
6. M10 suit les confirmations, rejets et éléments encore en attente ;
7. M10 ne confirme la fin de synchronisation qu'après réception des confirmations requises des modules concernés ;
8. M02 ne réactive les réservations distantes qu'après confirmation de la synchronisation et réconciliation attendues.

M02 résout les conflits de réservation et d'affectation. M03 rapproche les transactions financières. M04 rapproche les autorisations. M05 traite les états techniques. M07 traite les événements RH. M10 coordonne le transport et l'avancement, mais ne tranche pas ces conflits à leur place.

### 15.8 Intégration des services externes

M10 isole les particularités des prestataires. Pour le paiement, M10 transmet la demande et retourne la réponse à M03 ; M03 vérifie le montant, la transaction, la prestation et le statut financier. Pour les notifications, M09 produit le contenu et les destinataires logiques ; M10 assure le transport et retourne le résultat disponible.

Un résultat externe incertain reste incertain. La répétition d'une opération externe ne doit pas produire de doublon ou un effet financier multiple.

### 15.9 Erreurs, reprises et tests

M10 doit gérer les bornes inconnues, rattachements incohérents, messages altérés/incomplets, retransmissions, indisponibilité d'un module propriétaire, coupure de liaison, synchronisation incomplète et réponses externes incertaines.

Les reprises sont contrôlées et traçables. Les messages durablement non traitables restent identifiables pour examen ; ils ne sont ni supprimés silencieusement ni déclarés intégrés.

Les tests ciblent notamment l'authentification des bornes, le routage propriétaire, l'accusé technique séparé de l'intégration métier, la déduplication, les quatre états de connectivité, la synchronisation, les confirmations d'application locale, et l'absence de communication directe centrale–contrôleur de capsule.

---

## 16. Matrice générale des collaborations intermodules

Cette matrice résume les collaborations techniques principales. Elle ne remplace pas les tableaux d'interaction de `DEC_IMP_002` et des spécifications détaillées des modules.

| Module demandeur | Modules sollicités principalement | Objet de l'échange |
|---|---|---|
| M01 | M08, M09 | Contrôle des droits de modification/consultation et publication des événements de référentiel. |
| M02 | M01, M03, M04, M05, M09, M10 | Références du parc, tarifs/paiements, autorisations, restrictions techniques, notifications et synchronisation. |
| M03 | M01, M02, M09, M10 | Références de prestation/station, contexte client, reporting/audit et transport prestataire. |
| M04 | M01, M02, M03, M05, M08, M09, M10 | Références, réservation/session, paiement, restrictions, permissions, audit et transmission locale. |
| M05 | M01, M02, M06, M07, M08, M09, M10 | Références équipement, occupation, tâches, habilitations, permissions, alertes et événements techniques. |
| M06 | M01, M02, M03, M05, M07, M08, M09, M10 | Références, sessions, recettes, incidents, personnels, permissions, alertes et synchronisation. |
| M07 | M01, M06, M08, M09, M10 | Références de station, tâches, comptes applicatifs, audit/alertes et pointages/événements locaux. |
| M08 | M01, M06, M07, M09, M10 | Références de périmètre, actions protégées, état RH, audit et échanges techniques éventuels. |
| M09 | M01 à M08, M10 | Événements sources, données de rapports, périmètres de consultation et diffusion externe. |
| M10 | M01 à M09 | Identité des bornes, routage aux propriétaires, transmission des informations centrales et coordination des services externes. |

### 16.1 Règles de collaboration obligatoires

- Le module propriétaire valide les changements de ses données.
- Le module appelant ne présume pas un succès avant de recevoir un résultat explicite.
- Les événements publiés représentent des faits confirmés, pas des intentions ou des commandes simplement demandées.
- M09 ne modifie pas les données métier sources.
- M10 ne valide pas les décisions métier.
- M08 n'accorde pas une autorisation métier ; il vérifie les permissions logicielles.
- M07 valide les habilitations professionnelles ; il ne délivre pas les permissions applicatives.
- M01 fournit les identités de parc, mais pas les états opérationnels détenus par M02 ou M05.

---

## 17. Scénarios transversaux de réalisation

### 17.1 Demande, réservation, paiement et autorisation

1. Le canal autorisé transmet la demande à M02.
2. M02 consulte M01 pour les références et rattachements requis.
3. M02 calcule la disponibilité commerciale à partir de ses propres réservations/sessions et des informations M05/M10.
4. M02 crée l'immobilisation et demande à M03 l'évaluation tarifaire et le suivi du paiement.
5. M03 crée et suit la transaction ; M10 assure le transport prestataire lorsque nécessaire.
6. M03 confirme explicitement le paiement intégral lorsque le résultat est vérifié.
7. M02 confirme l'état de réservation selon les règles et demande à M04 l'autorisation logique.
8. M04 contrôle les préconditions, crée l'autorisation et demande à M10 sa transmission à la borne.
9. M10 suit la transmission et les confirmations locales nécessaires.
10. Le résultat d'accès physique est remonté séparément ; M02 enregistre le début de session effective lorsque les conditions de confirmation sont réunies.
11. Les événements nécessaires sont publiés à M09 pour audit, alertes et reporting.

Aucune étape ne doit confondre réservation, paiement, autorisation, transmission de l'autorisation et session effective.

### 17.2 Fin effective d'une session et nettoyage

1. La borne ou le composant local transmet le fait permettant d'établir la fin effective de l'occupation.
2. M10 vérifie techniquement le message et le remet à M02.
3. M02 vérifie le contexte et enregistre la fin effective de session.
4. M02 publie l'événement de fin effective à M05.
5. M05 crée le processus post-occupation et rend la capsule indisponible techniquement/commercialement via l'information fournie à M02.
6. M06 gère, si nécessaire, l'attribution et le cycle des tâches associées.
7. M05 valide les preuves et résultats techniques requis avant rétablissement.
8. M02 recalcule la disponibilité commerciale à partir du nouvel état fourni par M05.
9. M09 reçoit les événements nécessaires à l'audit et à la supervision.

### 17.3 Incident et remise en service

1. M10 transmet ou M05 reçoit un signalement d'anomalie.
2. M05 vérifie l'équipement via M01 et crée l'incident.
3. M05 applique la restriction technique appropriée et informe M02.
4. M09 reçoit l'événement d'alerte.
5. M06 peut créer et suivre les tâches d'intervention sans devenir propriétaire de l'incident.
6. M05 vérifie les preuves, habilitations M07 et permissions M08 nécessaires.
7. M05 enregistre le rétablissement technique uniquement après les contrôles requis.
8. M02 recalcule la disponibilité commerciale.

### 17.4 Reconnexion d'une station

1. M10 passe l'état de la station à « reconnectée avec synchronisation en cours ».
2. La borne transmet les événements différés et son état local complet.
3. M10 déduplique et route chaque événement.
4. M02 traite les demandes/réservations/sessions locales ; M03 les événements financiers ; M04 les autorisations ; M05 les états techniques ; M07 les événements RH.
5. Chaque propriétaire retourne un résultat d'intégration ou un rejet motivé.
6. M10 conserve le suivi global et ne déclare la synchronisation terminée qu'après les confirmations nécessaires.
7. M02 réévalue l'éligibilité de la station aux nouvelles réservations distantes.
8. M09 conserve la trace et présente les écarts ou erreurs selon les permissions.

### 17.5 Suspension ou départ d'un employé

1. M07 enregistre la décision administrative et sa date d'effet.
2. M07 émet un événement fiable vers M08.
3. M08 désactive le compte applicatif et les permissions à la date prévue.
4. M07 traite séparément badges, codes de pointage, affectations et dossiers RH.
5. M06 reçoit les informations nécessaires pour examiner les tâches en cours et les réattribuer selon ses règles.
6. M09 conserve les traces des opérations sensibles.

---

## 18. Sécurité, confidentialité et traçabilité transversales

### 18.1 Séparation des identités

La plateforme distingue :

- les références opérationnelles anonymes du client gérées par M02 ;
- les autorisations et moyens d'accès gérés par M04 ;
- les identités et comptes professionnels gérés par M07/M08 ;
- les identités techniques des bornes et équipements vérifiées par M10 et référencées par M01.

Ces identités ne sont pas interchangeables. Une référence de consultation client ne permet pas d'accéder physiquement à une capsule ; un compte professionnel ne remplace pas une habilitation ; une identité de borne ne lui donne pas de droit métier.

### 18.2 Contrôles applicatifs et métier

Toute action professionnelle est contrôlée par M08 pour les permissions et par le module propriétaire pour les préconditions métier. Les opérations exigeant une compétence sont également contrôlées par M07.

Le contrôle doit être appliqué côté serveur et au niveau des opérations de consultation, modification, recherche et export. Le masquage d'une action dans une interface ne constitue pas un contrôle d'accès suffisant.

### 18.3 Données minimales et protection

Les modules ne collectent et ne conservent que les informations nécessaires à leur responsabilité et aux exigences applicables. Les secrets, données de paiement sensibles et informations personnelles non nécessaires ne doivent pas être exposés dans les journaux, événements ou messages d'erreur.

### 18.4 Sortie d'urgence

La sortie physique d'urgence est indépendante de la plateforme centrale, des modules, du paiement, de la réservation et du contrôle d'accès normal. Aucun composant logiciel ne peut retarder ou empêcher l'évacuation.

### 18.5 Traçabilité

Les opérations sensibles, décisions, transitions, événements, refus, corrections et reprises sont traçables avec origine et horodatage. Les modules propriétaires gardent les traces sources ; M09 fournit la fonction centrale de journal et de consultation selon les règles applicables.

---

## 19. Stratégie de tests techniques des modules

### 19.1 Tests unitaires

Chaque module doit vérifier ses règles internes, invariants, conversions, calculs, validations, transitions d'état et traitements d'erreur sans dépendre des systèmes externes.

### 19.2 Tests de contrat interne

Les interfaces internes doivent être testées pour les entrées, sorties, erreurs, états incertains, permissions nécessaires et compatibilité des versions. Les modules appelants ne doivent pas dépendre d'éléments non exposés.

### 19.3 Tests d'intégration intermodules

Les collaborations principales des sections 16 et 17 doivent être testées avec les modules propriétaires concernés. Les tests doivent vérifier l'ordre des appels, les préconditions, le propriétaire des modifications, les résultats et les reprises.

### 19.4 Tests transactionnels et de concurrence

Les scénarios de réservation, paiement, autorisation, session, tâches et pointage doivent être testés en concurrence. Les tests doivent détecter les doubles écritures, états impossibles, confirmations prématurées et pertes de mise à jour.

### 19.5 Tests d'asynchronisme et de reprise

Les travailleurs et mécanismes de tâches doivent être testés en cas d'arrêt, redémarrage, expiration, répétition, perte de réponse, message invalide ou dépendance indisponible. Une reprise ne doit pas dupliquer l'effet métier.

### 19.6 Tests central–borne et fonctionnement dégradé

Les scénarios couvrent la coupure Internet, perte de liaison borne–capsule, perte de contrôle d'accès, défaillance de borne, événements locaux conservés, reconnexion, réconciliation et réouverture distante. Ces scénarios doivent conserver les distinctions et limites définies dans DOC-01 à DOC-04.

### 19.7 Tests de sécurité et de confidentialité

Les tests vérifient l'authentification, les permissions, les périmètres, l'isolation des données, les secrets, l'anonymat client, le contrôle des bornes, l'intégrité des événements et l'absence d'accès non autorisé entre modules.

### 19.8 Tests de performance et de charge

Chaque module identifie les opérations critiques, volumes et profils de charge qui lui sont propres. Les essais mesurent le traitement interactif, les travailleurs, les interactions entre modules et les traitements de rapports/synchronisation. Les seuils sont ceux qui auront été explicitement définis et approuvés ; aucun objectif chiffré n'est inventé par ce document.

---

## 20. Registre des points techniques restant à décider

Les sujets ci-dessous ne bloquent pas la définition des frontières et du mode de réalisation logique. Ils doivent toutefois être tranchés avant la réalisation des fonctions qui en dépendent.

| Référence | Point à décider | Modules concernés | Conséquence technique |
|---|---|---|---|
| TEC-002-OD-01 | Langage, framework, versions et structure de dépôt | M01–M10 | Socle et conventions de développement. |
| TEC-002-OD-02 | Moteur de base de données et organisation physique | M01–M10 | Transactions, contraintes, indexation, migrations et capacité. |
| TEC-002-OD-03 | Stratégie de schémas, namespaces ou séparation logique de persistance | M01–M10 | Application concrète de la propriété des données. |
| TEC-002-OD-04 | Technologie et stratégie de file durable / tâches différées | M02–M10 | Exécution séparée, reprises et suivi des tâches. |
| TEC-002-OD-05 | Mécanisme de publication fiable d'événements | M01–M10 | Cohérence entre transaction métier et événement. |
| TEC-002-OD-06 | Contrats et conventions des interfaces internes | M01–M10 | Signatures, schémas, versionnement et erreurs. |
| TEC-002-OD-07 | Gestion de l'identité, authentification et sessions professionnelles | M08 | Authentification et cycle des comptes. |
| TEC-002-OD-08 | Gestion des secrets, certificats et identités techniques des bornes | M01, M10 | Confiance des composants et protection des communications. |
| TEC-002-OD-09 | Modèle physique des données et stratégie de conservation | M01–M10 | Stockage, historisation, archivage et purge autorisée. |
| TEC-002-OD-10 | Règles de numérotation des références RAHTI | M01–M10 | Identifiants stables et unicité. |
| TEC-002-OD-11 | Contrat central–borne, formats et versions de messages | M10 et modules producteurs | Interopérabilité et compatibilité. |
| TEC-002-OD-12 | Protocoles et adaptateurs des prestataires de paiement | M03, M10 | Traitement fiable des paiements et réponses incertaines. |
| TEC-002-OD-13 | Canaux de notification et modalités de livraison | M09, M10 | Diffusion et preuve de résultat. |
| TEC-002-OD-14 | Critères de calcul, fréquence et rafraîchissement des indicateurs | M09 | Cohérence et fraîcheur des tableaux de bord. |
| TEC-002-OD-15 | Politique de rétention des journaux, événements, preuves et exports | M01–M10 | Capacité, conformité et audit. |
| TEC-002-OD-16 | Paramètres de concurrence et objectifs de performance | M02, M03, M04, M07, M09, M10 | Verrous, limites de charge et temps de réponse. |
| TEC-002-OD-17 | Référence temporelle et règles d'horodatage central/local | M01–M10 | Cohérence des événements et journées opérationnelles. |
| TEC-002-OD-18 | Gestion des pièces jointes et justificatifs de tâches/interventions | M05, M06, M07, M09 | Stockage, accès et conservation des preuves. |
| TEC-002-OD-19 | Mécanisme de vérification des états et preuves de nettoyage | M05, M06, M10 | Intégration des capteurs et validation technique. |
| TEC-002-OD-20 | Modèle de permission, délégation et périmètres détaillés | M08 | Autorisation fine par action et ressource. |
| TEC-002-OD-21 | Paramètres de verrouillage et déblocage du pointage | M07 | Sécurité du pointage et configuration centrale. |
| TEC-002-OD-22 | Processus de migration et compatibilité entre versions centrales et locales | M01–M10 | Déploiement, synchronisation et reprise. |

L'existence d'un point ouvert ne permet pas de choisir arbitrairement une solution pendant le développement. Le choix doit être motivé, relié aux exigences, documenté et validé dans le chantier approprié.

---

## 21. Critères d'acceptation technique de TEC_IMP_002

La conception technique des dix modules peut être considérée comme suffisamment définie pour préparer les décisions de pile technique et la programmation lorsque les points suivants sont démontrés :

1. Chaque module possède une responsabilité technique et des données propriétaires clairement identifiées.
2. Les composants internes décrits restent à l'intérieur du module et ne deviennent pas des microservices par défaut.
3. Les interfaces internes couvrent les appels, consultations, événements et résultats nécessaires.
4. Aucune dépendance circulaire n'est introduite entre les modules.
5. Aucun module ne modifie directement les données privées d'un autre.
6. Les opérations transactionnelles et les collaborations multi-modules disposent de règles de cohérence et de reprise.
7. Les traitements asynchrones sont justifiés, suivis, idempotents et exécutés sur le même socle applicatif.
8. La séparation M01/M02/M05/M10 entre identité, disponibilité commerciale, état technique et transport est respectée.
9. La séparation M02/M03/M04 entre réservation/session, fait financier et autorisation logique est respectée.
10. La séparation M05/M06/M07 entre processus technique, cycle des tâches et gestion RH est respectée.
11. La séparation M07/M08 entre compétence professionnelle et permission applicative est respectée.
12. M09 consolide et présente les événements sans devenir propriétaire des décisions métier sources.
13. M10 transporte et coordonne les communications sans décider des règles métier.
14. Le fonctionnement dégradé, la synchronisation et la réconciliation respectent les responsabilités des modules propriétaires.
15. Les sorties d'urgence restent indépendantes de tous les traitements logiciels centraux et du contrôle d'accès normal.
16. Les scénarios de tests unitaires, de contrat, intermodules, transactionnels, de résilience, de sécurité et de charge sont identifiés.
17. Les choix technologiques non encore validés sont consignés et ne sont pas présentés comme décidés.

## 22. Relation avec les étapes d'implémentation

`TEC_IMP_002` constitue la référence de conception technique des dix modules. Il doit être utilisé avec `TEC_IMP_001` et les décisions `DEC_IMP_002_M01` à `DEC_IMP_002_M10` lors de la préparation de l'implémentation.

Avant l'écriture du code, les décisions techniques ouvertes nécessaires au premier lot de réalisation devront être examinées et validées. Le développement pourra ensuite être organisé module par module, en commençant par les capacités et dépendances qui permettent de construire les autres modules sans contourner leurs frontières.

Une modification d'un composant ou d'une interface doit être contrôlée par analyse d'impact sur les modules consommateurs, les exigences FR/NFR concernées, les événements publiés et les tests de non-régression.

---

## 23. Traçabilité générale

| Domaine technique | Références principales |
|---|---|
| Architecture hybride et processus séparés | `DEC-IMP-001` §§2 à 7 ; `TEC_IMP_001` §§4, 8 et 14. |
| Dix modules et frontières | `DEC_IMP_002.md` §§4 à 8 ; `TEC_IMP_001` §6. |
| Stations, capsules et équipements | DOC-00 §§6.1, 6.2, 6.7 ; DOC-01 §§5.1, 5.2, 7.1 à 7.4 ; M01. |
| Demandes, réservations, sessions et anonymat | DOC-02 DMB-01 à DMB-12, DMB-41 et DMB-42 ; DOC-03 FR-CLI-* ; M02. |
| Tarifs, paiements, remboursements et recettes | DOC-02 DMB-05, DMB-13 à DMB-24 ; DOC-03 FR-FIN-* ; M03. |
| Autorisations et contrôle d'accès | DOC-02 DMB-06, DMB-25 à DMB-29, DMB-56 ; DOC-03 FR-ACC-* et FR-FIN-011 ; M04. |
| Incidents, nettoyage, maintenance et rétablissement | DOC-02 DMB-09, DMB-10, DMB-30 à DMB-34, DMB-50, DMB-51, DMB-57 ; DOC-03 FR-OPS-* et FR-SAF-* ; M05. |
| Journées, transmissions et tâches | DOC-02 DMB-58 à DMB-68 ; DOC-03 FR-TASK-001 à FR-TASK-013 ; M06. |
| Personnel, pointage et habilitations | DOC-02 DMB-69 à DMB-87 ; DOC-03 FR-HR-001 à FR-HR-021 ; M07. |
| Comptes, permissions et gouvernance | DOC-02 DMB-35 à DMB-37, DMB-67, DMB-79 et DMB-80 ; DOC-03 FR-GOV-001 et FR-GOV-002 ; M08. |
| Journal, alertes, rapports et sécurité | DOC-02 DMB-32, DMB-37 à DMB-42, DMB-52 à DMB-57 ; DOC-03 FR-GOV-003 à FR-GOV-008, FR-SAF-* ; M09. |
| Connexions, événements et synchronisation | DOC-01 §§7.2 à 7.6 ; DOC-02 DMB-43 à DMB-51 ; DOC-03 FR-RES-001 à FR-RES-010 ; M10. |
| Performance, disponibilité, intégrité et sécurité | DOC-04 NFR-PERF-*, NFR-AVL-*, NFR-REL-*, NFR-SEC-*, NFR-PRIV-*, NFR-INT-*, NFR-SCAL-*, NFR-MAINT-*, NFR-OBS-* et exigences de sauvegarde/reprise applicables. |

Les références d'exigences doivent être vérifiées sur les versions validées des documents DOC-02, DOC-03 et DOC-04 avant tout découpage en tickets de développement. Une référence est un lien de traçabilité, pas une reproduction de la règle normative.

## 24. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 31/12/2026 | Première conception technique élargie des dix modules, fondée sur `DEC_IMP_002` et `TEC_IMP_001` validés. | DRAFT — À REVUE |

**Statut du document : DRAFT — À REVUE.**

**Fin du document — `TEC_IMP_002.md`**
