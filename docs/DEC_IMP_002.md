# DEC-IMP-002 — Décomposition de la plateforme centrale RAHTI en modules logiciels

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC-IMP-002 |
| Projet | RAHTI — راحتي |
| Document | Décomposition de la plateforme centrale en modules logiciels |
| Version | 1.0 |
| Statut | VALIDATED |
| Date de validation | 29 décembre 2026 |
| Décision parente | DEC-IMP-001 — Choix de l'architecture générale |

---

## 1. Objet de la décision

La présente décision prolonge DEC-IMP-001. Après le choix d'une architecture hybride fondée sur un monolithe modulaire pour le cœur métier central, elle définit le premier niveau de décomposition fonctionnelle et logicielle de la plateforme centrale RAHTI.

Elle identifie les modules principaux de la plateforme, fixe leur responsabilité générale et établit les premières frontières entre eux. Elle précise également la place des interfaces avec les composants externes du système RAHTI, en particulier les bornes locales des stations et les équipements électroniques des capsules.

Cette décision constitue un niveau de décomposition général. Elle ne représente pas encore la conception détaillée de chaque module. Les sous-domaines, les composants internes, les contrats d'interface et les modèles de données seront précisés dans des décisions ultérieures.

## 2. Référentiel documentaire

La décomposition est fondée sur les documents de référence validés du projet :

| Référence | Document de référence | Utilisation pour la présente décision |
|---|---|---|
| DOC-00 | `00_PROJECT_VISION.md`, version 1.0 | Vision du système, grandes capacités fonctionnelles et séparation centrale / borne locale / équipements physiques. |
| DOC-01 | `01_PROJECT_SCOPE.md`, version 1.1 | Périmètre du système, fonctions de la plateforme centrale et répartition des responsabilités entre niveaux central, local et équipements. |
| DOC-02 | `02_BUSINESS_REQUIREMENTS.md`, version 1.0 | Décisions métier DMB-01 à DMB-87 et règles transversales de responsabilité, de gouvernance et d'exploitation. |
| DOC-03 | `03_FUNCTIONAL_REQUIREMENTS.md`, version 1.0 | Exigences fonctionnelles FR-CLI, FR-FIN, FR-ACC, FR-OPS, FR-GOV, FR-RES, FR-SAF, FR-TASK et FR-HR. |
| DOC-04 | `04_NON_FUNCTIONAL_REQUIREMENTS.md`, version 1.0 | Contraintes transversales de performance, disponibilité, intégrité, sécurité, confidentialité, évolutivité, interopérabilité et maintenabilité. |
| DEC-IMP-001 | Choix de l'architecture générale | Cadre architectural retenu pour organiser la plateforme centrale. |

Les documents DOC-00 à DOC-04 restent les références normatives pour les besoins, les règles métier et les exigences. La présente décision ne les remplace pas et ne modifie aucune règle qu'ils contiennent.

## 3. Périmètre de la décomposition

### 3.1 Périmètre inclus

La présente décision porte sur les logiciels constituant la plateforme centrale RAHTI, notamment :

- les capacités métier centrales ;
- les fonctions d'administration et de gouvernance ;
- la supervision et la consolidation des informations du réseau ;
- les responsabilités d'intégration et de coordination des échanges avec les composants externes ;
- les frontières fonctionnelles entre les modules centraux.

### 3.2 Composants externes à la plateforme centrale

Les éléments suivants ne sont pas des modules internes de la plateforme centrale :

- les bornes informatiques locales installées dans les stations ;
- les contrôleurs et équipements électroniques intégrés aux capsules ;
- les services externes, tels que les prestataires de paiement ou les services de notification et de communication.

Ils sont néanmoins pris en compte dans cette décision au titre des interfaces et des échanges nécessaires avec la plateforme centrale.

### 3.3 Limites

La présente décision ne définit pas :

- les langages, frameworks, bibliothèques ou produits logiciels ;
- le modèle détaillé des données et le schéma des bases de données ;
- les API, protocoles, formats de messages ou mécanismes cryptographiques ;
- les interfaces physiques et électroniques des capsules ;
- les processus de déploiement, l'infrastructure d'hébergement ou les mécanismes précis d'isolation d'exécution ;
- les classes, fonctions, tables, files de messages ou composants internes de chaque module.

Ces éléments feront l'objet de décisions et de spécifications spécialisées, après définition suffisante des responsabilités logicielles.

## 4. Modules principaux retenus

La plateforme centrale RAHTI est décomposée en dix modules logiciels principaux. Ces modules constituent les grands périmètres de responsabilité du cœur logiciel central.

### M01 — Gestion du réseau et des équipements

**Responsabilité :** maintenir le référentiel central des installations RAHTI et de leur organisation physique et logique.

**Périmètre général :**
- gestion et identification des stations ;
- gestion et identification des capsules ;
- rattachement des capsules à leur station ;
- représentation des installations et de leurs équipements associés ;
- conservation des informations descriptives nécessaires à l'administration du parc ;
- mise à disposition des références de station et de capsule utilisées par les autres modules.

**Frontière :** M01 détient le référentiel d'identité et de rattachement des installations et équipements. Il ne prend pas en charge le traitement métier des réservations, des paiements, des autorisations d'accès, des incidents ou des interventions, qui relèvent des modules concernés.

### M02 — Gestion des clients, réservations et sessions

**Responsabilité :** gérer le parcours opérationnel du client, depuis sa demande jusqu'à la clôture de sa session d'utilisation.

**Périmètre général :**
- prise en charge des demandes avec réservation préalable ou sur place ;
- distinction des parcours assisté et autonome ;
- gestion des références opérationnelles anonymes du client ;
- détermination de la disponibilité commerciale à partir des réservations, sessions et indisponibilités connues ;
- gestion du cycle de vie des réservations ;
- gestion du début, du suivi, de la prolongation, du transfert et de la fin des sessions.

**Frontière :** M02 gère le cycle commercial d'utilisation et les sessions. Il s'appuie sur M03 pour les informations financières, sur M04 pour les autorisations d'accès et sur M05 pour les indisponibilités techniques et opérationnelles. Il ne devient pas propriétaire des mécanismes de paiement ou de commande physique des capsules.

### M03 — Gestion commerciale et financière

**Responsabilité :** gérer les règles tarifaires et le suivi financier des opérations commerciales RAHTI.

**Périmètre général :**
- administration des tarifs et formules commerciales ;
- versionnement et programmation des tarifs ;
- détermination des montants applicables ;
- suivi des demandes et états de paiement ;
- enregistrement et traçabilité des transactions ;
- gestion des demandes et décisions de remboursement selon les règles applicables ;
- calcul et suivi des recettes ;
- rapprochement des opérations financières, y compris celles reçues des stations.

**Frontière :** M03 est propriétaire de la logique financière centrale. Les prestataires de paiement restent des services externes. M10 assure l'intégration technique de leurs échanges sans se substituer à M03 pour les décisions financières.

### M04 — Gestion des autorisations et des accès

**Responsabilité :** gérer les décisions logiques qui déterminent si une utilisation autorisée peut accéder à une capsule et selon quelles conditions.

**Périmètre général :**
- gestion des autorisations d'accès associées aux réservations ou sessions ;
- association des moyens d'accès prévus aux autorisations ;
- gestion de la validité, de la révocation et de la désactivation des autorisations ;
- récupération des moyens d'accès selon les règles applicables ;
- suivi et traçabilité des tentatives d'accès ;
- application des protections contre les tentatives répétées.

**Frontière :** M04 gère la décision logique et l'état central de l'autorisation. La transmission locale de l'autorisation relève de l'interface avec la borne. L'exécution physique de la commande relève des équipements de la capsule.

### M05 — Gestion de l'exploitation technique des capsules

**Responsabilité :** gérer les états d'exploitation des capsules et les événements qui affectent leur disponibilité technique.

**Périmètre général :**
- suivi des incidents et anomalies ;
- gestion des indisponibilités techniques ;
- suivi des opérations de nettoyage et de leur achèvement ;
- planification et suivi des opérations de maintenance ;
- enregistrement et clôture des interventions ;
- gestion du rétablissement après incident ou intervention ;
- mise à disposition des états d'exploitation nécessaires au calcul de la disponibilité commerciale.

**Frontière :** M05 gère le traitement métier des incidents, nettoyages et maintenances. M10 transporte les informations et événements techniques entre les composants ; M01 fournit le référentiel des équipements concernés.

### M06 — Gestion des opérations quotidiennes et des tâches

**Responsabilité :** organiser et suivre le travail opérationnel quotidien dans les stations.

**Périmètre général :**
- ouverture et clôture des journées d'exploitation ;
- gestion des transmissions entre équipes ;
- définition centrale des tâches opérationnelles ;
- attribution et suivi local des tâches ;
- gestion du cycle de vie, des retards et des réattributions ;
- gestion des justificatifs et des priorités ;
- contrôle de la compatibilité entre tâche et habilitations requises.

**Frontière :** M06 gère le processus des tâches. M07 fournit les informations relatives aux employés, à leurs disponibilités et à leurs habilitations professionnelles. M08 gère les permissions d'accès au logiciel, qui ne doivent pas être confondues avec les habilitations professionnelles.

### M07 — Gestion du personnel et des ressources humaines opérationnelles

**Responsabilité :** gérer les informations et processus nécessaires à l'organisation opérationnelle du personnel RAHTI.

**Périmètre général :**
- dossiers administratifs opérationnels des employés ;
- affectations aux stations ;
- horaires, présences et pointages ;
- retards, absences, pauses et remplacements ;
- suivi des heures supplémentaires selon les règles applicables ;
- badges et codes personnels de pointage ;
- compétences, formations et habilitations professionnelles ;
- contrôles complémentaires de présence prévus par les décisions métier, sous réserve de leurs conditions de conformité.

**Frontière :** M07 couvre la gestion opérationnelle du personnel et le suivi des présences. Il ne constitue pas un système complet de paie. Les habilitations professionnelles qu'il gère sont distinctes des rôles et permissions informatiques gérés par M08.

### M08 — Administration et gouvernance du système

**Responsabilité :** administrer les utilisateurs professionnels, les responsabilités et les règles d'accès à la plateforme centrale.

**Périmètre général :**
- gestion des comptes des utilisateurs professionnels ;
- gestion des rôles, permissions et responsabilités attribuées ;
- contrôle des accès aux fonctions et données ;
- application des périmètres d'accès par station et à l'échelle du réseau ;
- administration centrale des paramètres et règles relevant de la gouvernance ;
- traçabilité des opérations d'administration sensibles.

**Frontière :** M08 gère l'identité applicative, les permissions et la gouvernance d'accès au logiciel. Il ne gère ni les dossiers opérationnels du personnel ni les habilitations professionnelles, qui relèvent de M07.

### M09 — Supervision, audit, alertes et rapports

**Responsabilité :** fournir une vision consolidée de l'activité RAHTI et assurer le suivi transversal des événements importants.

**Périmètre général :**
- supervision centralisée des stations et du réseau ;
- consolidation des indicateurs opérationnels et financiers ;
- journal d'audit central et consultation organisée par station ;
- génération et suivi des alertes et notifications ;
- tableaux de bord et rapports périodiques ;
- exportation et diffusion des rapports selon les permissions ;
- suivi des alertes d'urgence et de leur traitement logiciel.

**Frontière :** M09 consolide, présente et signale les informations issues des modules métier. Il ne remplace pas ces modules pour les décisions métier ni M10 pour le transport technique des échanges.

### M10 — Intégration et coordination des communications

**Responsabilité :** assurer les échanges techniques entre la plateforme centrale et les composants ou services externes du système RAHTI.

**Périmètre général :**
- échanges avec les bornes locales des stations ;
- réception des états, événements et résultats transmis par les bornes ;
- transmission aux bornes des informations, configurations et autorisations destinées à leur périmètre ;
- coordination des échanges avec les prestataires et services externes ;
- prise en charge technique des échanges interrompus, repris ou retransmis ;
- coordination des mécanismes de synchronisation et de réconciliation avec les stations après reconnexion.

**Frontière :** M10 est responsable du transport, de l'intégration et de la coordination technique des échanges. Il ne devient pas propriétaire des règles métier : les réservations restent sous M02, les paiements sous M03, les autorisations sous M04, les incidents et états d'exploitation sous M05, et ainsi de suite.

## 5. Interfaces avec les composants externes

### 5.1 Plateforme centrale et bornes locales

La communication entre la plateforme centrale et les capsules est médiée par la borne locale de la station. La plateforme centrale ne commande donc pas directement les contrôleurs électroniques des capsules dans l'architecture de référence.

Les échanges centraux-locaux couvrent notamment :

- **du central vers la borne :** les règles et paramètres préalablement autorisés, les informations nécessaires aux opérations locales, les autorisations destinées à être exécutées localement et les éléments de configuration relevant du périmètre central ;
- **de la borne vers le central :** les états et événements locaux, les informations d'exploitation, les résultats des opérations locales, les événements de paiement vérifiables, les tentatives d'accès et les données à synchroniser après une interruption.

En fonctionnement connecté, les décisions métier centrales restent sous la responsabilité des modules concernés. En fonctionnement dégradé, la borne n'applique que les règles et paramètres préalablement transmis et encore valides, dans les limites définies par DOC-01, DOC-02 et DOC-03.

### 5.2 Borne locale et équipements des capsules

La borne locale communique avec les contrôleurs électroniques des capsules sur le réseau local de la station. Les équipements des capsules exécutent physiquement les commandes autorisées dans les limites de leurs capacités et transmettent à la borne les états et événements disponibles.

La plateforme centrale reçoit ces informations par l'intermédiaire de M10 et de la borne locale. Les décisions métier qui en résultent restent prises par les modules centraux propriétaires des domaines concernés.

### 5.3 Services externes

Les échanges avec les prestataires de paiement, les services de notification et les autres services externes sont intégrés par les mécanismes relevant de M10. Le traitement métier du résultat reçu reste sous la responsabilité du module propriétaire du domaine concerné, notamment M03 pour les paiements et M09 pour les notifications, alertes et rapports.

Les protocoles et contrats précis de ces interfaces restent à définir.

## 6. Principes de responsabilité et de collaboration entre modules

Les principes suivants sont retenus :

1. Chaque module possède un périmètre fonctionnel identifiable et une responsabilité principale.
2. Un module ne doit pas devenir le propriétaire concurrent des données métier ou des décisions relevant d'un autre module.
3. Les échanges entre modules doivent respecter les responsabilités définies dans la présente décision.
4. Les règles métier demeurent dans les modules métier concernés ; M10 ne constitue pas un moteur central de règles métier.
5. Les fonctions transversales de sécurité, de traçabilité, d'intégrité, de disponibilité, de confidentialité et de maintenabilité s'appliquent à tous les modules selon DOC-04.
6. Les interfaces entre modules et avec les composants externes devront permettre de préserver la cohérence et la traçabilité des opérations.
7. La décomposition retenue doit rester compatible avec l'évolution du réseau depuis la station pilote et ses quatre capsules vers plusieurs stations.

## 7. Correspondance synthétique avec les exigences validées

| Module | Références fonctionnelles et métier principales |
|---|---|
| M01 | DOC-00 §§ 6.1, 6.2 et 7.1 ; DOC-01 §§ 5.1, 5.2 et 7.1 ; DOC-03 § 6.1. |
| M02 | DOC-02 DMB-01 à DMB-12, DMB-41 et DMB-42 ; DOC-03 § 7.1, FR-CLI-001 à FR-CLI-012 et § 7.5, FR-GOV-007 à FR-GOV-008. |
| M03 | DOC-00 §§ 6.4 et 6.5 ; DOC-02 DMB-13 à DMB-24 ; DOC-03 § 7.2, FR-FIN-001 à FR-FIN-016. |
| M04 | DOC-00 § 6.6 ; DOC-02 DMB-25 à DMB-29 ; DOC-03 § 7.3, FR-ACC-001 à FR-ACC-007. |
| M05 | DOC-00 §§ 6.8 et 6.9 ; DOC-02 DMB-09, DMB-10 et DMB-30 à DMB-34 ; DOC-03 § 7.4, FR-OPS-001 à FR-OPS-008. |
| M06 | DOC-02 DMB-58 à DMB-68 ; DOC-03 § 7.8, FR-TASK-001 à FR-TASK-013. |
| M07 | DOC-02 DMB-69 à DMB-87 ; DOC-03 § 7.9, FR-HR-001 à FR-HR-021. |
| M08 | DOC-02 DMB-35, DMB-36, DMB-67 et DMB-80 ; DOC-03 § 7.5, FR-GOV-001 et FR-GOV-002. |
| M09 | DOC-00 §§ 6.9 à 6.11 ; DOC-02 DMB-32, DMB-37 à DMB-40 et DMB-52 à DMB-57 ; DOC-03 § 7.5, FR-GOV-003 à FR-GOV-006 et § 7.7, FR-SAF-001 à FR-SAF-006. |
| M10 | DOC-00 §§ 6.7 et 7 ; DOC-01 §§ 7.1 à 7.4 ; DOC-02 DMB-43 à DMB-51 ; DOC-03 § 7.6, FR-RES-001 à FR-RES-010. |

DOC-04 s'applique transversalement aux dix modules. Il ne crée pas, à lui seul, un module métier supplémentaire.

## 8. Décision

La décomposition de la plateforme centrale RAHTI en dix modules logiciels principaux, tels que définis à la section 4, est **VALIDÉE** :

- M01 — Gestion du réseau et des équipements ;
- M02 — Gestion des clients, réservations et sessions ;
- M03 — Gestion commerciale et financière ;
- M04 — Gestion des autorisations et des accès ;
- M05 — Gestion de l'exploitation technique des capsules ;
- M06 — Gestion des opérations quotidiennes et des tâches ;
- M07 — Gestion du personnel et des ressources humaines opérationnelles ;
- M08 — Administration et gouvernance du système ;
- M09 — Supervision, audit, alertes et rapports ;
- M10 — Intégration et coordination des communications.

Cette validation porte sur le niveau de décomposition et les responsabilités générales définies dans la présente décision. Elle ne vaut pas validation anticipée des sous-modules, des modèles de données, des contrats d'interface ou des choix technologiques qui restent à spécifier.

## 9. Étapes de conception suivantes

La prochaine étape consiste à approfondir M01 — Gestion du réseau et des équipements, afin de préciser son périmètre interne, ses responsabilités détaillées, ses données de référence et ses interactions avec les autres modules.

L'approfondissement des autres modules sera réalisé progressivement selon la même méthode, en maintenant la traçabilité vers les documents validés.

## 10. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 1.0 | 29/12/2026 | Première décomposition validée de la plateforme centrale en dix modules logiciels principaux. | VALIDATED |

**Statut du document : VALIDATED — VERSION 1.0.**

**Fin du document — `DEC-IMP-002.md`**
