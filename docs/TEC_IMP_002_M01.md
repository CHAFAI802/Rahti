# TEC_IMP_002_M01 — Spécification d'implémentation de M01 : Gestion du réseau et des équipements

| Métadonnée | Valeur |
|---|---|
| Identifiant | TEC_IMP_002_M01 |
| Projet | RAHTI — راحتي |
| Document | Spécification d'implémentation — M01 Gestion du réseau et des équipements |
| Version | 0.2 |
| Statut | **DRAFT — À REVUE** |
| Date | 31/12/2026 |
| Document parent | `TEC_IMP_002.md` |
| Architecture de référence | `TEC_IMP_001.md` — version 1.0 VALIDATED |
| Décision architecturale | `DEC-IMP-001` — version 1.0 VALIDATED |
| Décomposition des modules | `DEC_IMP_002.md` — version 1.0 VALIDATED |
| Spécification fonctionnelle M01 | `DEC_IMP_002_M01.md` — version 1.0 VALIDATED |
| Module d'intégration associé | M10 — `DEC_IMP_002_M10.md` (spécification fonctionnelle à finaliser) |

---

## 1. Objet et résultat attendu

Ce document est le dossier de conception préalable au développement de M01. Il ne reformule pas la spécification fonctionnelle `DEC_IMP_002_M01.md` : il la traduit en éléments directement exploitables pour concevoir les modèles, les services applicatifs, les contrats internes, les transactions et les tests.

À l'issue de sa validation, le développeur doit savoir :

- quels objets logiciels M01 doit gérer et quelles informations leur associer ;
- quelles opérations applicatives doivent être développées ;
- quelles validations et contraintes doivent être appliquées à chaque opération ;
- comment enregistrer une station, une capsule, une borne locale et un équipement ;
- comment une borne nouvellement enregistrée est transmise à M10 pour son enrôlement technique ;
- quelles informations M01 échange avec chaque module consommateur ;
- quels événements M01 doit publier et dans quelles conditions ;
- comment traiter les conflits, retransmissions, erreurs et reprises ;
- quels tests démontrent que les fonctions sont correctement réalisées.

Le document distingue les choix proposés pour validation des éléments qui dépendent encore de décisions métier ou de la sélection du matériel. Il ne prétend pas fixer un protocole de contrôleur qui serait incompatible avec un matériel non encore sélectionné.

## 2. Références et limites de responsabilité

### 2.1 Références à appliquer

| Référence | Utilisation concrète dans ce document |
|---|---|
| `DEC_IMP_002_M01.md` §§3 à 10 | Objets pris en charge, opérations, relations, refus, frontières et interactions de M01. |
| `DEC_IMP_002.md` §§4 à 6 | Frontières des dix modules et médiation obligatoire de la borne entre central et capsules. |
| `TEC_IMP_001.md` §§5, 7, 8 et 9 | Interfaces internes, propriété des données, transactions, exécution hybride et séparation central/local. |
| `TEC_IMP_002.md` §§2 à 5 | Règles communes de réalisation des modules. Le présent document ne les recopie pas ; il en décrit l'application à M01. |
| DOC-00 et DOC-01 | Nature des installations, rôle de la borne, réseau local et interfaces matérielles. |
| DOC-02 et DOC-03 | Règles métier et comportements fonctionnels applicables aux équipements, à la continuité et aux accès. |
| DOC-04 | Fiabilité, intégrité, évolutivité, interopérabilité, sécurité et maintenabilité. |

### 2.2 Répartition impérative M01 / M10 / M05 / M02

| Besoin | Propriétaire | Travail précis de M01 |
|---|---|---|
| Créer l'enregistrement RAHTI d'une station, capsule, borne ou équipement | M01 | Créer l'objet, attribuer sa référence, vérifier les relations et conserver les données de référence. |
| Associer une borne à une station | M01 | Enregistrer et historiser la relation station–borne. |
| Enrôler techniquement une borne, vérifier son identité numérique, délivrer/révoquer ses certificats | M10 | Fournir à M10 la référence de borne, la station associée et les faits de création/modification nécessaires. |
| Établir la connexion centrale–borne, envoyer/recevoir les messages et reprendre les transmissions | M10 | Fournir les références RAHTI nécessaires à l'adressage et à la résolution d'identité. |
| Communiquer avec les contrôleurs des capsules sur le réseau local | M10 et logiciel local de borne | Fournir les relations structurelles et les références des équipements. M01 ne pilote jamais les contrôleurs. |
| Enregistrer et gérer les états techniques, incidents, nettoyage et maintenance | M05 | Fournir les identifiants et le contexte structurel des objets concernés. |
| Déterminer la disponibilité commerciale des capsules | M02 | Fournir les identités et rattachements nécessaires. |
| Définir les comptes, permissions et périmètres des utilisateurs | M08 | Consommer le contexte d'autorisation établi par la couche applicative/M08 ; ne possède pas les permissions. |

**Conséquence :** le code M01 ne doit contenir ni client MQTT, ni client OPC UA, ni pilote Modbus, ni gestion de certificats de borne. Ces fonctions appartiennent à M10 et au logiciel local de la borne. M01 doit toutefois définir les données et contrats dont ces composants ont besoin.

## 3. Architecture de réalisation propre à M01

M01 est développé comme un module interne du monolithe modulaire. Il comprend les blocs logiciels suivants ; ils ne sont pas des services déployés séparément.

| Bloc de code logique | Responsabilité | Dépendances autorisées |
|---|---|---|
| `StationManagement` | Création, lecture, recherche et modification descriptive des stations. | Persistance M01, contrôle d'accès préparé par la couche applicative, publication M01. |
| `CapsuleManagement` | Création, rattachement initial, lecture et modification descriptive des capsules. | `StationManagement`, relations M01, persistance M01. |
| `GatewayManagement` | Enregistrement de la borne locale et de sa relation à une station ; préparation du fait `BorneRegistered`. | `StationManagement`, relations M01, publication vers M10. |
| `EquipmentManagement` | Enregistrement et consultation des équipements recensés et de leurs catégories. | Référentiel de catégories, relations M01, persistance M01. |
| `AssetRelationshipService` | Validation et consultation des liens entre objets ; conservation de l'historique. | Référentiel d'objets M01. |
| `AssetReferenceQueryService` | Recherche et résolution d'identifiants pour les modules consommateurs. | Lecture des données M01 uniquement. |
| `M01EventPublisher` | Préparation et publication fiable des événements produits par M01. | Outbox/événements communs du socle ; M09 et M10 par leurs interfaces. |

### 3.1 Règle de dépendance

Les services métier de M01 ne doivent pas appeler directement les contrôleurs de capsule, la borne, le broker de messages ou un prestataire. Ils ne doivent pas non plus modifier les données de M02 à M10.

Les contrôles d'autorisation utilisateur sont exécutés par la couche applicative via M08 avant l'appel de la commande M01. Le résultat d'autorisation et le périmètre validé sont transmis à M01 dans un contexte interne fiable. M01 ne fait pas d'appel de retour à M08 depuis ses services métier : cette règle évite une dépendance circulaire.

## 4. Modèle logique de données à implémenter

Le modèle ci-dessous est le modèle logique de référence proposé pour le développement. Les noms sont des noms conceptuels : ils pourront être adaptés au langage et au moteur retenus, sans changer les responsabilités ni les contraintes.

### 4.1 `Station`

| Attribut logique | Rôle | Règle |
|---|---|---|
| `id` | Identifiant technique interne stable. | Proposition : UUIDv7 ; généré par le système, immuable. |
| `rahti_reference` | Référence RAHTI exposée aux acteurs et modules. | Unique et immuable après création ; format à arbitrer dans M01-D03. |
| `display_name` | Nom lisible de la station. | Obligatoire proposé ; valeur exacte à valider dans M01-D01. |
| `description` | Description complémentaire. | Facultative. |
| `location_data` | Informations de localisation utiles à l'identification du site. | Champs précis à valider ; ne pas inventer d'adresse normalisée avant arbitrage. |
| `administrative_data` | Informations administratives retenues pour la station. | Champs à valider dans M01-D01. |
| `created_at`, `updated_at` | Horodatages techniques UTC. | Gérés par le système. |
| `created_by`, `updated_by` | Références des acteurs ou processus. | Traçabilité ; ne remplace pas le journal central M09. |
| `version` | Version de modification de l'objet. | Incrémentée à chaque modification acceptée. |

Le cycle administratif de la station n'est pas ajouté implicitement à ce modèle. Les états et transitions restent soumis à M01-D07.

### 4.2 `Capsule`

| Attribut logique | Rôle | Règle |
|---|---|---|
| `id` | Identifiant technique stable. | Proposition : UUIDv7 ; immuable. |
| `rahti_reference` | Référence RAHTI de capsule. | Unique et immuable ; format à arbitrer dans M01-D03. |
| `display_label` | Libellé permettant de distinguer la capsule dans la station. | Obligatoire proposé ; règle de constitution à valider dans M01-D02. |
| `station_id` | Référence de la station de rattachement courant. | Obligatoire ; clé étrangère vers `Station`. |
| `manufacturer_reference` | Référence constructeur éventuelle. | Facultative ; unicité uniquement si une règle M01-D04 l'impose. |
| `model_reference` | Modèle ou famille de la capsule. | Facultatif jusqu'à validation de M01-D02. |
| `descriptive_attributes` | Caractéristiques descriptives retenues. | Liste à valider ; ne pas stocker les états M05 ni la disponibilité M02. |
| `created_at`, `updated_at`, `created_by`, `updated_by`, `version` | Métadonnées de gestion. | Mêmes règles que `Station`. |

La présence de `station_id` garantit une association à une station ; la création de capsule et son rattachement initial sont validés dans une seule transaction métier.

### 4.3 `LocalGateway` (borne locale)

| Attribut logique | Rôle | Règle |
|---|---|---|
| `id` | Identifiant technique de l'enregistrement M01. | Proposition : UUIDv7 ; immuable. |
| `rahti_reference` | Référence RAHTI de borne. | Unique et immuable ; format à arbitrer dans M01-D03. |
| `station_id` | Station desservie. | Obligatoire ; relation M01. |
| `display_name` | Libellé administratif. | Facultatif ou obligatoire à arbitrer. |
| `manufacturer_reference` | Référence fournisseur/constructeur. | Facultative ; ne constitue pas l'identité technique de communication. |
| `model_reference` | Modèle matériel. | À renseigner lorsqu'il est connu et qualifié. |
| `created_at`, `updated_at`, `created_by`, `updated_by`, `version` | Métadonnées de gestion. | Mêmes règles que `Station`. |

**Séparation obligatoire :** l'identité technique de connexion, les certificats, les clés privées, l'état d'enrôlement, l'état de connectivité et la version réellement observée sont propriétaires de M10. M01 conserve la référence de l'objet borne et son rattachement, pas les secrets ni les états de communication.

### 4.4 `EquipmentCategory` et `Equipment`

`EquipmentCategory` constitue un catalogue contrôlé des catégories d'équipements que M01 accepte d'identifier individuellement. Le catalogue est administré par une procédure contrôlée ; l'ajout d'une catégorie exige la qualification prévue par M01-D05 et M01-D15.

| Attribut logique de `Equipment` | Rôle | Règle |
|---|---|---|
| `id` | Identifiant technique stable. | Proposition : UUIDv7 ; immuable. |
| `rahti_reference` | Référence RAHTI de l'équipement. | Unique et immuable ; format à arbitrer dans M01-D03. |
| `category_id` | Catégorie admise. | Obligatoire ; référence au catalogue. |
| `parent_asset_id` | Objet auquel l'équipement est rattaché. | Obligatoire si la catégorie exige un parent ; référence à un objet M01 existant. |
| `manufacturer_reference` | Référence fabricant. | Facultative ; règle d'unicité non présumée. |
| `supplier_reference` | Référence fournisseur. | Facultative ; règle d'unicité non présumée. |
| `serial_number` | Numéro de série. | Facultatif selon l'équipement ; règle d'unicité à arbitrer. |
| `model_reference` | Modèle matériel. | Facultatif selon la catégorie. |
| `descriptive_attributes` | Informations descriptives qualifiées. | Ne contient pas les états M05 ni la connectivité M10. |
| `created_at`, `updated_at`, `created_by`, `updated_by`, `version` | Métadonnées de gestion. | Mêmes règles que les autres objets. |

Le type de parent autorisé pour chaque catégorie doit être défini dans le catalogue de catégories. Le modèle physique devra garantir l'intégrité référentielle sans permettre un rattachement vers un objet inexistant.

### 4.5 `AssetRelationshipHistory`

Les rattachements doivent pouvoir être historisés sans écraser l'ancien lien. Le modèle logique de relation comporte au minimum :

- l'identifiant de la relation ;
- l'identifiant de l'objet enfant ;
- l'identifiant de l'objet parent ;
- le type de relation ;
- la date de début d'effet ;
- la date de fin d'effet, nulle tant que la relation est courante ;
- l'auteur et la référence de l'opération ayant créé ou terminé la relation ;
- le motif ou la référence de décision lorsque la procédure l'exige.

Une seule relation courante du type requis doit exister pour un objet lorsque la cardinalité approuvée l'impose. La possibilité de transférer l'objet vers un autre parent reste bloquée tant que la procédure de transfert n'est pas validée.

### 4.6 `ExternalIdentifier`

Les références fabricant, fournisseur et numéros de série sont séparés de l'identifiant RAHTI. Le modèle doit permettre de conserver la nature de la référence, son émetteur/espace de nommage, sa valeur et l'objet auquel elle se rapporte.

Une contrainte d'unicité sur une référence externe ne doit être créée que si cette référence est déclarée unique par une décision applicable. À défaut, plusieurs objets peuvent partager une référence externe sans que M01 invente une règle de rejet.

### 4.7 Identifiants techniques — proposition à valider

Pour les clés techniques internes, la proposition est d'utiliser UUIDv7 conformément à RFC 9562. UUIDv7 est ordonné temporellement par son préfixe de temps et conserve un espace aléatoire destiné à l'unicité. Les identifiants techniques sont générés par le système et ne contiennent aucune signification métier.

La référence RAHTI affichée aux utilisateurs reste une décision distincte : elle peut correspondre à l'identifiant UUID sous une représentation lisible ou à un code métier séparé. Ce point doit être tranché dans M01-D03 avant de figer les contrats exposés.

## 5. Cas d'utilisation et séquences de traitement

### 5.1 Création d'une station

**Entrée :** contexte d'acteur autorisé, données de station et identifiant de demande.

**Séquence à implémenter :**

1. La couche applicative reçoit `CreateStation`.
2. Elle fait contrôler par M08 la permission de création de station et le périmètre réseau applicable.
3. Elle transmet à M01 le contexte d'autorisation fiable, les données et un `request_id` stable.
4. M01 valide les champs selon le schéma de station approuvé.
5. M01 vérifie l'unicité de la référence RAHTI et des références externes déclarées uniques.
6. M01 génère l'identifiant technique et la référence RAHTI selon la règle approuvée.
7. M01 enregistre la station, sa version initiale et les métadonnées de création dans une transaction.
8. Dans la même transaction logique, M01 prépare l'événement dans le mécanisme de publication fiable.
9. Après validation de la transaction, M01 retourne `station_id`, `rahti_reference` et le résultat.
10. La publication effective vers M09 est exécutée par le composant de publication ; elle ne modifie pas le résultat de création déjà confirmé.

**Refus :** permission absente, données invalides, référence dupliquée, conflit concurrent ou persistance indisponible.

### 5.2 Création d'une capsule

1. Recevoir `CreateCapsule` avec la station cible et `request_id`.
2. Faire vérifier la permission par M08 dans la couche applicative.
3. Charger la station par l'interface M01 et vérifier son existence.
4. Valider les champs de capsule et la règle d'identification.
5. Vérifier les références externes uniquement selon les contraintes approuvées.
6. Créer la capsule et sa relation station–capsule dans la même transaction.
7. Préparer l'événement de création et de rattachement.
8. Retourner les références créées.

Aucune création partielle de capsule sans rattachement initial ne peut être confirmée.

### 5.3 Enregistrement d'une borne : traitement M01

Le terme « créer une borne » recouvre deux opérations distinctes : créer son enregistrement dans le parc RAHTI et l'enrôler techniquement pour qu'elle puisse communiquer. La première relève de M01 ; la seconde relève de M10.

**Étape A — Enregistrement du parc dans M01 :**

1. Un acteur autorisé sélectionne la station dans laquelle la borne sera installée.
2. L'interface applicative transmet `RegisterGateway` à la couche applicative.
3. M08 confirme la permission de gestion des équipements et le périmètre sur la station.
4. M01 vérifie que la station existe.
5. M01 vérifie les contraintes de cardinalité station–borne déjà approuvées. Si la cardinalité n'est pas arbitrée, le cas qui dépend de cette règle est bloqué ; aucune limite du pilote n'est codée par défaut.
6. M01 génère `gateway_id` et la référence RAHTI selon les règles d'identification validées.
7. M01 enregistre la borne et son lien avec `station_id` dans une transaction.
8. M01 prépare `BorneRegistered` dans l'outbox transactionnelle.
9. M01 retourne `gateway_id`, `rahti_reference` et `station_id`.

À ce stade, la borne existe dans le référentiel. Elle n'est pas encore considérée comme enrôlée, authentifiée, connectée ou opérationnelle.

**Étape B — Déclenchement de l'enrôlement par M10 :**

1. M10 reçoit `BorneRegistered` avec `gateway_id` et `station_id`.
2. M10 vérifie auprès de M01 que la borne existe toujours et que son rattachement est valide.
3. M10 crée son propre enregistrement d'identité technique en référençant `gateway_id` ; cet enregistrement et son cycle d'enrôlement appartiennent à M10.
4. M10 prépare une procédure d'enrôlement à usage unique et limitée à cette borne et à cette station.
5. Le moyen de remise du secret initial à l'installateur ou à la borne doit être défini dans le dossier M10/sécurité ; il ne doit pas être envoyé dans l'événement M01 ni conservé en clair par M01.
6. Le logiciel local de borne génère sa paire de clés localement lorsque la plateforme matérielle le permet ; la clé privée ne quitte jamais la borne.
7. La borne présente sa demande d'enrôlement à l'interface HTTPS de M10 avec le jeton initial et sa preuve de possession de clé.
8. M10 vérifie le jeton, la période de validité, la référence de borne, la station et l'état de la procédure ; il refuse toute demande réutilisée ou hors périmètre.
9. M10 fait émettre ou délivre un certificat client X.509 lié à l'identité technique de la borne selon son autorité de certification.
10. La borne établit ensuite sa session MQTT sécurisée vers le service central de M10.
11. M10 contrôle l'identité du certificat, applique les autorisations de sujets MQTT et publie l'état technique d'enrôlement dans son propre domaine.
12. M01 reste propriétaire de l'identité RAHTI et du rattachement ; il ne modifie pas un état de connectivité ou d'enrôlement appartenant à M10.

**Résultat :** une borne enregistrée dans M01, puis éventuellement enrôlée techniquement par M10. Ces deux résultats doivent être affichés et audités séparément.

### 5.4 Enregistrement d'un équipement associé

1. Recevoir la catégorie, les références externes disponibles et le parent.
2. Vérifier la permission.
3. Vérifier que la catégorie existe dans le catalogue approuvé.
4. Vérifier que le parent existe et que cette catégorie peut lui être rattachée.
5. Vérifier les identifiants et contraintes d'unicité approuvés.
6. Enregistrer l'équipement et sa relation dans une transaction.
7. Préparer l'événement de création.
8. Retourner la référence et le contexte structurel.

Un équipement inconnu reçu dans un message M10 n'est jamais créé automatiquement par ce traitement.

### 5.5 Modification descriptive

La commande de modification ne reçoit que les champs autorisés du type d'objet concerné. Elle doit appliquer un contrôle de version optimiste : la demande indique la version lue ; si l'objet a changé entre-temps, M01 retourne un conflit plutôt que d'écraser la modification concurrente.

La mise à jour doit : charger l'objet, valider les attributs autorisés, vérifier les références uniques, appliquer les changements, incrémenter `version`, conserver les métadonnées nécessaires et publier l'événement de modification.

Une modification descriptive ne peut pas modifier l'identifiant RAHTI, le rattachement, l'état opérationnel ou la disponibilité commerciale.

### 5.6 Changement de rattachement, transfert et remplacement

L'interface peut recevoir une demande de changement, mais ne doit l'exécuter que si une décision approuvée définit la procédure, les cardinalités, les dépendances opérationnelles et les effets sur les historiques. En l'absence de cette décision, le service retourne `TRANSFER_NOT_APPROVED` et conserve le rattachement courant.

Le remplacement d'une borne doit séparer : l'enregistrement de la nouvelle borne, la procédure M10 d'enrôlement de la nouvelle identité technique, la révocation éventuelle de l'ancienne identité technique par M10 et l'historisation du rattachement dans M01. Cette séquence ne peut être activée avant arbitrage de M01-D11 et des règles de cycle de vie concernées.

## 6. Contrats internes M01

Les contrats suivants sont des opérations applicatives internes au monolithe. Ils ne sont pas des endpoints HTTP publics.

### 6.1 Commandes

| Commande logique | Entrée minimale | Résultat de réussite | Refus principaux |
|---|---|---|---|
| `CreateStation` | `request_id`, contexte autorisation, données station | `station_id`, `rahti_reference`, `version` | Données invalides, permission, doublon, conflit |
| `UpdateStationDescription` | `station_id`, `expected_version`, attributs autorisés, `request_id` | station mise à jour et nouvelle version | Introuvable, champ interdit, conflit de version |
| `CreateCapsule` | `request_id`, `station_id`, données capsule | `capsule_id`, référence, relation créée | Station absente, données invalides, doublon |
| `UpdateCapsuleDescription` | `capsule_id`, `expected_version`, attributs autorisés | capsule mise à jour | Introuvable, champ interdit, conflit |
| `RegisterGateway` | `request_id`, `station_id`, données de borne | `gateway_id`, référence, relation station–borne | Station absente, permission, cardinalité non résolue, doublon |
| `RegisterEquipment` | `request_id`, catégorie, parent, références externes et données descriptives | `equipment_id`, référence, relation parent | Catégorie inconnue, parent absent, relation invalide |
| `RequestAssetRelationChange` | objet, relation actuelle, cible, motif et référence de décision | demande acceptée pour instruction ou changement validé selon procédure | Transfert non approuvé, dépendance active, relation invalide |

Toutes les commandes modifiant des données portent un identifiant de demande stable afin de gérer les retransmissions.

### 6.1.1 Forme logique des commandes de création

Les structures ci-dessous illustrent les champs et types logiques attendus. Elles ne fixent pas la sérialisation réseau : ces commandes sont des objets internes au monolithe.

```text
RegisterGatewayCommand {
    request_id: UUID,                 // identifiant stable de la demande
    station_id: UUID,                 // station RAHTI existante
    display_name: string | null,
    manufacturer_reference: string | null,
    model_reference: string | null,
    actor_context: AuthorizedActorContext
}

RegisterGatewayResult {
    outcome: SUCCESS | REJECTED | CONFLICT | TECHNICAL_ERROR,
    gateway_id: UUID | null,
    rahti_reference: string | null,
    station_id: UUID,
    resource_version: integer | null,
    event_id: UUID | null,
    error_code: string | null,
    correlation_id: UUID
}
```

Le contexte `AuthorizedActorContext` est construit par la couche applicative après contrôle M08 ; il ne peut pas être renseigné librement par l'interface cliente. Les autres commandes suivent le même principe : `request_id`, références des objets, attributs explicitement modifiables et contexte d'autorisation lorsqu'une opération est initiée par un utilisateur.

### 6.2 Consultations

| Consultation logique | Paramètres | Résultat |
|---|---|---|
| `GetStation` | `station_id` ou référence RAHTI | Fiche station et version |
| `SearchStations` | filtres autorisés, pagination | Liste de stations dans le périmètre |
| `GetCapsule` | `capsule_id` ou référence RAHTI | Fiche capsule et rattachement courant |
| `ListStationCapsules` | `station_id`, pagination | Capsules rattachées |
| `GetGateway` | `gateway_id` ou référence RAHTI | Fiche de borne et station associée |
| `ListStationGateways` | `station_id` | Bornes référencées pour la station |
| `GetEquipment` | `equipment_id` ou référence RAHTI | Fiche équipement, catégorie et parent |
| `ListStationAssets` | `station_id`, types d'objets et filtres | Vue de référence du parc de la station |
| `ResolveAssetReference` | type et identifiant entrant qualifié | objet M01 correspondant ou résultat non trouvé/invalide |

Les consultations de M01 ne renvoient pas d'état de connectivité, de panne, de disponibilité commerciale ou de session. Pour ces informations, le consommateur appelle le module propriétaire.

### 6.3 Contrat de retour uniforme

Chaque commande/consultation retourne une structure logique contenant :

- `outcome` : `SUCCESS`, `REJECTED`, `NOT_FOUND`, `CONFLICT`, `PENDING` ou `TECHNICAL_ERROR` ;
- `result` : données de référence autorisées en cas de réussite ;
- `error_code` : code logique lorsque le résultat n'est pas un succès ;
- `correlation_id` : référence permettant de suivre l'opération ;
- `request_id` : référence de la demande initiale ;
- `resource_version` : version de l'objet lorsque pertinente.

La représentation exacte dépendra du langage et des conventions communes du projet, mais ces distinctions de résultat sont obligatoires.

## 7. Contrats d'événements émis par M01

M01 émet des faits confirmés, et non des intentions. Les événements sont transmis via le mécanisme de publication fiable commun du socle.

### 7.1 Événements nécessaires

| Événement logique | Déclencheur | Consommateurs principaux |
|---|---|---|
| `StationRegistered` | Création confirmée d'une station | M09 ; autres consommateurs si besoin |
| `StationDescriptionUpdated` | Modification descriptive confirmée | M09 ; consommateurs concernés |
| `CapsuleRegistered` | Capsule et rattachement initial confirmés | M09 ; consommateurs concernés |
| `CapsuleDescriptionUpdated` | Modification descriptive confirmée | M09 ; consommateurs concernés |
| `BorneRegistered` | Enregistrement de la borne et rattachement confirmés | M10, M09 |
| `EquipmentRegistered` | Équipement et parent confirmés | M10 si intégration nécessaire, M05 selon besoin, M09 |
| `AssetRelationChanged` | Changement de relation autorisé et confirmé | Modules consommateurs concernés, M09 et M10 si nécessaire |

### 7.2 Enveloppe minimale d'un événement

Chaque événement comprend logiquement :

| Champ | Description |
|---|---|
| `event_id` | Identifiant unique de l'événement. |
| `event_type` | Type d'événement versionné. |
| `schema_version` | Version du contrat de données. |
| `occurred_at` | Date/heure UTC du fait métier. |
| `aggregate_id` | Identifiant de l'objet M01 concerné. |
| `aggregate_version` | Version de l'objet après modification. |
| `station_id` | Référence de station lorsque le contexte s'y rapporte. |
| `actor_ref` | Acteur ou processus à l'origine du changement, selon les règles de confidentialité. |
| `correlation_id` | Corrélation avec le cas d'utilisation initial. |
| `data` | Données minimales nécessaires au consommateur. |

L'événement `BorneRegistered` contient notamment `gateway_id`, `gateway_reference`, `station_id` et la version de l'enregistrement. Il ne contient aucun mot de passe, jeton d'enrôlement, clé privée ou certificat secret.

Exemple de contenu logique :

```json
{
  "event_id": "<uuid>",
  "event_type": "BorneRegistered",
  "schema_version": 1,
  "occurred_at": "<UTC timestamp>",
  "aggregate_id": "<gateway uuid>",
  "aggregate_version": 1,
  "station_id": "<station uuid>",
  "actor_ref": "<actor or service reference>",
  "correlation_id": "<uuid>",
  "data": {
    "gateway_id": "<gateway uuid>",
    "gateway_reference": "<RAHTI reference>",
    "station_id": "<station uuid>"
  }
}
```

Cet événement informe M10 qu'une borne a été créée et rattachée. Il ne demande pas au broker d'établir une connexion, ne contient aucune commande destinée à un contrôleur et ne prouve pas que la borne est installée.

### 7.3 Publication fiable

L'écriture de l'objet et l'enregistrement de l'événement à publier doivent être atomiques dans la persistance centrale, suivant le principe de l'outbox transactionnelle défini par le socle technique. Le worker de publication transmet ensuite l'événement et marque son état de livraison. Une reprise peut republier un événement ; les consommateurs doivent donc dédupliquer par `event_id`.

M01 ne doit jamais marquer un événement comme livré uniquement parce que l'objet métier a été enregistré. M09 ou M10 ne doit jamais traiter un événement de création comme une preuve d'enrôlement ou de connectivité.

## 8. Protocoles et échanges avec les bornes et contrôleurs

Cette section fixe le choix proposé pour les échanges nécessaires au système et la frontière de responsabilité. Les pilotes de communication sont développés dans M10 et dans le logiciel local de la borne, pas dans M01.

### 8.1 Central RAHTI ↔ borne locale : choix proposé

**Proposition pour validation : MQTT 5.0 sur TCP sécurisé par TLS 1.3, avec authentification mutuelle par certificats X.509.**

Rôles :

- la borne agit comme client MQTT et initie une connexion sortante vers l'infrastructure centrale ;
- le service central de communication M10 s'appuie sur le broker et les adaptateurs nécessaires ;
- la borne ne reçoit aucune connexion entrante depuis Internet pour son fonctionnement normal ;
- M01 n'utilise pas directement MQTT ; il publie les faits de référentiel et expose les références nécessaires à M10.

Motifs du choix proposé : MQTT dispose d'un modèle publish/subscribe, de niveaux QoS, d'un état de session et d'un mécanisme de durée d'expiration de session utiles à une borne qui peut perdre temporairement sa connexion. Le niveau QoS 1 fournit une livraison « au moins une fois » : il ne supprime donc pas le besoin de déduplication applicative. La norme MQTT 5.0 décrit les sessions persistantes et les flux QoS. [OASIS MQTT Version 5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html).

TLS 1.3 doit être référencé à la version courante de l'IETF : **RFC 9846 (juillet 2026)**, qui remplace RFC 8446. TLS fournit l'authentification du serveur, la confidentialité et l'intégrité du canal ; RAHTI doit imposer en plus l'authentification du client borne par certificat. [IETF RFC 9846](https://datatracker.ietf.org/doc/html/rfc9846).

**Paramètres de conception proposés :**

- MQTT version 5.0 ;
- TLS version 1.3 ;
- certificat client individuel par borne ;
- QoS 1 pour commandes, événements et accusés applicatifs ;
- QoS 0 uniquement pour une télémétrie périodique non critique et reconstructible, si cette option est retenue par M10 ;
- session persistante avec durée d'expiration définie dans la décision M10 ;
- identifiant de message et déduplication applicative obligatoires ;
- aucun message de commande critique publié comme message retained ;
- ACL du broker limitées aux sujets autorisés pour une seule borne/station ;
- reprise après reconnexion avec ordre et réconciliation gérés par M10.

Les ports, la durée de session, le keep-alive, les limites de taille et les capacités du broker restent à fixer dans `TEC_IMP_002_M10.md` et les décisions de sécurité. Ne pas figer de nombres dans le code avant arbitrage.

### 8.2 Enrôlement initial de la borne : HTTPS

La borne ne peut pas utiliser son certificat client avant d'avoir été enrôlée. L'enrôlement initial est donc proposé au moyen d'une interface dédiée M10 accessible en HTTPS avec TLS 1.3.

Le processus logique est :

1. M10 prépare une demande d'enrôlement associée à un seul `gateway_id` M01.
2. Un mécanisme sécurisé remet à l'installateur ou au processus de provisioning un jeton initial à usage unique ; la méthode de remise reste à spécifier.
3. Le logiciel de borne génère sa paire de clés localement et conserve la clé privée dans le stockage protégé disponible sur la plateforme retenue.
4. La borne transmet à M10 son jeton et une demande de certificat liée à `gateway_id`.
5. M10 vérifie l'autorisation d'enrôlement, consomme le jeton, associe la clé publique à l'identité de borne et fait émettre le certificat.
6. La borne stocke le certificat et établit sa connexion MQTT avec authentification mutuelle.

Le jeton d'enrôlement n'est jamais enregistré dans M01, dans le journal M09 ou dans un événement d'intégration. La clé privée ne doit jamais être exportée vers le central.

La durée de validité du jeton, la procédure de révocation, le renouvellement du certificat, l'autorité de certification et le mode de stockage sécurisé doivent être détaillés dans la conception M10/sécurité.

### 8.3 Sujets MQTT proposés

La convention de sujets est proposée pour revue par M10 :

| Sens | Sujet logique | Usage |
|---|---|---|
| Central → borne | `rahti/v1/stations/{station_id}/gateways/{gateway_id}/commands` | Commandes techniques autorisées destinées à la borne. |
| Borne → central | `rahti/v1/stations/{station_id}/gateways/{gateway_id}/events` | Événements et résultats remontés par la borne. |
| Borne → central | `rahti/v1/stations/{station_id}/gateways/{gateway_id}/status` | État de communication et télémétrie de borne. |
| Borne → central | `rahti/v1/stations/{station_id}/gateways/{gateway_id}/acks` | Accusés applicatifs des commandes reçues et traitées. |

Les identifiants de sujet sont des références internes stables, pas des noms libres fournis par le client. M10 doit vérifier que le certificat associé à une borne n'autorise que les sujets correspondant à sa propre identité et à sa station. La borne ne peut ni s'abonner aux commandes d'une autre station ni publier des événements sous l'identité d'une autre borne.

### 8.4 Enveloppe de message

Chaque message applicatif central–borne doit contenir au minimum :

- `message_id` unique ;
- `message_type` ;
- `schema_version` ;
- `station_id` ;
- `gateway_id` ;
- `occurred_at` ou `issued_at` en UTC ;
- `correlation_id` ;
- `expires_at` pour toute commande dont la validité est limitée ;
- `payload` propre au type de message.

Le contenu métier du `payload` est défini par le module propriétaire et le contrat M10. M01 ne définit pas le contenu des autorisations, paiements, sessions, incidents ou états techniques.

### 8.5 Accusés : ne pas confondre livraison et exécution

Le système doit distinguer les niveaux suivants :

1. **Accusé de transport MQTT** : le broker confirme le traitement protocolaire du message ; cela ne prouve pas que la borne a exécuté la commande.
2. **`RECEIVED`** : l'agent local confirme avoir reçu le message applicatif.
3. **`ACCEPTED` ou `REJECTED`** : l'agent local confirme qu'il accepte ou refuse la commande après validation locale.
4. **`APPLIED` ou `FAILED`** : l'agent local indique que le traitement demandé a été appliqué ou a échoué.
5. **`OBSERVED` ou résultat équipement** : lorsque le contrôleur fournit une preuve exploitable, la borne remonte le résultat effectivement observé.

Les étapes requises varient selon le type de commande. M10 transporte ces confirmations ; le module métier propriétaire décide ce qu'elles signifient pour son domaine. Un `PUBACK` MQTT ne peut jamais être interprété comme une ouverture de capsule, une autorisation appliquée ou un paiement confirmé.

### 8.6 Borne locale ↔ contrôleurs des capsules : protocole conditionné par le matériel

Le réseau local de la station relie la borne aux contrôleurs des capsules. La borne est le seul intermédiaire normal entre les contrôleurs et la plateforme centrale.

**Choix de conception proposé :**

1. préférer **OPC UA Client/Server** si les contrôleurs retenus exposent un serveur OPC UA conforme et si les fonctions nécessaires (lecture d'états, méthodes de commande, événements, sécurité) sont disponibles ;
2. prévoir un adaptateur **Modbus TCP** lorsque le contrôleur retenu ne propose pas OPC UA mais expose officiellement une interface Modbus TCP documentée ;
3. si le matériel ne propose qu'une interface série ou un protocole constructeur, développer un adaptateur dédié après réception et qualification de sa documentation ; ne pas prétendre qu'un protocole générique est compatible.

OPC UA définit un modèle d'information, un modèle de messages, des mécanismes de communication et de conformité ; son modèle de sécurité couvre l'authentification, la confidentialité et l'intégrité. Références : [OPC UA Part 1](https://reference.opcfoundation.org/specs/OPC-10000-1/4) et [OPC UA Part 2 — Security Model](https://reference.opcfoundation.org/specs/OPC-10000-2/1).

Modbus TCP est un protocole requête/réponse de lecture/écriture de données industrielles. Le protocole Modbus standard ne fournit pas à lui seul les mêmes fonctions de sécurité que l'on attend d'un canal exposé ; Modbus Security ajoute TLS et des certificats X.509, mais son support doit être vérifié sur le contrôleur réel. Références : [Modbus Specifications](https://www.modbus.org/modbus-specifications) et [Introduction to Modbus](https://www.modbus.org/introduction-to-modbus).

**Règles de sécurité locale :**

- les contrôleurs ne sont pas directement accessibles depuis Internet ;
- les échanges sont limités au réseau local de la station ;
- seuls les services de la borne autorisés peuvent communiquer avec les contrôleurs ;
- les fonctions de commande autorisées sont explicitement listées et vérifiées ;
- les accès d'écriture ne doivent pas être ouverts génériquement ;
- si le contrôleur ne supporte pas une sécurité de transport moderne, le réseau local doit être segmenté et isolé ; cette mesure ne remplace pas la qualification du risque matériel.

**Blocage matériel :** le protocole final, les adresses, ports, objets OPC UA, registres Modbus, codes de fonction, temporisations et commandes physiques ne peuvent pas être arrêtés avant sélection du fabricant/modèle de contrôleur et réception de sa documentation d'interface. Ce blocage concerne l'adaptateur de M10/borne, pas les fonctions de référentiel M01.

## 9. Transactions, concurrence et cohérence

### 9.1 Contraintes de persistance

Le stockage de M01 doit garantir au minimum :

- unicité des identifiants RAHTI et des identifiants techniques ;
- intégrité référentielle des relations ;
- rattachement obligatoire d'une capsule à une station ;
- rattachement valide d'une borne à une station ;
- catégorie d'équipement existante et parent compatible ;
- historique des relations modifiées ;
- version de modification pour détecter les écritures concurrentes.

Les index et contraintes physiques seront définis dans la spécification de persistance commune après choix du moteur. Les invariants ne sont pas optionnels et doivent être garantis par le code et, lorsque possible, par la base de données.

### 9.2 Transactions obligatoires

Une seule transaction métier doit couvrir :

- création d'une capsule + rattachement à sa station + enregistrement de l'événement à publier ;
- création d'une borne + rattachement à sa station + événement `BorneRegistered` ;
- création d'un équipement + rattachement + événement correspondant ;
- modification descriptive + nouvelle version + événement correspondant ;
- changement de relation approuvé + fermeture de l'ancienne relation + création de la nouvelle relation + événement correspondant.

L'événement est enregistré dans l'outbox dans la même transaction que le changement de référentiel. Sa publication vers le réseau est postérieure.

### 9.3 Concurrence et répétitions

Les opérations de création doivent protéger les contraintes d'unicité contre les requêtes simultanées. Les modifications descriptives utilisent la version de l'objet afin qu'une écriture plus ancienne ne remplace pas une modification récente.

Le `request_id` est conservé pour reconnaître une retransmission. Une répétition du même `request_id` et du même contenu retourne le résultat déjà établi. La réutilisation d'un `request_id` avec un contenu différent est rejetée comme conflit.

Les consommateurs d'événements dédupliquent par `event_id`. La livraison MQTT QoS 1 étant au moins une fois, la déduplication applicative est obligatoire ; le niveau QoS ne remplace pas l'idempotence métier.

## 10. Sécurité et données sensibles

- M01 ne stocke aucun secret d'enrôlement de borne, aucune clé privée et aucun certificat client secret.
- M01 ne stocke que la référence RAHTI de la borne et ses données descriptives et structurelles.
- Les certificats, identités techniques, révocations, renouvellements et ACL MQTT relèvent de M10.
- Les commandes utilisateur passent par le contrôle M08 et les périmètres applicables.
- Les appels intermodules sont limités aux informations nécessaires et aux interfaces prévues.
- Les contrôleurs de capsule ne sont pas exposés sur Internet.
- Les journaux M01 ne doivent pas inclure de jeton d'enrôlement, de clé, de secret ni de données superflues.
- Les erreurs d'accès ne doivent pas révéler l'existence d'objets hors périmètre.

## 11. Erreurs et comportement attendu

| Situation | Résultat attendu de M01 ou frontière responsable |
|---|---|
| Station inexistante lors de la création d'une capsule ou borne | M01 refuse `PARENT_NOT_FOUND`. |
| Référence RAHTI dupliquée | M01 refuse `DUPLICATE_REFERENCE`. |
| Catégorie d'équipement non qualifiée | M01 refuse `UNSUPPORTED_CATEGORY`. |
| Rattachement incompatible | M01 refuse `INVALID_RELATION`. |
| Permission M08 absente ou impossible à vérifier | Couche applicative refuse ; M01 n'exécute pas la commande protégée. |
| Version d'objet dépassée | M01 retourne `CONCURRENT_MODIFICATION`. |
| Retransmission d'une commande déjà appliquée | M01 retourne le résultat déjà établi sans créer de doublon. |
| Publication d'un événement indisponible | L'objet reste enregistré ; l'événement demeure dans l'outbox et sera repris. |
| Borne créée dans M01, mais non enrôlée | M01 conserve son enregistrement ; M10 expose séparément l'état technique d'enrôlement. |
| Jeton d'enrôlement invalide ou déjà utilisé | M10 refuse l'enrôlement ; M01 n'altère pas la fiche de borne. |
| Certificat de borne expiré ou révoqué | M10 refuse la connexion ; M01 conserve l'identité et le rattachement. |
| Contrôleur non joignable depuis la borne | M10/agent local rapporte l'échec ; M01 ne modifie pas l'identité du matériel. |
| Référence d'équipement inconnue dans un message | M10 rejette ou met en attente selon son contrat ; M01 ne crée aucun objet automatiquement. |
| Demande de transfert non approuvée | M01 retourne `TRANSFER_NOT_APPROVED` et garde la relation courante. |

## 12. Plan de tests orienté développement

### 12.1 Tests unitaires M01

- création station avec référence unique ;
- refus de référence dupliquée ;
- création capsule avec station existante ;
- refus capsule sans station ;
- création borne avec station existante ;
- distinction entre borne référencée et borne enrôlée ;
- création équipement avec catégorie admise et parent compatible ;
- refus catégorie ou parent inconnu ;
- modification descriptive avec versionnement ;
- refus modification d'un identifiant protégé ;
- refus de transfert non approuvé ;
- retour d'une réponse explicite pour chaque erreur métier.

### 12.2 Tests transactionnels

- échec après création d'une capsule mais avant création de sa relation : aucune capsule ne doit être confirmée comme créée ;
- échec lors de l'enregistrement de l'outbox : la transaction métier doit être annulée ;
- deux créations concurrentes avec la même référence : une seule réussit ;
- deux mises à jour sur la même version : la seconde reçoit un conflit ;
- retransmission du même `request_id` : aucun doublon ;
- même `request_id` avec contenu divergent : refus.

### 12.3 Tests d'intégration M01–M08–M09–M10

- M08 refuse une création hors périmètre avant l'appel métier M01 ;
- M01 publie `BorneRegistered` uniquement après enregistrement confirmé ;
- M10 reçoit le fait et crée son propre dossier d'enrôlement ;
- l'échec d'enrôlement M10 n'efface pas la borne du référentiel M01 ;
- l'échec temporaire de publication n'entraîne pas la perte de l'événement ;
- M09 reçoit le fait d'audit sans pouvoir modifier M01 ;
- les consommateurs résolvent les références via l'interface M01 et non par accès direct au stockage.

### 12.4 Tests de communication à réaliser dans M10 et sur la borne

Ces tests ne sont pas des tests unitaires M01, mais ils sont nécessaires pour valider les contrats utilisés par M01 :

- enrôlement à usage unique et refus de réutilisation du jeton ;
- authentification mutuelle du certificat de borne ;
- refus d'un certificat révoqué ;
- ACL empêchant une borne de publier/lire les sujets d'une autre station ;
- reconnexion MQTT et reprise des messages ;
- déduplication des messages QoS 1 ;
- distinction entre accusé MQTT et accusé applicatif ;
- communication borne–contrôleur avec le protocole réellement supporté par le matériel ;
- comportement en cas de coupure Internet et de perte du réseau local.

## 13. Décisions à valider ou à clôturer avant le code

| Référence | Sujet | Proposition de traitement dans cette version | État |
|---|---|---|---|
| M01-D01 | Champs station | Modèle minimal proposé, champs métier à arbitrer. | Ouvert |
| M01-D02 | Champs capsule | `display_label` et station de rattachement proposés ; caractéristiques détaillées à arbitrer. | Ouvert |
| M01-D03 | Identifiants RAHTI | UUIDv7 proposé pour identifiant technique ; format de référence visible à décider. | Ouvert |
| M01-D04 | Références constructeur/fournisseur | Identifiants externes séparés, unicité conditionnelle et non présumée. | À confirmer |
| M01-D05 | Catégories d'équipements | Catalogue contrôlé et extensible ; liste concrète à décider. | Ouvert |
| M01-D06 | Cardinalités réseau | Modèle extensible ; cardinalités par relation à approuver. | Ouvert |
| M01-D07 / D08 | Cycles de vie administratifs | Aucun état ou transition ajouté par supposition. | Ouvert |
| M01-D09 | Modification/réutilisation des identifiants | Identifiants immuables proposés ; procédure exceptionnelle à arbitrer. | À confirmer |
| M01-D10 | Transfert capsule/équipement | Opération désactivée tant que procédure approuvée absente. | Ouvert |
| M01-D11 | Remplacement de borne | Nouveau dossier + nouvel enrôlement M10 + révocation ancienne identité selon procédure ; procédure métier à valider. | Ouvert |
| M01-D12 | Archivage et conservation | Historique non destructif ; durée et suppression à arbitrer. | Ouvert |
| M01-D13 | Autorités opérationnelles | Permissions vérifiées par M08 ; matrice de permissions à aligner avec M08. | Dépend de M08 |
| M01-D14 | Propagation des changements | Événements versionnés et outbox proposés ; destinataires/accusés détaillés à spécifier avec M10/M09. | À confirmer |
| M01-D15 | Qualification matériel | Admission d'une catégorie après qualification ; critères exacts à définir. | Ouvert |
| M10-OD-02 à OD-09 | Identité technique, messages, accusés, états de connexion, stockage et reprise | Requis pour finaliser les contrats de borne. | Dépend de M10 |
| M10-OD-12 | Compatibilité multi-fournisseurs | Qualification des contrôleurs et adaptateurs de protocole. | Dépend du matériel |
| M10-OD-13 | Mise à jour des bornes | Cycle et compatibilité de version du logiciel local. | Dépend de M10 |

### 13.1 Décisions de protocole proposées

1. **Central–borne :** MQTT 5.0 sur TLS 1.3 avec certificats clients X.509, QoS 1 pour commandes et événements, identifiants applicatifs et déduplication obligatoires.
2. **Enrôlement :** HTTPS sur TLS 1.3 vers M10, avec jeton à usage unique et émission d'un certificat individuel ; aucun secret dans M01.
3. **Borne–contrôleur :** OPC UA Client/Server préféré si le contrôleur sélectionné le supporte ; sinon adaptateur Modbus TCP ou protocole constructeur validé. Le choix définitif exige le modèle et la documentation des contrôleurs.

Ces trois propositions doivent être validées dans la revue technique. La première et la deuxième peuvent être arrêtées au niveau de l'architecture d'intégration M10. La troisième ne peut pas être figée sans la référence matérielle exacte.

## 14. Conditions de sortie de revue

Le document pourra être déclaré techniquement validé lorsque :

- le modèle logique des objets et les contraintes de rattachement auront été acceptés ;
- le processus d'enregistrement d'une borne et sa séparation de l'enrôlement M10 seront approuvés ;
- les contrats internes de commandes, consultations et événements seront jugés suffisants pour la réalisation ;
- le protocole central–borne proposé et les principes de sécurité auront été arbitrés avec M10 ;
- les protocoles contrôleurs auront un statut explicite : validé après choix matériel ou bloqué en attente des références fournisseur ;
- les décisions M01 encore ouvertes auront un traitement explicite, sans être présentées comme déjà décidées ;
- les tests unitaires, transactionnels et intermodules auront des critères vérifiables.

La validation de ce document n'autorise pas les transferts, remplacements, suspensions, retraits ou suppressions dont les règles métier restent ouvertes. Elle n'autorise pas non plus le développement d'un pilote matériel sans documentation de protocole approuvée.

## 15. Traçabilité et sources techniques

| Sujet | Référence |
|---|---|
| Identifiants UUID et UUIDv7 | IETF RFC 9562 — https://datatracker.ietf.org/doc/html/rfc9562/ |
| MQTT 5.0, sessions et QoS | OASIS MQTT Version 5.0 — https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html |
| TLS 1.3 en vigueur au 31/12/2026 | IETF RFC 9846, juillet 2026 — https://datatracker.ietf.org/doc/html/rfc9846 |
| OPC UA et modèle d'information/communication | OPC Foundation, OPC 10000-1 — https://reference.opcfoundation.org/specs/OPC-10000-1/4 |
| Sécurité OPC UA | OPC Foundation, OPC 10000-2 — https://reference.opcfoundation.org/specs/OPC-10000-2/1 |
| Modbus et Modbus Security | Modbus Organization — https://www.modbus.org/modbus-specifications |

## 16. Historique des versions

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 31/12/2026 | Première rédaction, trop proche de la spécification fonctionnelle M01 ; remplacée par une conception orientée implémentation. | Retirée de la revue |
| 0.2 | 31/12/2026 | Refonte orientée développement : modèle logique, contrats de services, création/enrôlement d'une borne, événements, protocoles proposés, transactions et tests. | DRAFT — À REVUE |

**Statut du document : DRAFT — À REVUE.**

**Fin du document — `TEC_IMP_002_M01.md`.**
