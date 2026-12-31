# DEC_IMP_002_M01 — Spécification détaillée du module M01

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M01 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M01 Gestion du réseau et des équipements |
| Version | 1.0 |
| Statut | VALIDATED |
| Date de validation | 30 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` — Décomposition de la plateforme centrale RAHTI en modules logiciels |
| Module concerné | M01 — Gestion du réseau et des équipements |

---

## 1. Objet du document

Le présent document approfondit exclusivement le module **M01 — Gestion du réseau et des équipements** de la plateforme centrale RAHTI.

Il transforme la responsabilité générale définie dans `DEC_IMP_002.md` en une première spécification orientée vers l'exécution réelle du logiciel. Il décrit les objets administrés par M01, les opérations que le logiciel devra réaliser, les contrôles associés, les résultats attendus, les erreurs à traiter et les interactions avec les autres modules.

Cette spécification doit constituer un appui pour la conception technique, le développement et les tests de M01 lorsque les choix technologiques auront été sélectionnés.

Le document ne choisit aucune technologie et ne définit ni schéma physique de base de données, ni API, ni protocole de communication, ni structure de classes ou de fonctions.

## 2. Références et autorité documentaire

Les références suivantes encadrent la spécification de M01 :

| Référence | Document | Sections ou exigences utilisées |
|---|---|---|
| DOC-00 | `00_PROJECT_VISION.md`, version 1.0 | §§ 6.1, 6.2, 6.7, 7.1 à 7.3 et 8.1 à 8.3 : installations, capsules, équipements, système central, borne locale, séparation des responsabilités, évolutivité et indépendance vis-à-vis des fabricants. |
| DOC-01 | `01_PROJECT_SCOPE.md`, version 1.1 | §§ 5.1, 5.2, 5.7, 7.1 à 7.4 et 12 : stations, capsules, borne locale, responsabilités centrale / locale / équipements et contraintes de conception. |
| DOC-02 | `02_BUSINESS_REQUIREMENTS.md`, version 1.0 | DMB-09 et DMB-10 ; DMB-30 à DMB-34 ; DMB-35 à DMB-37 ; DMB-43 à DMB-51. |
| DOC-03 | `03_FUNCTIONAL_REQUIREMENTS.md`, version 1.0 | § 6.1 ; FR-OPS-001 à FR-OPS-008 ; FR-GOV-001 à FR-GOV-003 ; FR-RES-001 à FR-RES-010. Ces exigences encadrent les interactions de M01 avec les modules propriétaires des opérations correspondantes. |
| DOC-04 | `04_NON_FUNCTIONAL_REQUIREMENTS.md`, version 1.0 | NFR-REL-001 et NFR-REL-002 ; NFR-SCAL-001 et NFR-SCAL-002 ; NFR-INT-001 et NFR-INT-002 ; NFR-MAINT-001 à NFR-MAINT-003 ; exigences transversales de sécurité, de traçabilité et d'observabilité. |
| DEC_IMP_002 | `DEC_IMP_002.md` | Section 4, M01 ; section 5, interfaces externes ; section 6, principes de responsabilité et de collaboration entre modules. |

Les documents DOC-00 à DOC-04 et la décision parente restent les références normatives. Le présent document ne les remplace pas et ne modifie aucune décision métier validée.

### 2.1 Règle de lecture des éléments de cette spécification

Les éléments sont distingués selon leur niveau d'autorité :

- **Règle établie** : obligation ou responsabilité explicitement définie dans un document de référence validé.
- **Comportement de référence M01** : séquence de traitement, contrôles, résultats et comportements d'erreur définis par la présente spécification. Leur validation fixe le comportement attendu du module, dans les limites des décisions et paramètres explicitement laissés ouverts.
- **À décider** : information, valeur ou règle qui n'est pas définie par les documents de référence et qui demeure à arbitrer. Lorsqu'une opération dépend d'un tel point, elle ne peut pas être exécutée au-delà du comportement conservatoire indiqué dans la présente spécification tant que la décision correspondante n'est pas prise.

La validation de ce document approuve le périmètre de M01, ses responsabilités internes, les opérations et contrôles décrits, ses frontières avec les autres modules et les critères de vérification. Elle ne transforme pas les points du registre de la section 11 en décisions déjà prises. Elle ne crée pas non plus de nouvelles règles métier concernant le transfert ou le retrait d'équipements.

## 3. Périmètre de M01

### 3.1 Responsabilité retenue

M01 maintient le référentiel central des installations RAHTI et de leur organisation physique et logique.

Il est responsable de :

- la gestion et l'identification des stations ;
- la gestion et l'identification des capsules ;
- le rattachement des capsules à leur station ;
- la représentation des installations et des équipements qui leur sont associés ;
- la conservation des informations descriptives nécessaires à l'administration du parc ;
- la mise à disposition des références de station, de capsule et d'équipement utilisées par les autres modules.

### 3.2 Éléments inclus

M01 couvre le référentiel central des objets suivants :

1. **Station RAHTI** : site d'exploitation auquel sont rattachés les capsules, les équipements locaux et les données d'exploitation.
2. **Capsule RAHTI** : unité de repos identifiée individuellement et rattachée à une station.
3. **Borne locale RAHTI** : équipement informatique local associé à une station et servant d'intermédiaire entre la plateforme centrale et les équipements des capsules.
4. **Équipement associé** : composant matériel ou électronique identifié et rattaché à une station, à une capsule ou à un autre élément de l'installation, selon sa fonction et son organisation réelle.
5. **Relation de rattachement** : lien explicite entre les éléments de l'installation, notamment station–capsule et station–borne.

La liste des catégories détaillées d'équipements dépendra des interfaces et capacités réellement disponibles auprès des fournisseurs. M01 doit permettre de représenter ces éléments sans présumer prématurément d'un fabricant ou d'un modèle matériel particulier.

### 3.3 Éléments exclus

M01 ne prend pas en charge :

- les demandes clients, réservations, sessions et détermination de la disponibilité commerciale : M02 ;
- les tarifs, paiements, remboursements et recettes : M03 ;
- les autorisations logiques d'accès : M04 ;
- les états opérationnels, incidents, nettoyages, maintenances et rétablissements : M05 ;
- l'organisation des tâches et des journées d'exploitation : M06 ;
- les dossiers, affectations, présences, pointages et habilitations professionnelles des employés : M07 ;
- les comptes, rôles, permissions et responsabilités d'accès au logiciel : M08 ;
- la supervision, l'audit, les alertes, les tableaux de bord et les rapports : M09 ;
- le transport des messages, la communication avec les bornes, l'intégration des équipements et la synchronisation : M10 ;
- la conception, l'installation, la configuration physique, la réparation ou la maintenance matérielle des équipements.

### 3.4 Frontière avec les notions d'état

M01 détient l'identité et les rattachements des éléments du parc. Il ne devient pas propriétaire de leur état opérationnel.

La distinction suivante doit être préservée :

| Notion | Propriétaire fonctionnel | Rôle de M01 |
|---|---|---|
| Existence et identité d'une station | M01 | Créer, maintenir et fournir la référence. |
| Existence et identité d'une capsule | M01 | Créer, maintenir et fournir la référence. |
| Rattachement capsule–station | M01 | Maintenir le lien de référence. |
| Existence et identité d'une borne ou d'un équipement | M01 | Référencer l'équipement et son rattachement. |
| État technique d'une capsule ou d'un équipement | M05, à partir des informations disponibles et des échanges intégrés par M10 | Fournir l'identité de l'objet concerné. |
| Disponibilité commerciale d'une capsule | M02 | Fournir l'identité et le rattachement nécessaires au calcul. |
| État de communication et transmission des événements | M10, avec les traitements métier concernés | Fournir les références permettant de rattacher les échanges. |

Un enregistrement présent dans M01 ne signifie donc pas que l'équipement est installé, connecté, techniquement opérationnel ou commercialement disponible.

## 4. Organisation interne retenue

M01 est organisé en trois sous-domaines fonctionnels. Cette décomposition interne est validée par la présente spécification.

### M01.1 — Référentiel des stations

Responsabilités :

- créer et identifier une station ;
- consulter sa fiche de référence ;
- modifier les informations descriptives autorisées ;
- gérer son état administratif dans le référentiel, selon un cycle de vie qui reste à valider ;
- fournir l'identité et les informations de référence de la station aux autres modules.

### M01.2 — Référentiel des capsules

Responsabilités :

- créer et identifier une capsule ;
- rattacher la capsule à une station ;
- consulter sa fiche de référence ;
- modifier les informations descriptives autorisées ;
- gérer son rattachement selon une procédure contrôlée ;
- gérer son état administratif dans le référentiel, selon un cycle de vie qui reste à valider ;
- fournir l'identité et le rattachement de la capsule aux autres modules.

### M01.3 — Référentiel des équipements et de la structure de l'installation

Responsabilités :

- enregistrer une borne locale et les autres équipements identifiés comme nécessaires à la gestion du parc ;
- rattacher chaque équipement à l'élément de l'installation auquel il appartient ;
- représenter les relations structurelles entre station, borne, capsule et équipements associés ;
- conserver les informations descriptives et d'identification disponibles ;
- fournir les références nécessaires à M10 et aux autres modules.

La granularité exacte des catégories d'équipements et de leurs relations reste à établir à partir des spécifications et interfaces matérielles retenues.

## 5. Objets de référence et informations à gérer

Cette section définit les catégories d'informations nécessaires au fonctionnement de M01. Elle ne constitue pas encore un schéma de données et ne fixe pas les noms, types ou formats des champs techniques.

### 5.1 Fiche de station

La fiche de station doit permettre de :

- identifier la station sans ambiguïté dans le réseau RAHTI ;
- conserver les informations descriptives nécessaires à son identification et à son administration ;
- distinguer la station de ses capsules et de ses équipements ;
- retrouver les éléments de parc qui lui sont rattachés ;
- fournir une référence stable aux opérations enregistrées dans les autres modules.

**À décider :** liste des informations obligatoires et facultatives, règle de génération ou de saisie de l'identifiant RAHTI, format de l'identifiant, éventuelle référence externe, données géographiques ou administratives à conserver, et cycle de vie administratif d'une station.

### 5.2 Fiche de capsule

La fiche de capsule doit permettre de :

- identifier chaque capsule de manière unique dans RAHTI ;
- retrouver la station à laquelle elle est rattachée ;
- conserver les informations descriptives nécessaires à l'administration du parc ;
- distinguer l'identité permanente de la capsule de ses états opérationnels qui évoluent dans M05 ;
- retrouver les équipements associés à la capsule lorsqu'ils sont recensés dans M01 ;
- fournir une référence stable aux réservations, sessions, autorisations, incidents, interventions et rapports.

**Règle établie :** chaque capsule doit être identifiée de manière unique et associée à une station (DOC-01 §5.2).

**À décider :** liste des informations obligatoires et facultatives ; mode de génération ou de saisie de l'identifiant RAHTI ; conservation du numéro de série ou d'une référence fournisseur lorsqu'elle existe ; informations de modèle, de capacité et de caractéristiques nécessaires ; règles d'immuabilité de l'identifiant.

### 5.3 Fiche de borne locale

La fiche de borne doit permettre d'identifier la borne locale RAHTI et de la rattacher à la station qu'elle dessert.

Elle doit notamment permettre aux autres modules de retrouver la borne concernée par les échanges et les événements d'une station.

**Règle établie :** la borne locale est un équipement informatique installé dans la station ; elle assure la communication centrale–locale et la communication locale avec les contrôleurs des capsules. Dans le pilote, le principe de référence est une borne gérant les quatre capsules de la station (DOC-01 §§7.2 et 7.3).

**À décider :** cardinalité applicable au-delà du pilote, informations descriptives nécessaires, mode d'identification, cycle de remplacement et traitement du changement de borne.

### 5.4 Fiche d'équipement associé

La fiche d'un équipement associé doit permettre, lorsque cet équipement doit être identifié individuellement :

- de l'identifier dans le référentiel RAHTI ;
- de conserver sa catégorie fonctionnelle ;
- de conserver les références fabricant ou fournisseur disponibles ;
- de le rattacher à l'élément de l'installation qu'il équipe ;
- de retrouver les informations de compatibilité ou de capacité qui auront été qualifiées et documentées.

**À décider :** quelles catégories d'équipements sont gérées individuellement par M01, lesquelles restent décrites au niveau de la fiche de capsule ou de borne, et quelles données techniques sont nécessaires au-delà de la référence fournisseur.

### 5.5 Rattachements structurels

Le référentiel doit représenter au minimum :

- le rattachement d'une capsule à une station ;
- le rattachement d'une borne locale à sa station ;
- le rattachement des équipements identifiés à la capsule, à la borne ou à la station qu'ils concernent.

Les relations doivent être explicites et vérifiables. M01 ne doit pas déduire un rattachement à partir d'une simple ressemblance de nom, d'adresse ou de référence fournisseur.

**À décider :** cardinalités générales, autorisation de plusieurs bornes par station, prise en charge de plusieurs contrôleurs par capsule, règles de remplacement d'un équipement et historique des relations successives.

## 6. Opérations logicielles prises en charge

Les opérations ci-dessous décrivent le fonctionnement attendu à un niveau logique. Les écrans, mécanismes de saisie, APIs, transactions techniques et choix de stockage seront définis ultérieurement.

### 6.1 Consulter le référentiel

**Déclencheur :** un utilisateur ou un autre module demande la consultation d'une station, d'une capsule, d'une borne ou d'un équipement.

**Traitement attendu :**
1. Recevoir la demande avec la référence de l'objet recherché ou les critères de recherche autorisés.
2. Vérifier que la demande porte sur une catégorie d'objet prise en charge par M01.
3. Obtenir de M08 la vérification des permissions et du périmètre de consultation lorsque la demande provient d'un utilisateur.
4. Rechercher l'objet dans le référentiel.
5. Retourner les informations de référence et les rattachements connus, sans présenter comme actuels des états opérationnels que M01 ne possède pas.

**Résultat :** fiche de référence trouvée, liste de résultats ou résultat explicite « non trouvé ».

**Cas à traiter :** référence inconnue, critère invalide, objet hors du périmètre autorisé, résultat vide et données de rattachement incohérentes.

### 6.2 Enregistrer une nouvelle station

**Déclencheur :** demande de création d'une station dans le réseau RAHTI par une personne ou un processus habilité.

**Traitement de référence :**
1. Recevoir les informations descriptives de la station.
2. Vérifier l'autorisation de création au moyen de M08.
3. Vérifier la présence des informations obligatoires, dont la liste reste à valider.
4. Vérifier qu'aucun enregistrement existant ne possède déjà l'identifiant fourni ou les références externes déclarées comme uniques.
5. Déterminer l'identifiant RAHTI selon une règle qui reste à décider.
6. Enregistrer la station dans le référentiel avec un état administratif initial qui reste à définir.
7. Enregistrer la trace de création par le mécanisme transversal d'audit relevant de M09.
8. Rendre la référence de station disponible aux autres modules.

**Résultat attendu :** station enregistrée et identifiable, avec confirmation de sa référence. Cet enregistrement ne vaut pas, à lui seul, validation de l'installation physique ni mise en exploitation de la station.

**Contrôles et refus :** utilisateur non habilité, informations obligatoires absentes, conflit d'identité, référence invalide ou incohérence empêchant l'enregistrement.

**À valider :** moment auquel une station nouvellement enregistrée devient utilisable par les autres modules ; distinction éventuelle entre station enregistrée, préparée et mise en exploitation.

### 6.3 Modifier les informations d'une station

**Déclencheur :** demande de modification d'une fiche de station existante.

**Traitement de référence :**
1. Recevoir la référence de la station et les informations à modifier.
2. Vérifier les droits de modification et le périmètre d'accès au moyen de M08.
3. Vérifier que la station existe.
4. Identifier les champs modifiables et les champs d'identification qui ne peuvent pas être changés directement ; cette liste reste à définir.
5. Vérifier les nouvelles valeurs et détecter les conflits d'unicité.
6. Enregistrer les modifications sans perdre l'information antérieure nécessaire à la traçabilité.
7. Enregistrer la trace de modification via le mécanisme d'audit de M09.
8. Informer les modules concernés lorsque la modification affecte une donnée de référence qu'ils utilisent.

**Résultat attendu :** fiche mise à jour ou refus explicite, avec conservation de la traçabilité.

**À décider :** champs modifiables, règles de versionnement, effet d'une modification sur les données historiques et modalités de notification aux modules dépendants.

### 6.4 Enregistrer une nouvelle capsule et la rattacher à une station

**Déclencheur :** demande d'ajout d'une capsule au parc RAHTI.

**Traitement de référence :**
1. Recevoir les informations descriptives de la capsule et la référence de la station de destination.
2. Vérifier l'autorisation de création et de rattachement au moyen de M08.
3. Vérifier que la station de destination existe et peut recevoir un nouvel équipement selon son état administratif, une fois ce cycle défini.
4. Vérifier que la capsule n'est pas déjà enregistrée sous le même identifiant RAHTI ou une référence externe déclarée unique.
5. Vérifier que les informations obligatoires de la capsule sont présentes.
6. Créer la fiche de capsule et le rattachement à la station dans une opération cohérente : le logiciel ne doit pas laisser une capsule nouvellement créée dans un état de rattachement partiel non identifié.
7. Enregistrer la trace de création et de rattachement via le mécanisme d'audit de M09.
8. Rendre l'identité de la capsule et son rattachement disponibles à M02, M04, M05, M09 et M10 selon leurs besoins.

**Résultat attendu :** capsule enregistrée, identifiée de manière unique et rattachée à une station déterminée. Cet enregistrement ne vaut pas, à lui seul, confirmation de son installation physique, de sa connexion, de son état technique opérationnel ou de sa disponibilité commerciale.

**Contrôles et refus :** station inconnue, référence de capsule déjà utilisée, données obligatoires absentes, permission insuffisante ou rattachement incompatible.

**Règle établie :** une capsule doit avoir une identification unique et être associée à une station (DOC-01 §5.2).

**À décider :** champs requis, règle d'identification, statut initial du référentiel et condition distincte de mise en exploitation de la capsule.

### 6.5 Modifier les informations d'une capsule

**Déclencheur :** demande de modification d'une fiche de capsule.

**Traitement de référence :**
1. Recevoir la référence de capsule et les informations à modifier.
2. Vérifier les permissions avec M08.
3. Vérifier que la capsule existe.
4. Séparer les données descriptives de M01 des informations d'état ou de disponibilité gérées par M05 et M02.
5. Valider les changements et vérifier les éventuels conflits de référence.
6. Enregistrer les modifications sans écraser l'historique nécessaire.
7. Tracer la modification via M09.
8. Signaler aux modules consommateurs les changements de référence qui les concernent.

**Résultat attendu :** fiche de capsule mise à jour, ou refus motivé.

**Contrôle essentiel :** M01 ne doit pas permettre de modifier directement dans la fiche de référence un état de panne, de nettoyage, de maintenance, de disponibilité commerciale ou de session. Ces informations relèvent des modules propriétaires.

### 6.6 Enregistrer et rattacher une borne locale

**Déclencheur :** préparation d'une borne pour une station, ajout d'une borne ou remplacement d'un équipement existant.

**Traitement de référence :**
1. Recevoir les informations permettant d'identifier la borne et sa station de rattachement.
2. Vérifier l'autorisation et l'existence de la station.
3. Vérifier que la borne n'est pas déjà rattachée de manière incompatible à une autre station.
4. Enregistrer l'identité de la borne et son rattachement.
5. Tracer l'opération via M09.
6. Mettre à disposition de M10 les références nécessaires pour préparer l'intégration et les échanges avec cette borne.

**Résultat attendu :** borne référencée et rattachée à une station. Cet enregistrement ne vaut pas activation technique, authentification, configuration, connexion ou mise en service de la borne.

**Limite :** cette opération ne configure pas la borne, ne l'authentifie pas techniquement, ne teste pas sa connectivité et ne confirme pas son fonctionnement. Ces responsabilités relèvent des mécanismes de M10 et des spécifications de la borne.

**À décider :** cardinalité borne–station hors pilote, procédure de remplacement, traitement de l'ancienne borne et conditions de prise en compte de la nouvelle borne dans les échanges.

### 6.7 Enregistrer un équipement associé et son rattachement

**Déclencheur :** ajout d'un contrôleur ou d'un autre équipement dont l'identification individuelle est nécessaire à l'exploitation logicielle.

**Traitement de référence :**
1. Recevoir la catégorie de l'équipement, ses références d'identification disponibles et l'élément auquel il doit être rattaché.
2. Vérifier l'autorisation de l'opération et l'existence de l'élément parent.
3. Vérifier les règles d'unicité applicables à l'identifiant RAHTI et aux références externes disponibles.
4. Vérifier que la catégorie d'équipement peut être rattachée à ce type d'élément selon le modèle de structure retenu.
5. Enregistrer l'équipement et son rattachement de façon cohérente.
6. Tracer l'opération et rendre la référence exploitable par M10.

**Résultat attendu :** équipement enregistré et rattaché à un élément déterminé de l'installation.

**À décider :** nomenclature des catégories, niveau de granularité, attributs nécessaires, règles de compatibilité et informations que M10 exige pour établir la communication.

### 6.8 Modifier un rattachement ou transférer une capsule ou un équipement

**Déclencheur :** demande de changement de station ou de parent d'un équipement.

**Traitement de référence :**
1. Recevoir l'objet concerné, son rattachement actuel et le rattachement cible.
2. Vérifier les droits de l'utilisateur et l'existence des deux éléments concernés.
3. Vérifier que le changement est structurellement permis.
4. Vérifier les dépendances opérationnelles auprès des modules propriétaires : réservations et sessions (M02), états et interventions (M05), autorisations d'accès (M04), tâches en cours (M06) et intégrations locales (M10), selon les cas.
5. Si le changement risque de rendre incohérentes des opérations en cours ou des références historiques, le refuser ou le maintenir en attente d'une procédure validée.
6. Exécuter le changement de rattachement uniquement si une procédure de transfert applicable a été préalablement décidée et si toutes ses conditions sont satisfaites ; sinon, conserver le rattachement existant et refuser ou maintenir la demande en attente.
7. Si le transfert est autorisé, enregistrer le nouveau rattachement sans effacer l'ancien lien historique, tracer le changement via M09 et informer les modules concernés.

**Résultat attendu :** changement accepté et historisé, ou refus/mise en attente avec motif explicite.

**Limite de validité :** les documents validés n'autorisent pas encore les transferts de capsules ou d'équipements entre stations ni leurs conditions. La séquence ci-dessus définit le contrôle et le traitement conservatoire d'une demande ; elle n'autorise pas l'exécution effective du transfert. Tant qu'une procédure de transfert n'a pas été explicitement décidée, M01 doit refuser ou maintenir la demande en attente et préserver le rattachement existant.

**À décider :** conditions de transfert, périodes autorisées, traitement des réservations et sessions, traitement des journaux historiques, validations nécessaires et moment où M10 applique le nouveau rattachement.

### 6.9 Suspendre, retirer ou remplacer une station, une capsule ou un équipement

**Déclencheur :** demande de suspension, retrait du parc ou remplacement d'un élément.

**Traitement de référence :**
1. Identifier l'élément et la nature de l'opération demandée.
2. Vérifier les permissions avec M08.
3. Rechercher les dépendances et opérations en cours auprès des modules concernés.
4. Vérifier qu'aucune référence historique ne sera détruite ou rendue inexploitable.
5. Appliquer uniquement une opération de cycle de vie dont les états et conditions auront été approuvés.
6. Tracer la décision et ses effets via M09.
7. Informer les modules consommateurs et M10 si l'élément ne doit plus être utilisé dans de nouveaux échanges.

**Résultat attendu :** élément maintenu, suspendu, retiré ou remplacé selon un état de cycle de vie qui reste à définir.

**Limite de validité :** tant que les états et transitions du cycle de vie n'ont pas été décidés, M01 peut recevoir et contrôler une demande de suspension, de retrait ou de remplacement, mais ne doit pas exécuter le changement de cycle de vie. Il conserve l'état de référence existant et fournit un refus ou une mise en attente explicite.

**À décider impérativement :** vocabulaire et transitions du cycle de vie ; suppression physique ou retrait logique ; conditions bloquant un retrait ; effet sur l'historique, les réservations, les sessions, les permissions, les données locales et les rapports.

Aucune suppression définitive n'est autorisée par la présente spécification.

## 7. Règles de traitement transversales de M01

Les règles suivantes encadrent les opérations définies ci-dessus.

### 7.1 Contrôle des permissions

Toute opération initiée par un utilisateur doit être soumise au contrôle des rôles, permissions, responsabilités et périmètres relevant de M08. Le fait de connaître une référence de station ou de capsule ne confère aucun droit de création, de modification ou de consultation.

Les accès doivent respecter le cloisonnement par station défini dans les exigences de gouvernance.

### 7.2 Cohérence des références et des rattachements

Avant de valider une opération, M01 doit vérifier l'existence et la cohérence des références qu'elle utilise. Une capsule ne peut pas être rattachée à une station inexistante. Un équipement ne peut pas être rattaché à un parent absent ou incompatible avec les règles de structure adoptées.

La création d'un objet et de son rattachement obligatoire doit être traitée comme une opération cohérente : M01 ne doit pas exposer un état partiel comme un enregistrement terminé.

### 7.3 Unicité et stabilité des identifiants

L'identification unique des capsules est explicitement exigée par DOC-01 §5.2. Chaque station et chaque équipement référencé doivent également pouvoir être distingués sans ambiguïté dans les opérations de M01.

Le mécanisme de génération, le format, la portée d'unicité et les règles de modification des identifiants RAHTI restent à décider. Les références fabricant ou fournisseur, lorsqu'elles existent, doivent être distinguées de la référence interne RAHTI.

La possibilité de modifier ou de réutiliser un identifiant ne doit pas être présumée. Une règle doit être validée avant implémentation.

### 7.4 Conservation de l'historique et traçabilité

Les créations, modifications, rattachements, transferts, suspensions, retraits et remplacements doivent pouvoir être retracés selon les exigences d'audit et de conservation applicables.

M01 fournit les informations nécessaires à la traçabilité de ses opérations. La centralisation, la consultation et la protection du journal d'audit relèvent de M09, conformément à DMB-37 et FR-GOV-003.

Une modification du référentiel ne doit pas réécrire silencieusement le contexte d'une opération historique déjà enregistrée dans un autre module.

### 7.5 Cohérence avec les états opérationnels

M01 ne doit pas modifier directement les états techniques détenus par M05 ou la disponibilité commerciale calculée par M02.

Une station ou une capsule enregistrée dans M01 n'est pas automatiquement déclarée en service, connectée, disponible ou prête à accueillir un client.

### 7.6 Retransmissions et reprises

Les demandes de création ou de modification répétées à la suite d'une interruption ne doivent pas produire plusieurs objets ou plusieurs rattachements identiques involontaires. Les règles d'identification des demandes répétées et les mécanismes de reprise devront respecter NFR-REL-002.

Le mécanisme technique précis permettant de reconnaître une répétition reste à définir lors de la conception technique.

### 7.7 Évolution et compatibilité

L'ajout d'une station, d'une capsule ou d'un modèle d'équipement ne doit pas imposer une modification des règles métier des autres modules lorsque les capacités et interfaces nécessaires sont compatibles.

Les évolutions du référentiel et des catégories d'équipements doivent faire l'objet d'une analyse d'impact et de tests de non-régression, conformément à NFR-SCAL-001, NFR-SCAL-002, NFR-INT-001 et NFR-MAINT-001.

## 8. Interactions de M01 avec les autres modules

| Module | Informations échangées avec M01 | Limite de responsabilité |
|---|---|---|
| M02 — Clients, réservations et sessions | Références de stations et de capsules, rattachements et informations de référence nécessaires aux demandes et sessions. | M02 détermine la disponibilité commerciale et gère les réservations et sessions. |
| M03 — Commercial et financier | Références de station et, si nécessaire, de capsule pour rattacher les opérations financières à leur contexte. | M03 gère les tarifs, paiements, remboursements et recettes. |
| M04 — Autorisations et accès | Références de capsules et rattachements nécessaires aux autorisations. | M04 décide et gère les autorisations logiques d'accès. |
| M05 — Exploitation technique | Références des stations, capsules et équipements concernés par un état technique, un incident, un nettoyage ou une maintenance. | M05 possède les états opérationnels, incidents et interventions. |
| M06 — Tâches et opérations quotidiennes | Références des stations, capsules et équipements concernés par les tâches. | M06 gère les tâches, journées et transmissions. |
| M07 — Personnel | Références des stations utilisées pour les affectations et le suivi opérationnel. | M07 gère les employés, affectations, présences et habilitations professionnelles. |
| M08 — Administration et gouvernance | Références des stations utiles aux périmètres d'accès et aux responsabilités attribuées. | M08 décide les permissions et contrôle les accès logiciels. |
| M09 — Supervision, audit et rapports | Références de station, capsule et équipement pour organiser les journaux, indicateurs et rapports. | M09 centralise et présente les informations de supervision et d'audit. |
| M10 — Intégration et communications | Références des bornes, capsules et équipements ; relations structurelles nécessaires au routage et à l'association des messages. | M10 communique avec les composants externes, traite les échanges et coordonne la synchronisation. |

### 8.1 Interaction particulière avec M10

M01 ne communique jamais directement avec les contrôleurs électroniques des capsules.

Lorsqu'un message provenant d'une borne ou d'un équipement atteint la plateforme centrale :

1. M10 reçoit et traite techniquement l'échange selon le contrat d'interface qui sera défini.
2. Les références d'équipement, de capsule et de station sont rapprochées du référentiel M01 afin d'identifier le contexte de l'événement.
3. L'information est transmise au module propriétaire du domaine concerné, par exemple M05 pour un événement d'état technique.
4. M01 n'interprète pas l'événement comme un changement d'état opérationnel simplement parce qu'il est associé à un équipement référencé.

Les modalités de résolution d'identité, de rejet d'un équipement inconnu, de mise en attente d'un message et de traitement d'une référence devenue invalide restent à spécifier dans le contrat M10.

### 8.2 Publication des changements du référentiel

Lorsqu'une création, une modification ou un changement de rattachement affecte les informations consommées par d'autres modules, M01 doit rendre le changement détectable et communiquer les références concernées aux modules destinataires.

Le mécanisme de notification, la nécessité d'une propagation vers M10 ou vers une borne locale, les règles de versionnement et la confirmation de réception restent à définir. M01 ne doit pas supposer qu'une modification centrale a été automatiquement appliquée à une borne.

## 9. Scénarios d'erreur et comportements attendus

| Situation | Comportement attendu de M01 |
|---|---|
| Station recherchée inconnue | Retourner un résultat « non trouvé » ; ne pas créer implicitement la station. |
| Capsule recherchée inconnue | Retourner un résultat « non trouvé » ; ne pas créer implicitement la capsule. |
| Capsule rattachée à une station inexistante | Refuser l'opération de rattachement. |
| Identifiant déjà utilisé | Refuser la création ou demander la résolution du conflit selon la règle d'identification validée. |
| Catégorie d'équipement non prise en charge | Refuser l'enregistrement comme équipement structuré ou le maintenir hors du référentiel détaillé jusqu'à décision ; ne pas inventer ses capacités. |
| Rattachement incompatible | Refuser l'opération et indiquer la relation qui ne respecte pas le modèle approuvé. |
| Utilisateur sans permission | Refuser l'opération sans divulguer des informations hors de son périmètre. |
| Changement demandé alors que des opérations dépendantes sont en cours | Refuser ou placer en attente selon la procédure de transfert/retrait qui devra être validée ; ne pas altérer les opérations en cours. |
| Événement reçu pour un équipement inconnu | M10 traite le message selon son contrat ; M01 ne crée pas automatiquement un équipement sur la seule base d'un message non qualifié. |
| Échec d'une notification vers un module dépendant | Conserver l'état de modification et permettre une reprise contrôlée ; ne pas présenter la propagation comme confirmée sans preuve. |
| Répétition d'une demande après interruption | Éviter la création d'un doublon ou d'un effet multiple conformément à NFR-REL-002. |

Les codes d'erreur, modalités de journalisation et détails de reprise seront définis dans les spécifications techniques et les contrats d'interface.

## 10. Critères de vérification de M01

La première version de M01 devra pouvoir être vérifiée au moyen des scénarios suivants :

1. Une station peut être enregistrée avec une référence qui permet de la distinguer des autres stations.
2. Une station existante peut être consultée par sa référence.
3. Une capsule peut être enregistrée et recevoir une identification unique.
4. Une capsule ne peut être enregistrée comme rattachée à une station inexistante.
5. Le rattachement d'une capsule à une station existante peut être consulté sans ambiguïté.
6. Une borne locale peut être référencée et associée à la station concernée.
7. Un équipement associé peut être identifié et rattaché uniquement lorsque sa catégorie et son parent sont reconnus par le modèle retenu.
8. Une demande d'identifiant déjà utilisé est détectée et ne crée pas un second enregistrement.
9. Un utilisateur dépourvu des permissions requises ne peut pas créer ou modifier les enregistrements.
10. Les modifications et changements de rattachement sont traçables sans réécrire silencieusement les historiques.
11. La consultation du référentiel ne confond pas identité d'un équipement, état technique et disponibilité commerciale.
12. Les autres modules peuvent retrouver les références de station et de capsule sans devenir propriétaires du référentiel.
13. M10 peut s'appuyer sur les références du référentiel pour identifier le contexte d'un échange provenant d'une borne ou d'un équipement.
14. L'ajout de nouvelles stations et de nouveaux équipements ne nécessite pas de reconstruire le modèle autour de la seule configuration pilote.
15. Les retransmissions de demandes ne produisent pas involontairement plusieurs objets ou relations identiques.

Ces critères seront complétés par les tests détaillés après validation des règles de cycle de vie, des identifiants, des données obligatoires et des cardinalités.

## 11. Points à arbitrer avant la conception technique détaillée

Les questions suivantes restent ouvertes. Elles ne doivent pas être transformées en choix techniques ou en règles métier sans validation.

| Réf. | Sujet à arbitrer | Pourquoi cette décision est nécessaire |
|---|---|---|
| M01-D01 | Données obligatoires et facultatives d'une station | Déterminer le contenu minimal exploitable du référentiel station. |
| M01-D02 | Données obligatoires et facultatives d'une capsule | Déterminer les informations nécessaires à son identification et à son administration. |
| M01-D03 | Règle de génération, format et portée d'un identifiant RAHTI | Garantir l'identification unique et stable des objets. |
| M01-D04 | Références fabricant, fournisseur et numéros de série | Distinguer l'identité RAHTI des identifiants fournis par les équipements. |
| M01-D05 | Catégories d'équipements gérées individuellement | Définir ce qui doit être un objet autonome du référentiel. |
| M01-D06 | Structure et cardinalités station–borne–capsules–contrôleurs | Représenter les configurations réelles sans figer le pilote comme limite. |
| M01-D07 | Cycle de vie administratif d'une station | Définir les étapes d'enregistrement, mise en service, suspension et retrait éventuel. |
| M01-D08 | Cycle de vie administratif d'une capsule et d'un équipement | Distinguer enregistrement, préparation, mise en service, remplacement et retrait. |
| M01-D09 | Modification d'un identifiant et interdiction éventuelle de réutilisation | Préserver les références historiques et éviter les collisions. |
| M01-D10 | Transfert d'une capsule ou d'un équipement entre stations | Définir les contrôles, dépendances et effets sur l'exploitation en cours. |
| M01-D11 | Remplacement de borne locale | Maintenir une correspondance fiable entre station, borne active et échanges locaux. |
| M01-D12 | Règles de conservation et d'archivage des enregistrements retirés | Préserver l'audit, les opérations historiques et les relations antérieures. |
| M01-D13 | Autorités habilitées à créer, modifier, transférer ou retirer les objets | Aligner les opérations du référentiel avec la gouvernance M08. |
| M01-D14 | Publication des évolutions du référentiel vers les autres modules et M10 | Définir quand une modification est considérée comme disponible et propagée. |
| M01-D15 | Procédure de qualification d'un nouvel équipement compatible | Appliquer NFR-INT-001 avant son intégration au parc. |

## 12. Limites de la présente spécification

La présente spécification est validée pour le niveau de comportement fonctionnel et de traitement décrit dans ses sections précédentes. Elle ne fixe toutefois pas :

- la liste définitive des champs de chaque fiche ;
- le format concret des identifiants ;
- les cardinalités définitives de toutes les relations matérielles ;
- les états et transitions administratifs des stations, capsules, bornes et autres équipements ;
- les procédures d'acceptation ou de qualification matérielle ;
- les contrats API, protocoles, formats de messages et mécanismes de sécurité des communications ;
- le modèle physique de stockage ;
- les écrans et parcours exacts de l'interface d'administration ;
- les langages, frameworks, bibliothèques ou technologies de déploiement.

Ces éléments seront précisés dans des décisions ou spécifications ultérieures, sans remettre en cause les frontières de responsabilité déjà validées. Leur caractère ouvert ne remet pas en cause la validation du présent document au niveau défini ci-dessus. En revanche, une fonctionnalité qui dépend directement de l'un de ces arbitrages ne doit pas être implémentée comme si la règle correspondante était déjà décidée.

## 13. Validation et portée de la décision

La présente spécification M01 est validée pour les éléments suivants :

1. le périmètre du module, strictement limité au référentiel central des stations, capsules et équipements associés ;
2. la décomposition interne en référentiel des stations, référentiel des capsules et référentiel des équipements et de la structure de l'installation ;
3. les catégories d'informations à gérer et leur séparation avec les états opérationnels et la disponibilité commerciale ;
4. les opérations de consultation, de création, de modification et de rattachement décrites dans la section 6, dans les limites des paramètres encore ouverts ;
5. les contrôles transversaux de permissions, cohérence, unicité, traçabilité, intégrité, retransmission et évolutivité ;
6. les interactions et frontières de responsabilité avec M02 à M10, notamment l'absence de communication directe de M01 avec les contrôleurs électroniques des capsules ;
7. les scénarios d'erreur et les critères de vérification définis dans le présent document.

La validation ne signifie pas que les décisions répertoriées à la section 11 sont résolues. Ces points restent explicitement ouverts et devront être arbitrés avant l'implémentation des comportements qui en dépendent. En particulier, aucun transfert de capsule ou d'équipement, aucune suspension/retrait/remplacement fondé sur un cycle de vie non défini et aucune suppression définitive ne peuvent être exécutés sur la seule base de la présente spécification.

La présente validation ne porte pas sur les choix technologiques, les modèles physiques de stockage, les APIs, les protocoles, les écrans, ni sur la conception détaillée de M02 à M10.

**Décision :** la spécification fonctionnelle détaillée du module M01 est **VALIDÉE — VERSION 1.0**.

## 14. Historique des versions

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification détaillée de M01 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 30/12/2026 | Spécification détaillée de M01 validée : périmètre, sous-domaines, opérations, contrôles, interactions, erreurs, critères de vérification et points différés explicitement recensés. | VALIDATED |

**Statut du document : VALIDATED — VERSION 1.0.**

**Fin du document — `DEC_IMP_002_M01.md`**
