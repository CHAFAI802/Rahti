# DEC_IMP_002_M04 — Spécification détaillée du module M04

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M04 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M04 Gestion des autorisations et des accès |
| Version | 1.0 |
| Statut | VALIDATED |
| Date | 30 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` |
| Module concerné | M04 — Gestion des autorisations et des accès |

## 1. Objet

Le présent document approfondit exclusivement M04. Il décrit comment la plateforme centrale vérifie et gère les autorisations logiques d'accès, les moyens d'accès associés, leur validité, leur révocation, les tentatives et les interactions avec la borne locale et les équipements des capsules. Il sert de base à la conception, au développement et aux tests ultérieurs.

Il ne choisit aucune technologie, aucun protocole, aucun mécanisme cryptographique et aucun modèle matériel de contrôle d'accès.

## 2. Références et autorité documentaire

| Référence | Portée utilisée |
|---|---|
| DOC-00 | § 6.6 : contrôle logique d'accès ; §§ 7-8 : composants et séparation des responsabilités. |
| DOC-01 | §§ 5.6, 7.1-7.4, 7.5 : autorisations, borne médiatrice et exécution locale limitée. |
| DOC-02 | DMB-06, DMB-25 à DMB-29, DMB-43 à DMB-51, DMB-56. |
| DOC-03 | § 7.2 FR-FIN-011 ; § 7.3 FR-ACC-001 à FR-ACC-007 ; § 7.6 FR-RES-003 à FR-RES-010 ; § 7.7 FR-SAF-005. |
| DOC-04 | NFR-SEC-001 à 006, NFR-REL-001/002/003, NFR-AVL-002 à 004 et exigences de traçabilité. |
| DEC_IMP_002 | § 4 M04 et §§ 5-6. |
| DEC_IMP_002_M02 | Contexte de réservation/session et événements de début/fin effective. |

Les documents validés ont autorité sur les règles métier. La présente spécification décrit leur application logique dans le périmètre de M04. Les points de conception explicitement laissés ouverts restent à préciser sans modifier les règles déjà validées.

## 3. Responsabilité et frontière de M04

**Responsabilité :** M04 est propriétaire de la décision logique qui détermine si une utilisation peut accéder à une capsule et dans quelles limites. Il gère l'autorisation, sa relation aux moyens d'accès, sa validité, sa révocation et la traçabilité des tentatives.

### 3.1 Périmètre inclus

- vérification des préconditions de création d'une autorisation ;
- gestion du cycle de vie de l'autorisation logique ;
- association du code personnel ou du QR Code à une autorisation unique ;
- validité et réutilisation pendant la session ;
- révocation, désactivation et récupération anonyme d'un moyen perdu ;
- contrôle et enregistrement des tentatives d'accès ;
- protections progressives contre les tentatives invalides ;
- échanges d'autorisation et d'événements avec la borne par M10.

### 3.2 Éléments exclus

- demandes, réservations et sessions : M02 ;
- confirmation financière : M03 ;
- identité et rattachement des stations/capsules : M01 ;
- transport des messages : M10 ;
- génération locale du moyen d'accès et coordination physique : borne locale, selon processus autorisé ;
- vérification technique locale du moyen présenté et exécution physique de l'accès : dispositif de contrôle d'accès de la capsule, à partir des autorisations et paramètres valides mis à sa disposition par la borne ; M04 conserve la propriété des règles et de l'état logique de l'autorisation ;
- sortie d'urgence physique, qui doit rester indépendante du logiciel.

### 3.3 Frontières obligatoires

- M02 fournit le contexte de réservation et de session ; M04 ne crée pas une réservation.
- M03 fournit la confirmation du paiement intégral ; M04 ne la déduit jamais d'une réservation ou d'une demande de paiement initiée.
- M04 est propriétaire des règles, des préconditions et de l'état logique des autorisations. En fonctionnement connecté, il porte la décision métier centrale relative à leur création, leur validité et leur révocation.
- En fonctionnement dégradé, la borne peut produire une autorisation locale limitée uniquement par application du processus, des règles et des paramètres préalablement autorisés par la plateforme centrale et encore valides. Cette production constitue l'exécution locale encadrée d'une capacité autorisée ; elle ne confère à la borne aucun pouvoir discrétionnaire.
- Le dispositif local de contrôle d'accès vérifie techniquement le moyen présenté au regard des données d'autorisation disponibles localement et exécute physiquement l'accès. Il ne crée ni ne modifie les règles métier et ne peut étendre une autorisation.
- M10 transporte les autorisations, les résultats et les événements ; il ne statue pas sur leur validité métier. M04 conserve la responsabilité de la cohérence logique des autorisations et de leur rapprochement après synchronisation.
- La sortie d'urgence ne doit pas dépendre de la validité d'une réservation, d'un paiement ou du contrôle d'accès normal.

## 4. Organisation interne proposée

| Sous-domaine | Responsabilité |
|---|---|
| M04.1 — Éligibilité | Vérifier réservation/session, paiement, capsule cible et conditions d'autorisation. |
| M04.2 — Cycle de vie de l'autorisation | Création logique, validité, révocation et désactivation. |
| M04.3 — Moyens d'accès | Association du code/QR choisi et remplacement après perte. |
| M04.4 — Tentatives et protection | Vérification, journalisation et temporisation des tentatives invalides. |
| M04.5 — Coordination locale | Transmission des autorisations, suivi des résultats d'accès et rapprochement des autorisations locales produites pendant une coupure. |

Cette décomposition est interne à M04 et ne préjuge pas d'une séparation physique en composants techniques.

## 5. Concepts fonctionnels

- **Autorisation logique :** droit temporaire d'accéder à une capsule dans le contexte d'une réservation/session.
- **Moyen d'accès :** code personnel ou QR Code choisi par le client et associé à une autorisation unique.
- **Tentative :** demande d'utilisation d'un moyen, acceptée ou rejetée.
- **Révocation/désactivation :** fin anticipée ou normale de l'autorisation ou du moyen associé.
- **Remplacement :** désactivation de l'ancien moyen et association d'un nouveau après vérification suffisante.
- **Résultat physique :** résultat remonté par la borne ou le dispositif ; distinct de la décision logique centrale.

## 6. Contrôle d'éligibilité et création de l'autorisation

### 6.1 Préconditions

Avant de créer ou activer une autorisation, M04 doit disposer d'éléments cohérents permettant de vérifier :
- la référence de réservation ou de session fournie par M02 ou, pour une nouvelle demande locale en fonctionnement dégradé, la référence unique de la demande et de l'affectation locales destinée à être rapprochée par M02 à la reconnexion ;
- l'identité et le rattachement de la capsule via M01 ;
- la confirmation effective du paiement intégral : fournie par M03 en fonctionnement connecté ou, pour une nouvelle demande locale en fonctionnement dégradé, établie localement par le canal autorisé et vérifiable selon DMB-46, puis conservée pour son intégration financière centrale ;
- la période et les conditions d'utilisation applicables ;
- les restrictions techniques/opérationnelles signalées par M05 et l'état de connectivité connu par M10 ;
- l'absence d'une autorisation incompatible déjà active pour ce même contexte.

La réservation seule ne vaut pas autorisation (DMB-06). Un paiement initié, partiel, échoué, en attente ou non vérifiable n'autorise pas la délivrance (FR-FIN-011).

### 6.2 Déroulement proposé en fonctionnement connecté

La séquence ci-dessous concerne les demandes traitées alors que la plateforme centrale est joignable. Le traitement d'une nouvelle demande locale pendant une coupure est décrit à la section 10.2.

1. M02 transmet une demande de création ou d'actualisation avec les références métier et la capsule cible.
2. M04 vérifie la complétude et la cohérence du contexte.
3. M04 obtient auprès de M03 un état explicite de paiement intégral confirmé.
4. M04 vérifie que la réservation/session demeure valide et concerne la capsule indiquée.
5. M04 vérifie les restrictions connues pour la capsule et la station.
6. Si toutes les conditions sont satisfaites, M04 crée une autorisation logique unique, avec capsule, contexte et période de validité.
7. Le client choisit le moyen prévu ; M04 associe ce moyen à l'autorisation unique. Pour une demande sur place, la génération physique du code/QR peut être exécutée localement par la borne dans le cadre du processus autorisé.
8. M04 demande à M10 de transmettre les éléments nécessaires à la borne.
9. M04 conserve le résultat de transmission connu et informe M02 de l'état logique de l'autorisation.

La transmission ne prouve pas à elle seule que l'accès physique a été exécuté. Ce résultat est un événement distinct à recevoir de la borne ou du dispositif compétent.

### 6.3 Refus ou attente

Si une précondition échoue, M04 refuse la demande ou la maintient en attente lorsque la situation est incertaine. Il retourne un résultat explicite à M02 et conserve la trace. Il ne contourne aucun contrôle de paiement, de capsule cible ou de validité.

## 7. Gestion des moyens d'accès

### 7.1 Choix et association

Après confirmation du paiement, le client choisit le code personnel ou le QR Code (DMB-25). Les deux moyens correspondent à la même autorisation et ne créent pas deux droits indépendants.

Pour une demande sur place, la borne locale peut générer le moyen choisi dans le cadre du processus autorisé. M04 conserve la relation logique entre le moyen et le droit ; les modalités concrètes de génération/transport sont à définir avec M10 et la borne.

Le QR Code de paiement est distinct du QR Code d'accès (DMB-17 et FR-FIN-007). Un moyen de paiement ne peut pas être interprété comme moyen d'accès.

### 7.2 Validité et réutilisation

1. M04 associe une période de validité à l'autorisation en cohérence avec les références reçues de M02.
2. Le moyen reste réutilisable pendant la session afin de permettre les sorties temporaires et retours prévus par DMB-26.
3. Une tentative est contrôlée par rapport à l'autorisation, à la capsule sollicitée et à la période applicable.
4. À la fin effective de la session ou lors d'une révocation valide, M04 désactive le moyen.
5. Les résultats d'accès reçus de la borne sont rapprochés de l'autorisation et conservés.

La réservation, le paiement, l'autorisation et la session restent quatre états distincts.

### 7.3 Révocation et désactivation

1. M04 reçoit un événement métier de fin effective ou de révocation.
2. Il vérifie l'origine et l'autorité de l'événement.
3. Il modifie l'état logique de l'autorisation et invalide le moyen.
4. Il demande à M10 de transmettre l'instruction à la borne si cela est nécessaire.
5. Il conserve motif, origine, date/heure et résultat de transmission.

Si la transmission est incertaine, M04 ne prétend pas que le dispositif distant a appliqué la révocation. Il expose cet état et déclenche le suivi requis.

## 8. Récupération anonyme d'un moyen perdu

Conformément à DMB-27, le client ne fournit pas d'identité civile et aucun code de récupération autonome ne remplace la vérification.

1. Le client fournit les éléments opérationnels disponibles (station, date/heure, durée, capsule et autres éléments pertinents).
2. L'opérateur habilité recherche la demande/réservation via M02.
3. Le système compare les éléments fournis avec les informations enregistrées. Dans un parcours assisté, l'historique des actions de l'opérateur est consultable ; la vérification ne dépend pas uniquement de sa mémoire.
4. Une vérification suffisamment concluante doit être obtenue selon des critères restant à formaliser.
5. Après validation de la procédure de remplacement, M04 désactive l'ancien moyen.
6. M04 déclenche la génération ou l'association d'un nouveau moyen au même droit logique.
7. M04 transmet les éléments nécessaires via M10 et suit le résultat disponible.
8. L'opération est tracée avec son motif, son origine, l'acteur et les horodatages.

La référence d'espace client peut aider à retrouver une réservation mais ne suffit pas, seule, à autoriser le remplacement.

## 9. Contrôle des tentatives

### 9.1 Vérification d'une tentative

La vérification technique de chaque présentation du moyen d'accès est effectuée localement par le dispositif de contrôle d'accès, à partir de l'autorisation et des paramètres valides qui lui sont disponibles par l'intermédiaire de la borne. Le dispositif vérifie notamment que le moyen correspond à une autorisation active selon les informations locales, qu'il concerne la capsule sollicitée et que sa période de validité n'est pas dépassée. Il n'accorde aucun droit qui ne figure pas dans les éléments d'autorisation reçus ou produits dans le cadre autorisé.

Pour chaque tentative et son résultat, M04 :
1. reçoit, par M10, l'événement transmis par la borne ou le dispositif compétent ;
2. vérifie l'origine, les références de l'autorisation, du moyen et de la capsule ainsi que la cohérence de l'événement ;
3. rapproche le résultat reçu de l'état logique de l'autorisation et des conditions de validité connues ;
4. enregistre la tentative, acceptée ou rejetée, son résultat, son origine et les références utiles ;
5. signale les incohérences ou résultats qui ne peuvent pas être rapprochés de manière concluante ;
6. fournit aux modules concernés un résultat intelligible sans exposer de secret.

M04 demeure propriétaire de la décision métier relative au droit d'accès et de son cycle de vie. Il ne commande pas directement le mécanisme physique et ne considère pas la seule transmission d'une autorisation comme la preuve qu'un accès physique a été exécuté. Si le dispositif local ne peut pas vérifier de manière fiable les éléments nécessaires, l'accès est refusé ou maintenu indéterminé sans ouverture.

### 9.2 Tentatives répétées

M04 comptabilise les tentatives invalides selon les paramètres configurés. Lorsque le seuil est atteint, la mesure de protection temporaire est appliquée exclusivement au moyen d'accès concerné. Elle ne doit entraîner ni la révocation de l'autorisation légitime, ni le blocage de la session du client, ni l'affectation ou le fonctionnement des autres capsules. M04 fait signaler l'événement à M09 et permet l'intervention de l'opérateur lorsque la règle le prévoit. Les seuils et durées restent à configurer par l'administration centrale.

La protection porte sur le moyen concerné et ne transforme pas, à elle seule, une tentative invalide en révocation de l'autorisation (DMB-28, DMB-29 ; FR-ACC-007).

### 9.3 Retransmissions

Une retransmission technique d'une même tentative ne doit pas produire d'effet artificiel en double. Des tentatives réellement distinctes restent distinctes. Les identifiants et la gestion des répétitions sont à préciser avec M10 conformément à NFR-REL-002.

## 10. Fonctionnement dégradé et sécurité des personnes

### 10.1 Exécution d'une autorisation reçue avant la coupure

Une autorisation préalablement reçue peut être exécutée localement pendant une coupure centrale seulement si son origine, son intégrité, la capsule cible et sa période de validité peuvent être vérifiées localement. Le dispositif de contrôle d'accès doit pouvoir vérifier l'autorisation de manière autonome lorsque la communication entre la capsule et la borne est interrompue, conformément à DMB-50. Si cette vérification autonome n'est pas possible, l'accès concerné n'est pas autorisé. La borne et le contrôleur n'ajoutent aucune règle et n'étendent pas la période ou le périmètre de l'autorisation reçue.

### 10.2 Création d'une autorisation locale pour une nouvelle demande pendant la coupure

Une nouvelle demande présentée sur la station sans réservation préalable peut être traitée uniquement dans le cadre du processus local préconfiguré et préalablement autorisé par la plateforme centrale, conformément à DOC-01 §7.5 et à DMB-45/DMB-46. Le parcours est introduit avec l'assistance d'un opérateur ou depuis le smartphone du client lorsque la connectivité locale nécessaire est disponible ; la borne ne constitue pas une interface client.

Dans ce parcours, la borne doit appliquer exclusivement les règles et paramètres transmis avant la coupure et encore valides. Elle vérifie la disponibilité locale en tenant compte des réservations centrales confirmées avant la coupure et toujours valides, des demandes, affectations et sessions locales, ainsi que des états techniques et de communication connus pour la capsule et son dispositif de contrôle d'accès. Si une donnée ou une condition indispensable ne peut pas être vérifiée de manière fiable, aucune affectation ni autorisation d'accès ne peut être confirmée.

La borne ne peut produire une autorisation locale limitée et générer le moyen d'accès choisi qu'après confirmation effective et vérifiable du paiement intégral par le canal utilisé. Un paiement électronique dont le résultat demeure incertain reste en attente et ne déclenche aucune autorisation. L'autorisation locale est produite uniquement par application des règles et paramètres d'autorisation relevant de M04, préalablement autorisés et encore valides ; elle ne constitue pas une décision discrétionnaire de la borne.

Toute autorisation locale produite pendant la coupure doit être identifiable comme telle et rattachée aux références de la demande locale, de la station, de la capsule, de la période de validité et de la confirmation de paiement correspondante. Les événements associés, les résultats d'accès et les horodatages disponibles sont conservés localement. M04 reste propriétaire de la cohérence logique des autorisations ; M02 reste propriétaire du cycle de la demande et de la session, M03 du fait financier, et M10 du transport et de la synchronisation des événements.

À la reconnexion, M10 transmet les événements locaux aux modules propriétaires. M02 rapproche la demande et l'affectation locales dans le cycle du client ; M03 intègre et rapproche le fait financier ; M04 vérifie l'origine et la cohérence des autorisations locales avec les règles et paramètres préalablement autorisés, reconnaît les retransmissions et les rapproche de son état logique central. Une incohérence ou une autorisation ne pouvant pas être justifiée reste identifiable et soumise à traitement contrôlé ; la synchronisation ne transforme pas rétroactivement une opération non conforme en autorisation valide.

### 10.3 Perte de communication avec la capsule ou son dispositif de contrôle d'accès

En cas de perte de communication entre la borne et une capsule, les nouvelles affectations à cette capsule sont suspendues et l'incident est enregistré. Les autres capsules de la station ne sont pas automatiquement suspendues (DMB-50). Un client disposant déjà d'une autorisation valide peut continuer à utiliser sa capsule uniquement si son dispositif de contrôle d'accès peut vérifier localement et de manière autonome cette autorisation pendant la perte de communication.

En cas de perte de communication avec le dispositif de contrôle d'accès lui-même, toute nouvelle autorisation pour la capsule concernée est suspendue. Si un client se trouve à l'intérieur, sa possibilité de sortir en toute sécurité doit être préservée. Si le client sort temporairement et que le dispositif ne peut plus vérifier son autorisation, son retour est suspendu jusqu'au rétablissement du contrôle d'accès. L'incident est enregistré et signalé ; la remise en service nécessite une vérification du dispositif (DMB-51).

### 10.4 Sortie d'urgence

La sortie d'urgence physique doit rester indépendante de la réservation, du paiement, de la plateforme et du contrôle d'accès normal (DMB-56). Aucun comportement de M04, de la borne ou du contrôleur d'accès ne peut bloquer la sortie de secours.

## 11. Interactions avec les autres modules et composants

| Interlocuteur | Échange | Limite |
|---|---|---|
| M01 | Identité et rattachement station/capsule. | M01 tient le référentiel. |
| M02 | Réservation, demande et affectation locales, session, fin effective, cible et contexte de remplacement. | M02 tient le cycle client et rapproche les opérations locales après reconnexion. |
| M03 | Confirmation du paiement intégral en fonctionnement connecté ; intégration centrale des confirmations locales après reconnexion. | M03 tient le fait financier ; M04 ne crée ni ne confirme la transaction. |
| M05 | Restrictions techniques/opérationnelles. | M05 tient incidents et états techniques. |
| M08 | Identité et permission de l'acteur professionnel. | M08 tient les permissions. |
| M09 | Tentatives suspectes, refus répétés et événements d'accès. | M09 centralise/alerte. |
| M10 | Transmission des autorisations, moyens, résultats d'accès et événements locaux, puis synchronisation. | M10 transporte les échanges sans prendre les décisions métier. |
| Borne locale | Réception des autorisations centrales ; application des règles préconfigurées pour produire une autorisation locale limitée en mode dégradé après confirmation locale du paiement intégral ; génération du moyen et remontée des résultats. | N'ajoute ni ne modifie les règles métier et n'agit que dans le périmètre préalablement autorisé. |
| Contrôleur d'accès | Vérification technique locale du moyen au regard des autorisations disponibles et exécution physique de l'accès. | Ne crée ni ne modifie les règles métier ou les droits logiques détenus par M04. |

## 12. Scénarios d'erreur

| Situation | Comportement attendu |
|---|---|
| Réservation inexistante ou incohérente | Refuser la création d'autorisation. |
| Paiement non confirmé ou incertain | Ne pas délivrer l'autorisation. |
| Capsule inconnue ou non rattachée à la station | Refuser et signaler l'incohérence à M01/M10. |
| Autorisation incompatible déjà active | Empêcher la création en double et déclencher une vérification. |
| Transmission vers la borne interrompue | Conserver le résultat comme incertain/en attente ; ne pas prétendre à l'exécution physique. |
| Moyen expiré ou révoqué | Refuser et enregistrer la tentative. |
| QR de paiement présenté comme accès | Refuser ; conserver la distinction des usages. |
| Vérification de récupération non concluante | Ne pas réémettre de moyen. |
| Perte de communication entre la borne et une capsule | Suspendre les nouvelles affectations à cette capsule ; poursuivre les autres capsules selon leurs conditions propres. |
| Perte de communication avec le dispositif de contrôle d'accès | Suspendre les nouvelles autorisations ; préserver la sortie de la personne déjà à l'intérieur et suspendre son retour après sortie si le contrôle local ne peut plus vérifier son droit. |
| Tentatives invalides répétées | Appliquer la protection temporaire au seul moyen concerné, sans révoquer le droit légitime ni bloquer la session ou les autres capsules. |
| Nouvelle demande locale pendant une coupure sans règle valide, disponibilité vérifiable ou paiement intégral confirmé | Ne pas confirmer l'affectation et ne pas produire d'autorisation locale. |
| Retransmission technique | Éviter les doubles effets sans fusionner les tentatives distinctes. |

## 13. Critères de vérification

- Aucune autorisation n'est créée sans paiement intégral confirmé.
- Le code et le QR choisis correspondent à une même autorisation.
- La validité est cohérente avec le cycle d'utilisation défini par M02.
- Les sorties temporaires et retours sont possibles pendant la validité prévue.
- La fin effective ou une révocation désactive le moyen.
- Toute tentative acceptée ou rejetée est traçable.
- Les tentatives répétées déclenchent une protection temporaire limitée au moyen concerné, sans révoquer le droit légitime, bloquer la session ou affecter les autres capsules.
- La récupération d'un moyen perdu reste anonyme et exige une vérification concluante.
- Les autorisations préalablement reçues sont exécutées hors connexion seulement si leur validité locale peut être vérifiée de manière autonome par les équipements concernés.
- Une nouvelle demande locale en fonctionnement dégradé ne produit une autorisation locale limitée qu'après vérification de la disponibilité et confirmation locale du paiement intégral, dans le cadre de règles préalablement autorisées et encore valides.
- La perte de communication avec le dispositif de contrôle d'accès suspend les nouvelles autorisations ; elle ne doit pas empêcher la sortie d'une personne déjà à l'intérieur et peut suspendre son retour après une sortie temporaire tant que le contrôle local n'est pas rétabli.
- La sortie de secours physique reste indépendante de M04, de la borne et du contrôleur d'accès.

## 14. Registre des points à décider

| Référence | Sujet ouvert | Conséquence | Référence liée |
|---|---|---|---|
| M04-P01 | Durée de validité et référence temporelle de l'autorisation | Contrôle du droit et du mode hors connexion. | DMB-26 ; NFR-REL-003. |
| M04-P02 | Critères de vérification concluante pour récupération anonyme | Autoriser le remplacement d'un moyen perdu. | DMB-27. |
| M04-P03 | Seuils et temporisations des tentatives invalides | Protection progressive. | DMB-28/29. |
| M04-P04 | Génération locale du code/QR et preuve de réception | Intégration borne/contrôleur. | DOC-01 §§5.6, 7.2, 7.4 ; M10. |
| M04-P05 | Source fiable du début et de la fin effective d'une session | Activation/désactivation cohérente. | M02, M05, M10. |
| M04-P06 | Révocation et propagation en cas de coupure | Gestion des pertes et révocations. | DMB-27, DMB-43 à DMB-51. |
| M04-P07 | Identifiants de messages/tentatives et retransmissions | Prévention des doubles traitements. | NFR-REL-002. |
| M04-P08 | Capacités locales autonomes du contrôleur | Vérification hors connexion. | DMB-50/51 ; NFR-INT-001. |

## 15. Limites

Le document ne fixe ni modèle physique de données, ni formats de code/QR, protocoles, cryptographie, capteurs, serrures, interfaces matérielles ou procédures physiques d'évacuation. Il ne redéfinit pas les règles de réservation et de paiement.

## 16. Traçabilité

| Référence | Couverture |
|---|---|
| DOC-00 §6.6, §§7-8 | Capacités logiques d'accès et séparation des composants. |
| DOC-01 §§5.6, 7.1-7.5 | Contrôle logique, borne médiatrice, autorisations préalables et production encadrée d'autorisations locales en mode dégradé. |
| DOC-02 DMB-06, DMB-25 à DMB-29 | Préconditions, choix de moyen, validité, récupération, tentatives. |
| DOC-03 §7.2 FR-FIN-011 ; §7.3 FR-ACC-001 à FR-ACC-007 | Paiement préalable, moyens, validité, révocation, récupération. |
| DOC-02 DMB-43 à DMB-51 ; DOC-03 §7.6 FR-RES-003 à FR-RES-010 | Continuité locale et défaillances. |
| DOC-02 DMB-56 ; DOC-03 §7.7 FR-SAF-005 | Sortie de secours indépendante. |
| DOC-04 NFR-SEC-*, NFR-REL-001/002/003, NFR-AVL-002 à 004 | Sécurité, intégrité, temporalité et dégradation. |
| DEC_IMP_002 §§4-6 | Frontières M04/M10/composants externes. |

## 17. Conclusion de revue

Les corrections ciblées ont clarifié la distinction entre la propriété métier des autorisations par M04, leur exécution locale encadrée par la borne en fonctionnement dégradé et la vérification technique effectuée par le dispositif de contrôle d'accès. Le traitement des nouvelles demandes locales hors connexion, la portée de la protection contre les tentatives répétées et le comportement en cas de défaillance du dispositif de contrôle d'accès sont alignés sur les décisions métier et exigences fonctionnelles validées. Aucun point bloquant ne subsiste dans le périmètre de cette spécification logique.

## 18. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M04 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 30/12/2026 | Corrections ciblées après revue de cohérence avec les décisions métier et exigences fonctionnelles validées ; aucun point bloquant restant. | VALIDATED |

**Statut du document : VALIDATED.**

**Fin du document — `DEC_IMP_002_M04.md`**
