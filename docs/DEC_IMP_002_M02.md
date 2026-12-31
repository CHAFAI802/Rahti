# DEC_IMP_002_M02 — Spécification détaillée du module M02

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M02 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M02 Gestion des clients, réservations et sessions |
| Version | 0.1 |
| Statut | DRAFT — À REVUE |
| Date | 30 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` — Décomposition de la plateforme centrale RAHTI en modules logiciels |
| Référence de méthode | `DEC_IMP_002_M01.md` — Spécification détaillée du module M01 |
| Module concerné | M02 — Gestion des clients, réservations et sessions |

---

## 1. Objet du document

Le présent document approfondit exclusivement le module **M02 — Gestion des clients, réservations et sessions** de la plateforme centrale RAHTI.

Il transforme la responsabilité générale définie dans `DEC_IMP_002.md` en une spécification logicielle orientée vers l'exécution réelle du module. Il décrit les opérations que M02 doit prendre en charge, leur déroulement logique, les contrôles à effectuer, les résultats attendus, les situations d'erreur, les interactions avec les autres modules et les points qui restent à arbitrer.

Cette spécification doit servir d'appui à la conception technique, au développement et aux tests de M02 lorsque les choix technologiques auront été sélectionnés. Elle ne décrit pas seulement des écrans ou des parcours de navigation : elle précise les traitements métier que le logiciel doit exécuter derrière les interfaces utilisées par le client ou par le personnel.

Le document ne choisit aucune technologie. Il ne fixe ni langage, ni framework, ni schéma physique de base de données, ni API, ni protocole, ni mécanisme technique de stockage ou de déploiement.

## 2. Références et autorité documentaire

Les références suivantes encadrent la présente spécification :

| Référence | Document | Sections ou exigences utilisées |
|---|---|---|
| DOC-00 | `00_PROJECT_VISION.md`, version 1.0 | §§ 5.1, 6.3, 7.1 et 8 : client, réservation, système central, anonymat et principes directeurs. |
| DOC-01 | `01_PROJECT_SCOPE.md`, version 1.1 | §§ 5.3, 5.4, 5.6, 7.1, 7.2, 7.4 et 7.5 : client, demandes, réservations, sessions, accès, répartition central/local et fonctionnement dégradé. |
| DOC-02 | `02_BUSINESS_REQUIREMENTS.md`, version 1.0 | DMB-01 à DMB-12 ; DMB-13 à DMB-16 ; DMB-19 et DMB-20 ; DMB-25 à DMB-27 ; DMB-41 et DMB-42 ; DMB-43 à DMB-51. |
| DOC-03 | `03_FUNCTIONAL_REQUIREMENTS.md`, version 1.0 | § 6.1 ; § 7.1, FR-CLI-001 à FR-CLI-012 ; § 7.2, FR-FIN-005 et FR-FIN-009 à FR-FIN-011 ; § 7.3, FR-ACC-001 à FR-ACC-005 ; § 7.4, FR-OPS-009 à FR-OPS-012 ; § 7.5, FR-GOV-007 et FR-GOV-008 ; § 7.6, FR-RES-001 à FR-RES-010. |
| DOC-04 | `04_NON_FUNCTIONAL_REQUIREMENTS.md`, version 1.0 | Exigences transversales de performance et de concurrence, disponibilité et dégradation maîtrisée, intégrité et reprise, sécurité, confidentialité, évolutivité et maintenabilité. |
| DEC_IMP_002 | `DEC_IMP_002.md` | § 4, responsabilité et frontière de M02 ; §§ 5 et 6, interfaces et principes de collaboration entre modules. |
| DEC_IMP_002_M01 | `DEC_IMP_002_M01.md`, version 1.0 | Référentiel des stations, capsules et équipements ; identité et rattachements fournis par M01. |

Les documents DOC-00 à DOC-04 et les décisions d'architecture validées restent les références normatives. Le présent document les applique au périmètre de M02 ; il ne les remplace pas et ne modifie aucune décision métier déjà validée.

### 2.1 Règle de lecture des éléments de cette spécification

Les éléments sont distingués selon leur autorité :

- **Règle établie :** obligation ou décision explicitement définie dans un document de référence validé. Elle doit être respectée par M02.
- **Comportement de référence proposé :** séquence de traitement, contrôle ou résultat proposé pour rendre la règle exécutable dans le logiciel. Il est soumis à la revue du présent document.
- **À décider :** paramètre ou règle que les documents de référence laissent ouvert. Le présent document ne lui attribue pas arbitrairement une valeur. Lorsqu'une opération dépend de ce point, son exécution doit rester limitée au comportement conservatoire décrit.

La validation future de cette spécification approuvera les comportements de référence effectivement examinés. Elle ne transformera pas les paramètres et questions explicitement laissés ouverts en décisions implicites.

## 3. Responsabilité et périmètre de M02

### 3.1 Responsabilité retenue

M02 gère le parcours opérationnel du client, depuis sa demande jusqu'à la clôture de sa session d'utilisation.

Il est responsable de :

- prendre en charge les demandes effectuées à distance ou directement sur place ;
- conserver l'origine de la demande et le mode de traitement du parcours sur place ;
- gérer le contexte opérationnel anonyme du client et les références permettant de retrouver sa demande ;
- rechercher les capsules commercialement disponibles pour une période déterminée ;
- créer et suivre les réservations, y compris lorsqu'un paiement reste à confirmer ;
- distinguer clairement la réservation, le paiement, l'autorisation d'accès et la session effective ;
- gérer le début, le suivi, la prolongation, le transfert et la fin des sessions ;
- déclencher les échanges métier nécessaires avec les modules propriétaires des paiements, autorisations, états techniques et notifications.

### 3.2 Inclus dans le périmètre

M02 couvre les sous-domaines fonctionnels suivants :

1. **Parcours et demandes clients :** enregistrement, origine, canal, mode assisté ou autonome, consentement dans le parcours assisté et suivi de la demande.
2. **Références anonymes du client :** création et gestion des références opérationnelles nécessaires au suivi de la demande et à l'accès temporaire aux informations associées.
3. **Disponibilité commerciale :** recherche des capsules qui peuvent être proposées pour la période exacte demandée, à partir des informations détenues par M02 et des informations fournies par les modules concernés.
4. **Réservations :** création, immobilisation temporaire, suivi, confirmation, expiration et traitement des situations particulières.
5. **Sessions :** distinction avec la réservation, suivi de l'occupation effective, prolongation, transfert et clôture.
6. **Coordination métier :** sollicitation de M03, M04, M05, M09 et M10 aux étapes où leurs responsabilités sont nécessaires.

### 3.3 Éléments exclus

M02 ne prend pas en charge :

- l'identification structurelle des stations, capsules et équipements : M01 ;
- la définition des tarifs, le calcul financier de référence, les transactions, l'encaissement, les remboursements et le rapprochement financier : M03 ;
- la création, l'émission, la vérification technique, la révocation et la gestion des moyens d'accès physiques : M04, avec les échanges vers la borne assurés par M10 ;
- la gestion des états techniques, incidents, nettoyages, maintenances et rétablissements : M05 ;
- la gestion des journées de travail, tâches et équipes : M06 ;
- les dossiers du personnel et leurs habilitations professionnelles : M07 ;
- les comptes professionnels et permissions informatiques : M08 ;
- la production et la diffusion des notifications, alertes, journaux d'audit, tableaux de bord et rapports : M09 ;
- le transport des messages, l'intégration des bornes, les communications avec les équipements et la synchronisation technique : M10 ;
- l'exécution physique des commandes et les opérations matérielles dans les capsules.

### 3.4 Frontières métier à préserver

M02 est propriétaire du cycle de vie de la demande, de la réservation et de la session. Il ne devient pas propriétaire des états métiers appartenant aux autres modules.

| Notion | Propriétaire fonctionnel | Responsabilité de M02 |
|---|---|---|
| Identité et rattachement d'une station ou d'une capsule | M01 | Utiliser les références stables fournies par M01. |
| Disponibilité commerciale pour une période | M02 | Calculer et décider si une capsule peut être proposée, en tenant compte des données requises. |
| État technique et indisponibilité technique/opérationnelle | M05 | Consommer l'information et exclure les capsules concernées. |
| Connectivité de la station et transport des événements | M10, selon les règles de continuité définies | Consommer l'état de connectivité et traiter les informations métier intégrées. |
| Tarifs, montant dû et état financier d'une transaction | M03 | Demander les informations nécessaires et exploiter les confirmations reçues. |
| Autorisation logique d'accès | M04 | Demander sa création ou sa mise à jour lorsque les préconditions sont satisfaites. |
| Émission et transport des notifications | M09 | Déclencher les événements métier et fournir les informations utiles. |
| Exécution physique d'un accès ou d'une commande | Borne locale et équipements de capsule | Ne pas commander directement les équipements. |

Une réservation ne constitue pas une autorisation d'accès. Un paiement confirmé ne constitue pas, à lui seul, une session commencée. L'émission d'une autorisation ne prouve pas non plus que l'occupation physique a effectivement commencé.

## 4. Organisation interne proposée de M02

La décomposition ci-dessous est une proposition de conception interne à examiner. Elle ne crée pas de nouveaux modules principaux au niveau de DEC_IMP_002.

| Référence | Sous-domaine proposé | Responsabilité |
|---|---|---|
| M02.1 | Gestion du contexte client et des demandes | Représenter le client de manière anonyme, enregistrer la demande, son origine, son mode de traitement et son suivi. |
| M02.2 | Recherche et calcul de disponibilité commerciale | Déterminer les capsules candidates pour une période demandée et prévenir les affectations incompatibles. |
| M02.3 | Gestion du cycle de vie des réservations | Enregistrer, immobiliser, suivre, confirmer, expirer et traiter les réservations. |
| M02.4 | Gestion du cycle de vie des sessions | Enregistrer l'occupation effective, le suivi temporel, la fin réelle et les événements associés. |
| M02.5 | Gestion des prolongations et transferts | Vérifier les périodes supplémentaires, préparer une prolongation ou proposer un transfert, puis coordonner leur confirmation. |
| M02.6 | Gestion des références opérationnelles anonymes | Générer et gérer les références permettant de retrouver une demande ou un espace temporaire client, distinctes des moyens d'accès physiques. |

**Point de conception proposé :** M02 peut être organisé autour de ces six sous-domaines, tout en conservant une responsabilité fonctionnelle unique sur le cycle demande–réservation–session. La séparation physique en composants logiciels n'est pas décidée à ce stade.

## 5. Concepts métier manipulés par M02

Cette section décrit les informations logiques nécessaires aux traitements. Elle ne constitue pas un modèle de données physique et ne fixe pas encore les attributs, types, clés ou relations techniques.

### 5.1 Demande client

Une demande représente l'intention opérationnelle d'un client d'obtenir l'utilisation d'une capsule.

Elle doit permettre de retrouver au minimum :

- une référence interne de demande ;
- l'origine : réservation préalable à distance ou demande effectuée sur place ;
- pour une demande sur place, le mode : assisté ou autonome ;
- la station et la période souhaitées ;
- la durée ou les conditions temporelles demandées ;
- la capsule attribuée, lorsqu'une affectation a eu lieu ;
- le contexte de consentement requis dans le parcours assisté ;
- les références vers la réservation, les opérations financières et les événements associés.

Une demande peut ne pas aboutir à une réservation confirmée. L'historique de la demande doit permettre de retrouver son résultat et les étapes pertinentes.

### 5.2 Contexte client anonyme

Le terme « client » désigne ici la partie qui demande et utilise le service, et non nécessairement une personne identifiée dans un compte permanent.

M02 doit pouvoir rattacher entre elles les opérations d'un même parcours au moyen de références opérationnelles générées par RAHTI. Il ne doit pas exiger la création d'un compte personnel ni la collecte du nom, du prénom, d'une pièce d'identité, d'un numéro de téléphone ou d'une adresse électronique.

Le contexte client ne doit contenir que les informations nécessaires au suivi de la demande, de la réservation, du paiement, de l'accès et de la session, dans les limites de DOC-01, DMB-41, DMB-42 et FR-GOV-008.

### 5.3 Réservation

Une réservation représente l'enregistrement d'une affectation prévue à une capsule pour une période demandée ou convenue.

Elle doit être distincte :

- de la demande qui l'a initiée ;
- de l'immobilisation temporaire d'un créneau, si celle-ci est appliquée ;
- de l'état du paiement détenu par M03 ;
- de l'autorisation d'accès détenue par M04 ;
- de la session effective d'occupation.

Une réservation peut être enregistrée alors que le paiement n'est pas encore confirmé. Cette situation ne permet pas l'accès à la capsule.

### 5.4 Immobilisation temporaire

Une immobilisation représente la protection temporaire d'un créneau pendant que le client effectue le paiement, conformément à DMB-08.

Elle n'est ni un paiement, ni une confirmation définitive de réservation, ni une autorisation d'accès. Sa durée et les paramètres de son expiration restent à définir.

### 5.5 Session d'utilisation

Une session représente l'utilisation effective d'une capsule par un client, depuis son début réel jusqu'à sa fin effective.

La session est indépendante de la seule existence d'une réservation ou d'une autorisation. Son début et sa fin doivent être enregistrés à partir d'événements fiables, dont la source précise reste à définir avec les interfaces locales disponibles.

Une sortie temporaire suivie d'un retour pendant la validité du moyen d'accès ne clôture pas automatiquement la session (DMB-26).

### 5.6 Référence opérationnelle et référence d'espace client

M02 gère les références opérationnelles permettant de retrouver une demande ou réservation sans identité civile. La référence permettant d'accéder à l'espace temporaire anonyme du client est distincte :

- du code personnel d'accès à la capsule ;
- du QR Code d'accès à la capsule ;
- du QR Code de paiement ;
- de toute permission ou autorisation d'accès physique.

La durée de validité et les mécanismes de protection de la référence d'espace client restent à spécifier conformément à FR-GOV-007.

### 5.7 Opération de prolongation et opération de transfert

Une prolongation représente la demande d'étendre la durée d'une session ou d'une réservation selon les règles tarifaires et de disponibilité applicables.

Un transfert représente une opération distincte permettant de poursuivre l'utilisation dans une autre capsule lorsque la capsule actuelle ne peut pas être conservée pour la période supplémentaire. Il doit garder le lien avec la réservation et la session d'origine.

Les modalités de représentation exactes de ces opérations restent proposées dans ce document et seront examinées lors de la revue.

## 6. Recherche et détermination de la disponibilité commerciale

### 6.1 Responsabilité

M02 est responsable de la disponibilité commerciale des capsules. Cette disponibilité ne correspond pas à un simple état « disponible » reçu d'une capsule ou d'une borne.

Pour une période exacte demandée, M02 doit tenir compte au minimum :

- des références de stations et de capsules fournies par M01 ;
- des réservations existantes et immobilisations non expirées gérées par M02 ;
- des sessions en cours et des périodes réellement occupées gérées par M02 ;
- des indisponibilités techniques, opérations de nettoyage, maintenances et incidents fournis par M05 ;
- de la connectivité et de l'éligibilité de la station aux réservations distantes communiquées via M10 ;
- des indisponibilités propres à une capsule lorsque la communication ou le contrôle d'accès de cette capsule ne permet plus une nouvelle affectation, selon DMB-50 et DMB-51.

### 6.2 Séquence logique de recherche

**Déclencheur :** réception d'une demande de recherche de disponibilité pour une station ou une zone de service et une période précise.

M02 doit :

1. vérifier que les informations nécessaires à la recherche sont présentes et cohérentes ;
2. obtenir de M01 les stations et capsules correspondant au périmètre de recherche ;
3. vérifier, via M10, que la station peut recevoir de nouvelles réservations distantes lorsque la demande provient d'un canal distant ;
4. obtenir de M05 les états et indisponibilités techniques/opérationnelles pertinents pour la période ;
5. examiner les réservations et immobilisations déjà enregistrées ;
6. examiner les sessions en cours et les périodes d'occupation qui peuvent affecter la période demandée ;
7. exclure toute capsule dont l'état ou les informations disponibles ne permettent pas de confirmer son éligibilité ;
8. retourner les capsules qui restent commercialement disponibles pour la totalité de la période demandée.

Pour une demande sur place, les règles du traitement local peuvent s'appliquer lorsque la station est déconnectée ; cette exécution locale relève de la borne et du processus autorisé, et non d'une décision centrale simulée en l'absence de communication.

### 6.3 Règles de calcul

- Une capsule techniquement opérationnelle n'est pas automatiquement commercialement disponible.
- Une capsule affectée par une réservation, une session ou une immobilisation incompatible avec la période demandée ne doit pas être proposée.
- Une capsule en nettoyage, en maintenance, affectée par un incident ou déclarée techniquement indisponible ne doit pas être proposée pour une période qui chevauche cette indisponibilité.
- Une capsule dont l'état requis ne peut pas être vérifié ne doit pas être présentée comme disponible.
- La recherche porte sur la période exacte demandée, et non sur une estimation approximative.
- La perte de communication avec une capsule affecte cette capsule pour les nouvelles affectations ; elle ne rend pas automatiquement toutes les capsules de la station indisponibles.
- Une station déconnectée est exclue des nouvelles réservations à distance jusqu'à la synchronisation et à la réconciliation confirmées.

### 6.4 Résultat de recherche

Le résultat doit distinguer au minimum :

- une ou plusieurs capsules éligibles ;
- aucune capsule disponible pour la période demandée ;
- une recherche impossible à conclure parce qu'une information obligatoire est indisponible ou incertaine.

Dans le dernier cas, M02 ne doit pas transformer une absence d'information en disponibilité positive. Le résultat doit indiquer que l'opération ne peut pas être confirmée et permettre une nouvelle vérification lorsque les dépendances seront de nouveau disponibles.

### 6.5 Nouvelle vérification lors de l'affectation

Le résultat d'une recherche de disponibilité ne constitue pas à lui seul une réservation.

Au moment de créer ou de confirmer l'affectation, M02 doit refaire les contrôles nécessaires afin de tenir compte des demandes concurrentes et des changements survenus depuis la recherche initiale. La réservation et la protection du créneau doivent être réalisées de manière cohérente, sans permettre deux affectations incompatibles pour une même capsule et une même période.

Les mécanismes techniques de concurrence et de verrouillage restent à définir, mais le résultat métier attendu est l'absence de double affectation.

## 7. Gestion des demandes clients

### 7.1 Enregistrement d'une demande

**Déclencheur :** le client commence un parcours de réservation préalable ou une demande effectuée directement sur place.

M02 doit :

1. recevoir les informations nécessaires à la demande ;
2. déterminer et enregistrer son origine : distante ou sur place ;
3. si la demande est sur place, enregistrer son mode : assisté par un opérateur ou autonome depuis le smartphone du client ;
4. créer une référence interne de demande ;
5. rattacher les opérations suivantes au même contexte de demande ;
6. appliquer les contrôles d'accès et de responsabilité pertinents via M08 ;
7. conserver le résultat et les événements significatifs du parcours.

**Résultat attendu :** une demande identifiable et traçable, même si elle n'aboutit pas à une réservation.

**Erreurs ou refus possibles :** informations obligatoires absentes ; station ou capsule inconnue ; parcours non autorisé ; station non éligible au canal demandé ; information de disponibilité impossible à vérifier.

### 7.2 Parcours préalable à distance

Le parcours distant permet au client de rechercher une disponibilité et de créer une réservation avant son arrivée à la station.

Le comportement logique proposé est le suivant :

1. recevoir la période et les critères de recherche ;
2. fournir les résultats de disponibilité calculés conformément à la section 6 ;
3. recevoir le choix du client parmi les capsules effectivement proposées ;
4. refaire une vérification de disponibilité au moment de l'affectation ;
5. obtenir auprès de M03 les informations tarifaires et le montant applicable ;
6. créer la réservation et, si les règles paramétrées le prévoient, immobiliser temporairement le créneau ;
7. demander à M03 d'ouvrir ou de suivre le processus de paiement correspondant ;
8. transmettre au client les informations lui permettant de suivre sa demande et son paiement ;
9. attendre la confirmation financière avant de considérer la réservation comme payée et de solliciter M04 pour l'autorisation d'accès.

Aucune réservation distante ne peut être attribuée à une station que la plateforme centrale considère temporairement injoignable.

### 7.3 Parcours sur place assisté

Le parcours assisté est réalisé avec l'aide d'un opérateur habilité.

M02 doit :

1. enregistrer l'origine « demande sur place » et le mode « assisté » ;
2. identifier l'opérateur intervenant au moyen de son compte professionnel ;
3. enregistrer les actions effectuées par l'opérateur dans le cadre de la demande ;
4. recueillir et conserver la trace de l'accord du client avant les opérations effectuées pour son compte ;
5. exécuter les mêmes contrôles de disponibilité et d'affectation que ceux applicables à une demande sur place ;
6. permettre la coordination avec M03 pour le paiement, sans faire de l'opérateur le payeur ;
7. conserver distinctement la référence du client/demande et l'identité de l'opérateur.

L'opérateur peut effectuer des manipulations opérationnelles liées au paiement selon son habilitation, mais le client demeure toujours le payeur. Les actions de l'opérateur sont traçables sous son propre compte.

### 7.4 Parcours sur place autonome

Le parcours autonome sur place est réalisé par le client depuis son propre smartphone.

M02 doit distinguer ce parcours du parcours assisté et conserver cette information dans la demande et son historique.

La manière dont le smartphone atteint les services de RAHTI en fonctionnement connecté reste à définir dans les contrats d'interface. En fonctionnement dégradé, le parcours autonome ne peut être proposé que lorsque la connectivité entre le smartphone et les services locaux est effectivement disponible.

La borne locale n'est pas une interface générale destinée à être utilisée directement par le client. Elle assure les traitements locaux autorisés et les échanges nécessaires avec les capsules.

### 7.5 Consentement et attribution des actions

Dans le parcours assisté, M02 doit pouvoir enregistrer :

- qu'un accord du client a été recueilli ;
- l'opération ou l'étape concernée par cet accord ;
- la demande à laquelle l'accord se rapporte ;
- l'opérateur ayant effectué les manipulations ;
- la date et l'heure de l'événement.

La forme exacte du consentement, son mode de preuve et les règles de conservation sont à préciser. L'absence de consentement requis empêche l'exécution de l'opération assistée concernée.

## 8. Gestion du cycle de vie des réservations

### 8.1 Création d'une réservation

**Préconditions :** une demande a été enregistrée ; la période est déterminée ; une capsule a été sélectionnée ; les informations nécessaires à la disponibilité peuvent être vérifiées.

M02 doit :

1. vérifier que la capsule existe et est rattachée à la station concernée auprès de M01 ;
2. vérifier que la station est éligible au canal de réservation utilisé ;
3. demander à M05 l'état technique et les indisponibilités applicables ;
4. vérifier les réservations, immobilisations et sessions qui pourraient se chevaucher ;
5. refaire le contrôle de disponibilité immédiatement avant l'affectation ;
6. obtenir de M03 le prix calculé, la formule et la référence tarifaire applicables ;
7. enregistrer la réservation avec une référence unique ;
8. conserver l'origine de la demande, le mode assisté/autonome le cas échéant, la capsule, la station et la période ;
9. distinguer explicitement l'état de la réservation de l'état du paiement ;
10. demander à M03 le traitement financier correspondant.

**Résultat attendu :** une réservation enregistrée, avec un état qui indique clairement si le paiement reste attendu ou s'il est confirmé.

La création d'une réservation avant paiement est autorisée. Elle ne crée aucune autorisation d'accès et ne doit pas être présentée au client comme une confirmation de droit d'entrée.

### 8.2 Immobilisation temporaire d'un créneau non payé

Lorsqu'une demande non payée donne lieu à l'immobilisation temporaire d'un créneau, M02 doit :

1. associer l'immobilisation à la demande et à la réservation concernées ;
2. conserver le prix calculé et sa référence tarifaire pendant la période d'immobilisation ;
3. rendre le créneau indisponible pour une affectation concurrente pendant la durée effective de l'immobilisation ;
4. suivre l'échéance applicable ;
5. vérifier le résultat réel du paiement auprès de M03 avant de libérer le créneau ;
6. appliquer la règle d'expiration définie lorsque le paiement n'est pas confirmé dans les conditions requises ;
7. tracer la libération du créneau et le résultat de la demande.

**Règles établies :** l'immobilisation ne vaut ni paiement ni autorisation d'accès ; le prix calculé est conservé pendant sa durée ; après expiration et libération, une nouvelle demande doit être réévaluée selon la disponibilité et le tarif alors applicable.

**À décider :** durée, paramètres et limites de l'immobilisation ; interaction précise entre l'échéance d'immobilisation et un paiement électronique dont le résultat reste incertain au même moment.

### 8.3 Confirmation après paiement

Lorsque M03 transmet une confirmation effective du paiement intégral, M02 doit :

1. vérifier que la confirmation se rapporte à la réservation et à la demande concernées ;
2. vérifier que la réservation n'a pas été annulée ou expirée selon les règles applicables ;
3. mettre à jour l'état de paiement de la réservation à partir de la confirmation de M03, sans recalculer ni réécrire le registre financier ;
4. enregistrer la confirmation comme événement lié à la réservation ;
5. faire passer la réservation à l'état métier correspondant à une réservation payée/confirmée ;
6. recueillir le choix du client entre le code personnel et le QR Code comme moyen d'accès, conformément à DMB-25 ;
7. transmettre à M04 la réservation, la capsule, la période autorisée et le moyen choisi afin que M04 crée l'autorisation correspondante ;
8. rendre consultable le résultat dans l'espace temporaire du client et les interfaces autorisées.

Le code personnel et le QR Code choisis correspondent à la même autorisation. M02 ne crée pas deux droits distincts et ne génère pas lui-même les moyens d'accès : cette responsabilité relève de M04 et de l'intégration locale assurée par M10.

Un paiement partiel, en attente, échoué ou non vérifiable ne satisfait pas la précondition de paiement intégral confirmé. M02 ne doit alors pas demander à M04 de délivrer une autorisation.

### 8.4 Paiement en attente, échec ou résultat incertain

M02 doit distinguer les informations de paiement qui lui sont communiquées par M03 :

- paiement confirmé ;
- paiement en attente de confirmation ;
- paiement échoué ou refusé ;
- paiement annulé ;
- résultat incertain nécessitant une vérification.

M02 ne décide pas du résultat financier. Il adapte le cycle de la réservation à l'état confirmé par M03, conserve les références utiles et informe M09 des événements qui nécessitent une notification.

En cas de résultat incertain, M02 ne doit ni considérer le paiement comme réussi, ni déclencher une autorisation, ni provoquer une nouvelle tentative de paiement sans que M03 ait effectué les vérifications requises.

### 8.5 Expiration et libération d'une réservation non payée

À l'échéance de l'immobilisation, si le paiement n'est pas confirmé et que la règle de libération est applicable, M02 doit :

1. vérifier le statut réel de la transaction auprès de M03 ;
2. vérifier que la réservation n'a pas été confirmée entre-temps ;
3. appliquer la règle d'expiration configurée ;
4. libérer l'immobilisation et retirer la réservation des conflits de disponibilité ;
5. enregistrer l'expiration et son horodatage ;
6. permettre une nouvelle recherche qui recalculera disponibilité et tarif.

Une retransmission tardive ou répétée d'une notification de paiement ne doit pas conduire à confirmer deux fois la réservation ni à créer deux affectations. Le cas où le résultat du paiement reste incertain à l'échéance doit être traité selon une règle à décider et non par une supposition.

### 8.6 Annulation, abandon et force majeure

M02 doit enregistrer la demande d'annulation, d'abandon ou de traitement pour force majeure en conservant le motif, les références de réservation/session et les étapes d'examen.

Les règles établies sont les suivantes :

- un départ ou abandon volontaire ne donne pas automatiquement droit à un remboursement ;
- une force majeure reconnue permet au client de choisir entre le report et le remboursement intégral ;
- toute demande de remboursement est soumise à l'examen et à la validation préalable du chef de station ;
- M03 demeure propriétaire de l'exécution financière et de son historique.

M02 doit donc transmettre à M03 la décision commerciale applicable et les références nécessaires, puis enregistrer le résultat du traitement dans le dossier de réservation.

La définition détaillée des cas de force majeure, des justificatifs admissibles et de la procédure de reconnaissance reste à formaliser. M02 ne doit pas inventer ces critères.

## 9. Gestion du cycle de vie des sessions

### 9.1 Distinction réservation, paiement, autorisation et session

M02 doit conserver quatre dimensions distinctes :

1. **Réservation :** engagement de réservation d'une capsule pour une période donnée.
2. **Paiement :** situation financière fournie par M03.
3. **Autorisation d'accès :** droit logique géré par M04.
4. **Session :** occupation effective de la capsule, suivie par M02.

Le changement de l'une de ces dimensions ne doit pas provoquer automatiquement un changement non justifié des autres.

### 9.2 Début effectif d'une session

Le début d'une session doit être enregistré lorsqu'un événement fiable permet d'établir que l'utilisation de la capsule a effectivement commencé.

Comportement proposé :

1. M04 confirme l'état de l'autorisation nécessaire à l'accès ;
2. un événement issu de la borne ou du dispositif local, transmis par M10, signale l'événement d'accès ou d'utilisation pertinent ;
3. M02 vérifie que l'événement correspond à une réservation ou opération admissible et à la capsule attribuée ;
4. M02 crée ou fait évoluer la session en conservant l'heure effective et la source de l'événement ;
5. M02 rend la session consultable et informe les modules concernés.

La seule réservation, le paiement ou l'émission d'une autorisation ne suffit pas à établir le début effectif d'occupation.

**À décider :** quel événement physique ou logiciel constitue la preuve de début effectif d'occupation, selon les capacités des équipements retenus. L'événement précis ne peut pas être inventé avant la qualification des interfaces disponibles.

### 9.3 Suivi d'une session en cours

M02 doit permettre de retrouver :

- la réservation et la demande d'origine ;
- la station et la capsule occupée ;
- l'heure effective de début ;
- la période autorisée et sa version de référence ;
- l'état de l'autorisation géré par M04 ;
- les prolongations et transferts éventuels ;
- les événements d'accès et d'utilisation qui lui sont associés ;
- l'état de fin de session et l'heure de libération effective lorsqu'elle est connue.

M02 doit éviter de confondre l'heure de fin théorique de la réservation et la libération physique effective de la capsule.

### 9.4 Sortie temporaire et retour

Conformément à DMB-26, le moyen d'accès demeure réutilisable pendant la période de validité de la session. Une sortie temporaire n'entraîne donc pas, à elle seule, la clôture de la session.

M02 conserve la session en cours tant que sa fin effective n'est pas établie selon les règles retenues. M04 demeure propriétaire de l'autorisation et M10 assure la remontée des événements locaux.

### 9.5 Expiration de la durée autorisée sans prolongation

À l'expiration de la durée autorisée, en l'absence de prolongation confirmée, M02 doit :

1. détecter l'échéance de la période autorisée ;
2. vérifier qu'aucune prolongation n'a été confirmée ;
3. déclencher la procédure de fin d'occupation définie ;
4. produire les événements nécessaires à M09 pour informer les acteurs concernés ;
5. ne pas créer de prolongation tacite ni de facturation supplémentaire automatique ;
6. conserver la session jusqu'à ce que la libération effective soit établie ;
7. déclencher le processus métier post-occupation auprès de M05 après la fin effective de l'occupation.

L'expiration déclenche une procédure ; elle ne prouve pas que le client a quitté la capsule et ne rend pas immédiatement la capsule disponible.

### 9.6 Fin effective de session

Lorsque la libération effective de la capsule est confirmée par une source reconnue, M02 doit :

1. vérifier que l'événement concerne la session et la capsule attendues ;
2. enregistrer l'heure effective de fin et l'origine de la confirmation ;
3. clôturer la session sans modifier rétroactivement les périodes antérieures ;
4. transmettre à M04 l'information nécessaire à la désactivation de l'autorisation à la fin effective de la session ;
5. transmettre à M05 l'événement de fin effective afin de déclencher le processus de nettoyage et de vérification ;
6. alimenter les événements de suivi et de notification nécessaires auprès de M09.

M02 ne marque pas à lui seul la capsule comme techniquement disponible ou commercialement disponible. La capsule reste indisponible commercialement jusqu'à la fin du processus obligatoire de nettoyage et de vérification confirmé par M05.

**À décider :** événement et source qui prouvent la libération physique effective ; traitement des cas où le dispositif local ne peut pas confirmer cette libération.

### 9.7 Recherche d'une réservation en cas de perte du moyen d'accès

Cette opération concerne la recherche et la vérification du contexte de réservation. M02 ne prend pas en charge la génération ou la révocation du moyen d'accès, qui relève de M04.

Lorsqu'un client déclare avoir perdu son code personnel ou son QR Code, le comportement proposé est le suivant :

1. un opérateur habilité ouvre une opération de récupération rattachée à la demande ou à la réservation recherchée ;
2. M02 enregistre l'identité professionnelle de l'opérateur et les informations opérationnelles communiquées par le client, notamment la station, la date et l'heure, la durée, la capsule attribuée et les autres éléments pertinents disponibles ;
3. M02 recherche les réservations et événements correspondants ;
4. le système permet de comparer les informations déclarées avec celles qui sont enregistrées, y compris l'historique d'une éventuelle assistance antérieure ;
5. si la vérification est jugée suffisamment concluante selon la procédure qui reste à définir, M02 demande à M04 de désactiver l'ancien moyen et de préparer un nouveau moyen choisi ou attribué selon les règles applicables ;
6. M02 conserve la trace de la recherche, des éléments contrôlés, de l'opérateur, de la décision et de la référence de l'opération de remplacement.

La référence de réservation ou la référence d'espace temporaire peut aider à retrouver le dossier, mais ne constitue pas, à elle seule, une preuve suffisante pour réémettre un moyen d'accès. Aucune identité civile du client ni code de récupération indépendant ne doit être exigé, conformément à DMB-27.

**À décider :** critères de vérification suffisamment robustes, liste définitive des éléments opérationnels examinés, responsable de la décision finale et modalités de confirmation avant réémission. Tant que ces critères ne sont pas définis, M02 peut rechercher et présenter le dossier, mais ne doit pas déclencher la réémission.

## 10. Gestion des prolongations et des transferts

### 10.1 Principes communs

Toute demande de prolongation commence par une recherche de disponibilité pour la période supplémentaire exacte demandée. Aucune prolongation ou transfert n'est confirmé avant :

- vérification de disponibilité ;
- présentation de la proposition au client ;
- acceptation du client ;
- confirmation du paiement requis par M03.

Le tarif de référence d'une réservation payée demeure applicable aux prolongations et transferts liés à cette réservation, conformément à DMB-14 et FR-FIN-005. M03 conserve la responsabilité du calcul financier.

### 10.2 Prolongation dans la capsule actuelle

Lorsque la capsule actuelle est disponible pour toute la période supplémentaire demandée, M02 doit :

1. recevoir la demande de prolongation et l'associer à la session active ;
2. vérifier la période supplémentaire complète auprès du calcul de disponibilité ;
3. demander à M03 le montant à payer, selon la référence tarifaire de la réservation initiale payée ;
4. présenter les conditions au client et recueillir son acceptation ;
5. demander à M03 le traitement du paiement requis ;
6. attendre la confirmation effective du paiement ;
7. mettre à jour la période autorisée et la session ;
8. demander à M04 l'adaptation correspondante de l'autorisation ;
9. conserver la continuité de l'occupation dans la même capsule ;
10. ne pas déclencher de nettoyage intermédiaire.

Si une étape obligatoire échoue ou reste incertaine, M02 ne doit pas présenter la prolongation comme confirmée.

### 10.3 Recherche d'une capsule alternative

Lorsque la capsule actuelle est réservée ou indisponible pour la période supplémentaire, M02 recherche une autre capsule commercialement disponible pour l'intégralité de cette période.

La recherche applique les mêmes contrôles que ceux décrits à la section 6, notamment les réservations, sessions, immobilisations, états techniques, opérations de nettoyage, maintenances, incidents et connectivité pertinente.

Si aucune capsule alternative ne peut être confirmée disponible, M02 informe le client que le transfert ne peut pas être proposé pour la période demandée. Aucune prolongation dans la capsule actuelle ne doit être confirmée si elle est incompatible avec une réservation ou une indisponibilité connue.

### 10.4 Transfert vers une autre capsule

Lorsque une capsule alternative est disponible, M02 doit :

1. identifier la session et la capsule actuellement occupée ;
2. identifier la capsule alternative et vérifier de nouveau sa disponibilité ;
3. demander à M03 le calcul financier selon la référence tarifaire de la réservation initiale payée ;
4. présenter la proposition de transfert au client ;
5. enregistrer l'acceptation du client ;
6. demander à M03 le traitement du paiement requis et attendre sa confirmation ;
7. coordonner avec M04 les autorisations nécessaires à la transition vers la nouvelle capsule ;
8. coordonner avec M10 la transmission des éléments d'accès nécessaires à la borne locale ;
9. enregistrer le transfert comme une opération distincte et conserver le lien avec la réservation et la session initiales ;
10. enregistrer la libération effective de la première capsule lorsqu'elle est confirmée ;
11. déclencher auprès de M05 le nettoyage de la première capsule après sa libération effective.

Le transfert doit éviter une situation où deux capsules seraient attribuées de manière incohérente à une même session ou où une autorisation devenue invalide resterait utilisable.

**À décider :** séquence exacte d'activation de la nouvelle autorisation et de révocation de l'ancienne, instant de bascule de la session, comportement si le client n'achève pas le déplacement, et preuve de libération de la première capsule. Ces éléments dépendent des capacités des équipements et du contrat d'interface avec M04/M10.

### 10.5 Échec ou interruption d'une prolongation ou d'un transfert

M02 doit conserver la demande, les étapes exécutées, les confirmations reçues et l'étape où l'opération a échoué ou été interrompue.

Un résultat financier incertain est vérifié auprès de M03 avant toute nouvelle tentative. Une autorisation ou modification d'accès incertaine est vérifiée auprès de M04/M10 avant de répéter l'opération. Une retransmission technique ne doit pas créer une seconde prolongation ou un second transfert.

Les règles commerciales de remboursement ou de régularisation d'un transfert interrompu restent soumises aux décisions métier et au traitement de M03 ; M02 ne les invente pas.

## 11. Références anonymes et espace temporaire client

### 11.1 Génération et rattachement

M02 doit disposer d'un mécanisme logique permettant de rattacher à une demande les références opérationnelles nécessaires au client. La référence permettant d'accéder à l'espace temporaire anonyme est générée par RAHTI et reliée à la réservation concernée.

### 11.2 Consultation de l'espace temporaire

M02 fournit les informations relatives à la demande, à la réservation et à la session qui peuvent être présentées au client. M09 prend en charge la génération et la transmission des notifications correspondantes.

La consultation ne doit pas nécessiter de compte client nominatif ni de coordonnées personnelles obligatoires.

### 11.3 Séparation des références

La référence d'espace client :

- identifie un contexte de consultation temporaire ;
- ne constitue pas un moyen d'accès à la capsule ;
- ne remplace pas le code personnel ou le QR Code d'accès ;
- ne doit pas être confondue avec le QR Code de paiement ;
- ne suffit pas, à elle seule, à réémettre un moyen d'accès physique perdu.

### 11.4 Protection et durée de validité

La référence doit être protégée contre l'accès non autorisé aux informations d'une autre demande. Sa durée de validité, ses règles de renouvellement ou de révocation et les mécanismes techniques de protection restent à spécifier avant réalisation.

## 12. Fonctionnement dégradé et demandes locales

### 12.1 Répartition central/local

M02 est le propriétaire central du cycle métier des demandes, réservations et sessions. Il ne transforme pas la plateforme centrale en point d'exécution obligatoire pour les opérations locales que DOC-01, DOC-02 et DOC-03 autorisent explicitement pendant une coupure.

Lorsqu'une station perd sa communication avec la plateforme centrale :

- la plateforme centrale conserve la station dans son référentiel ;
- elle la considère temporairement injoignable pour les réservations distantes ;
- elle n'attribue aucune nouvelle réservation distante à cette station ;
- les réservations centrales confirmées avant la coupure restent prises en compte localement ;
- la borne peut traiter les nouvelles demandes sur place dans les limites des règles métier préconfigurées et des ressources locales effectivement disponibles ;
- les événements locaux sont conservés jusqu'à leur intégration confirmée par la plateforme centrale.

### 12.2 Responsabilité de M02 pendant le mode connecté

En fonctionnement connecté, M02 prend en charge les réservations centrales et les sessions à partir des informations et événements transmis par M10. Il consomme les états techniques fournis par M05 et les informations de station fournies par M10.

### 12.3 Responsabilité locale pendant une coupure

Pendant une coupure, les traitements locaux autorisés sont réalisés par la borne locale selon les règles et paramètres préalablement transmis par la plateforme centrale. La borne peut consulter les disponibilités locales, enregistrer la demande, affecter une capsule et conserver les événements associés dans les conditions validées.

M02 ne doit pas prétendre avoir exécuté centralement une opération qu'il n'a pas reçue. Après reconnexion, il doit traiter les événements intégrés par M10 conformément aux règles de réconciliation.

### 12.4 Synchronisation et réconciliation après reconnexion

À la reconnexion, M10 prend en charge le transport des événements locaux et de l'état local complet. M02 doit ensuite :

1. recevoir les événements intégrés et identifiés par M10 ;
2. vérifier leur rattachement aux stations, demandes, réservations, capsules et sessions concernés ;
3. reconnaître les événements déjà intégrés afin de ne pas créer de doublons ;
4. rapprocher les demandes et affectations locales avec les réservations centrales confirmées avant la coupure ;
5. identifier les incohérences et les situations qui exigent un traitement contrôlé ;
6. mettre à jour le cycle métier des réservations et sessions uniquement après vérification des règles applicables ;
7. conserver la trace des décisions et du résultat de réconciliation.

M02 ne doit pas écraser silencieusement une réservation centrale ou locale ni résoudre arbitrairement un conflit. Les cas de conflit qui ne sont pas couverts par les règles déjà validées doivent être signalés et maintenus dans un état explicite jusqu'à décision.

La station ne redevient éligible aux réservations distantes qu'après confirmation de la synchronisation et de la réconciliation prévues par les exigences de continuité.

### 12.5 Incidents touchant une capsule particulière

La perte de communication entre la borne et une capsule suspend les nouvelles affectations à cette capsule particulière, sans indisponibiliser automatiquement les autres capsules de la station.

La perte de communication avec le dispositif de contrôle d'accès suspend les nouvelles autorisations concernant la capsule touchée. M02 doit tenir compte de ces restrictions dans la recherche de disponibilité ; M05/M10 fournissent les états et événements utiles, tandis que M04 demeure propriétaire de l'autorisation.

## 13. Interactions de M02 avec les autres modules

| Module | Informations reçues par M02 | Informations ou demandes transmises par M02 |
|---|---|---|
| M01 — Réseau et équipements | Références de stations, capsules et rattachements ; éléments d'identification du parc. | Demandes de consultation des références nécessaires aux demandes, réservations et sessions. |
| M03 — Commercial et financier | Tarif applicable, version tarifaire, montant dû, état du paiement, confirmation du paiement intégral, résultat d'un remboursement. | Demandes de calcul tarifaire, ouverture/suivi d'un paiement, informations de réservation ou de session nécessaires au suivi financier, décision commerciale validée à appliquer. |
| M04 — Autorisations et accès | État de création, validité, modification, révocation ou désactivation d'une autorisation. | Demande d'autorisation après confirmation intégrale du paiement ; adaptation de l'autorisation lors d'une prolongation ou d'un transfert ; information de fin effective de session. |
| M05 — Exploitation technique | État technique, indisponibilités, incidents, périodes de nettoyage et maintenance, confirmation de fin des opérations obligatoires. | Événements de fin effective d'occupation et demandes de déclenchement du processus post-occupation ; informations de contexte de session. |
| M08 — Administration et gouvernance | Résultat du contrôle des permissions et périmètres d'accès des utilisateurs professionnels. | Demandes de vérification des droits pour les opérations réalisées par un opérateur ou un responsable. |
| M09 — Supervision, audit et alertes | Références d'événements ou résultats de notification si un accusé est prévu. | Événements métier à notifier, informations de réservation/session à afficher ou signaler, changements significatifs et situations nécessitant une alerte. |
| M10 — Intégration et communications | État de connectivité des stations ; événements locaux intégrés ; résultats d'échanges avec les bornes. | Informations métier à transmettre aux bornes via M10 ; demandes d'intégration et de suivi des événements de session ou d'accès. |

Les informations réellement échangées, leur format, leur fréquence, leur mécanisme de confirmation et les contrats techniques seront précisés dans des décisions d'interface spécialisées. Le présent document ne définit pas d'API ni de protocole.

## 14. Contrôles transversaux applicables à M02

### 14.1 Cohérence et concurrence

M02 doit empêcher les réservations, immobilisations, prolongations ou transferts incompatibles portant sur une même capsule et une même période. Le contrôle de disponibilité doit être refait au moment où l'affectation est enregistrée, et non seulement lors de la première recherche.

Les opérations concurrentes ne doivent pas conduire à deux réservations confirmées incompatibles, à deux sessions contradictoires ou à une réservation qui serait confirmée sur une capsule déjà indisponible.

### 14.2 Répétition et reprise de traitement

Les demandes et événements peuvent être retransmis après une interruption de communication. M02 doit reconnaître les répétitions d'un même traitement et éviter la création d'une seconde demande, réservation, prolongation, transfert ou session du seul fait d'une retransmission.

Deux demandes distinctes ne doivent toutefois pas être considérées comme identiques au seul motif qu'elles présentent des informations similaires.

### 14.3 Sécurité et habilitations

Les opérations effectuées par un opérateur ou un responsable doivent être contrôlées selon les permissions gérées par M08. L'accès aux informations client doit être limité aux personnes et fonctions autorisées. Les actions d'assistance restent attribuées à l'employé qui les a effectuées.

### 14.4 Confidentialité et minimisation

M02 ne doit pas exiger ni collecter les données d'identification civile du client exclues par les documents validés. Les références anonymes ne doivent pas donner accès à des informations autres que celles correspondant au contexte opérationnel légitime.

### 14.5 Traçabilité

M02 doit produire les événements métier nécessaires pour retracer :

- création et évolution d'une demande ;
- création, immobilisation, confirmation, expiration ou annulation d'une réservation ;
- consentement et actions réalisées dans un parcours assisté ;
- prolongation ou transfert demandé, accepté, refusé, confirmé ou interrompu ;
- début et fin effective d'une session ;
- événement de sortie temporaire lorsque disponible ;
- traitement d'une situation de force majeure ;
- synchronisation ou réconciliation d'une opération locale.

La centralisation et la consultation des journaux relèvent de M09. M02 demeure responsable de produire des événements métier suffisamment identifiables pour permettre cette traçabilité.

### 14.6 Dégradation maîtrisée

Lorsqu'une information nécessaire à une décision de disponibilité, de réservation, de prolongation ou de transfert est indisponible ou incertaine, M02 ne doit pas présenter l'opération comme disponible, acceptée ou confirmée. Il doit appliquer le comportement permis par les règles métier : refus, suspension ou attente, selon le cas.

Les indisponibilités doivent rester circonscrites aux stations, capsules et opérations concernées lorsque les autres ressources demeurent vérifiables et utilisables.

## 15. Scénarios d'erreur et comportements attendus

| Situation | Comportement attendu de M02 | Collaboration nécessaire |
|---|---|---|
| Station inconnue ou non référencée | Refuser la demande et conserver une trace du motif. | M01 ; M08 selon l'origine de l'opération. |
| Capsule inconnue ou non rattachée à la station | Ne pas créer d'affectation ; signaler l'incohérence. | M01, M10 si l'origine est un événement local. |
| Aucune capsule disponible pour toute la période | Ne pas créer de réservation sur une capsule incompatible ; présenter l'absence de disponibilité. | M01, M05, M10. |
| État technique ou période d'indisponibilité impossible à vérifier | Ne pas déclarer la capsule disponible ; suspendre ou refuser l'affectation selon le contexte. | M05 et M10. |
| Station distante déconnectée | Exclure la station des nouvelles réservations à distance. | M10. |
| Capsule isolée de la borne | Suspendre les nouvelles affectations à cette capsule seulement. | M05 et M10. |
| Deux demandes concurrentes pour la même période | N'enregistrer qu'une affectation compatible ; retourner un résultat de conflit à l'autre demande. | M02, contrôles de cohérence. |
| Paiement en attente ou résultat incertain | Ne pas considérer la réservation comme payée et ne pas solliciter d'autorisation d'accès. | M03, M04. |
| Paiement confirmé après un événement d'expiration | Ne pas confirmer automatiquement ; appliquer une règle de résolution à définir après vérification de l'état financier et de la réservation. | M03, M04 si autorisation demandée. |
| Consentement requis absent dans le parcours assisté | Ne pas exécuter l'opération assistée concernée. | M08 pour l'identité et les droits de l'opérateur. |
| Référence client inconnue, expirée ou non valide | Refuser l'accès à l'espace temporaire et ne révéler aucune donnée d'une autre demande. | M08 pour l'accès professionnel si assistance. |
| Événement de début de session non fiable ou non corrélé | Ne pas créer une session effective sur la seule base d'une réservation ou autorisation ; mettre l'événement en vérification. | M04, M10, éventuellement M05. |
| Fin d'occupation non confirmée | Ne pas clôturer la session comme libérée et ne pas déclencher une disponibilité commerciale. | M05, M10, M04. |
| Prolongation sans disponibilité confirmée | Ne pas confirmer la prolongation dans la capsule actuelle. | M03, M04, M05. |
| Transfert interrompu ou résultat d'accès incertain | Conserver l'état intermédiaire ; vérifier les états financiers et d'accès avant reprise. | M03, M04, M10. |
| Événement local déjà intégré | Ne pas créer une seconde opération métier ; conserver la trace de la répétition si nécessaire. | M10. |
| Conflit à la réconciliation locale/centrale non couvert par une règle | Signaler et maintenir une situation explicitement non résolue ; ne pas écraser silencieusement un état. | M10, M03/M04/M05 selon le conflit. |

## 16. Critères de vérification de M02

La spécification de M02 devra pouvoir être vérifiée au moyen de scénarios couvrant au minimum les éléments suivants :

1. Une réservation distante et une demande sur place sont initiées et suivies séparément.
2. Une demande sur place distingue le parcours assisté du parcours autonome.
3. Les opérations d'un opérateur sont attribuées à son propre compte et le client demeure le payeur.
4. Le consentement requis est enregistré avant l'opération assistée correspondante.
5. Une réservation peut exister avant paiement sans générer une autorisation d'accès.
6. Une disponibilité est calculée pour toute la période demandée, à partir des réservations, sessions et indisponibilités connues.
7. Une capsule techniquement opérationnelle mais déjà réservée, occupée, en nettoyage, en maintenance ou affectée par un incident n'est pas proposée pour une période incompatible.
8. Une immobilisation empêche une affectation concurrente pendant sa durée ; son expiration applique la règle configurée.
9. Le prix reste stable pendant la période d'immobilisation et le tarif d'une réservation payée reste figé selon la référence tarifaire correspondante.
10. Un paiement non confirmé ou incertain ne produit aucune autorisation d'accès.
11. Après confirmation du paiement intégral, le client peut choisir le code personnel ou le QR Code ; les deux moyens correspondent à une même autorisation.
12. Les états de réservation, paiement, autorisation et session restent distincts et consultables.
13. Une sortie temporaire suivie d'un retour pendant la validité de l'autorisation ne clôture pas automatiquement la session.
14. Une prolongation dans la capsule actuelle n'est confirmée qu'après contrôle de disponibilité, acceptation du client et confirmation du paiement requis.
15. Un transfert vers une autre capsule est proposé uniquement après vérification de sa disponibilité et confirmé après acceptation et paiement requis.
16. L'expiration sans prolongation ne crée ni prolongation tacite ni facturation supplémentaire automatique.
17. Le nettoyage est déclenché après la fin effective de l'occupation et la capsule reste indisponible commercialement jusqu'à l'achèvement conforme des opérations requises.
18. Une demande de force majeure est distinguée d'un abandon volontaire et son traitement conserve le choix du client lorsque la force majeure est reconnue.
19. La recherche d'une réservation après perte d'un moyen d'accès respecte DMB-27, sans demander l'identité civile du client ni traiter la référence d'espace temporaire comme une autorisation d'accès.
20. Le fonctionnement dégradé autorise seulement les nouvelles demandes locales prévues et n'autorise aucune nouvelle réservation distante pour une station déconnectée.
21. La synchronisation ne crée pas de doublon et la réconciliation ne supprime pas silencieusement une réservation ou une session.
22. Les références anonymes permettent la consultation temporaire prévue sans compte client ni coordonnées personnelles obligatoires.

Les jeux de tests, seuils quantitatifs et preuves techniques seront définis après les décisions d'interface et les choix technologiques pertinents.

## 17. Registre des décisions et paramètres restant à préciser

Les points suivants sont volontairement maintenus ouverts. Ils ne doivent pas être considérés comme décidés par la présente version DRAFT.

| Référence | Sujet à préciser | Conséquence pour M02 | Dépendance ou chantier concerné |
|---|---|---|---|
| M02-P01 | Données exactes saisies pour une demande et règles de validation des périodes | Détermine les champs obligatoires et les contrôles d'entrée. | Spécification fonctionnelle du parcours client. |
| M02-P02 | États métier exacts et transitions des demandes et réservations | Détermine les cycles de vie et les transitions autorisées. | Revue de M02 et cohérence avec M03/M04. |
| M02-P03 | Durée, paramètres, renouvellement et expiration de l'immobilisation non payée | Détermine combien de temps un créneau est protégé. | DMB-08 et M03. |
| M02-P04 | Traitement d'un paiement dont le résultat reste incertain au moment de l'expiration | Évite de libérer ou confirmer à tort une réservation. | DMB-08, DMB-24 et M03. |
| M02-P05 | Politique d'annulation et de modification hors cas déjà couverts | Détermine les opérations autorisées sur une réservation confirmée. | Règles métier à compléter si nécessaire. |
| M02-P06 | Définition détaillée de la force majeure, justificatifs et procédure de reconnaissance | Détermine l'examen des cas et les décisions report/remboursement. | DMB-07, DMB-19 et DMB-20. |
| M02-P07 | Source et événement qui établissent le début effectif d'une session | Détermine le déclenchement fiable de la session. | Interfaces borne/capsule, M04 et M10. |
| M02-P08 | Source et événement qui établissent la libération effective de la capsule | Détermine la fin de session et le déclenchement du nettoyage. | DOC-02 DMB-10/DMB-12 ; M05 et M10. |
| M02-P09 | Traitement des retards à l'arrivée, arrivées anticipées et absences du client | Détermine l'effet sur la réservation et les périodes bloquées. | Règles métier complémentaires. |
| M02-P10 | Convention temporelle, fuseau de référence et limites exactes des périodes | Détermine le calcul des chevauchements et échéances. | Architecture et exigences temporelles DOC-04. |
| M02-P11 | Données, validité, renouvellement et sécurité de la référence temporaire client | Détermine l'accès à l'espace anonyme. | FR-GOV-007 et sécurité. |
| M02-P12 | Critères et procédure de vérification avant réémission d'un moyen d'accès perdu | Détermine les éléments opérationnels examinés et la décision autorisant M04 à remplacer le moyen. | DMB-27, M04 et M08. |
| M02-P13 | Séquence exacte du transfert, bascule de session et révocation des moyens d'accès | Détermine la transition sans double autorisation incohérente. | DMB-11, M03, M04 et M10. |
| M02-P14 | Contrat métier de calcul de disponibilité et fraîcheur des informations M05/M10 | Détermine les conditions dans lesquelles un résultat peut être confirmé. | M05, M10 et exigences de disponibilité. |
| M02-P15 | Règles de résolution des conflits à la réconciliation après déconnexion | Détermine le traitement des demandes locales face aux réservations centrales antérieures. | DMB-47 à DMB-49, M10. |
| M02-P16 | Règles d'identification des requêtes et événements pour la détection des répétitions | Détermine la protection contre les doublons sans fusionner des demandes distinctes. | NFR-REL-002 et M10. |
| M02-P17 | Politique de conservation des demandes, références et historiques clients anonymes | Détermine les données conservées et leurs durées. | DMB-42, FR-GOV-008 et conformité. |
| M02-P18 | Informations opérationnelles affichées au client dans l'espace temporaire | Détermine le contenu consultable sans divulgation excessive. | FR-GOV-007, M09 et confidentialité. |

La présence d'un point dans ce registre ne bloque pas nécessairement toute conception de M02. Elle bloque en revanche la réalisation définitive de l'opération concernée lorsque son comportement dépend de ce choix.

## 18. Limites de la présente spécification

La présente spécification définit le comportement logique attendu de M02. Elle ne décide pas :

- des écrans, parcours graphiques ou technologies d'interface client et opérateur ;
- des langages, frameworks, bibliothèques ou solutions de stockage ;
- du modèle physique des données et des mécanismes transactionnels concrets ;
- des API, protocoles, formats de messages ou contrats techniques avec M03, M04, M05, M09, M10, les bornes et les équipements ;
- de la technologie de génération, de stockage ou de protection des références anonymes ;
- des caractéristiques des équipements permettant de constater l'accès, le début d'occupation et la libération effective ;
- des paramètres quantitatifs de performance, de capacité ou de rétention encore ouverts ;
- des règles métier non encore définies, notamment les paramètres d'immobilisation et la définition détaillée de la force majeure.

Ces sujets devront être traités dans les décisions et spécifications spécialisées correspondantes. Les choix techniques devront respecter le comportement fonctionnel validé et les exigences transversales de DOC-04.

## 19. Points de revue proposés

La revue de M02 devra notamment vérifier :

1. la séparation entre demande, réservation, paiement, autorisation et session ;
2. la responsabilité exacte de M02 dans le calcul de disponibilité commerciale ;
3. la cohérence de la séquence de création d'une réservation et de son paiement ;
4. la distinction entre les parcours distant, assisté et autonome ;
5. l'adéquation du traitement anonyme aux décisions métier ;
6. la cohérence des opérations de prolongation et de transfert ;
7. la preuve du début et de la fin effective d'une session ;
8. les frontières avec M03, M04, M05, M09 et M10 ;
9. le fonctionnement dégradé et la réconciliation après reconnexion ;
10. l'absence de règle ou de paramètre arbitrairement ajouté.

Chaque point devra recevoir une conclusion de revue : accepté, correction requise ou décision explicitement maintenue à spécifier.

## 20. Matrice de traçabilité de M02

| Référence documentaire | Objet couvert | Sections de la présente spécification | Traitement dans M02 |
|---|---|---|---|
| DOC-00 §§ 5.1, 6.3 et 7.1 | Client, réservations et rôle du système central | §§ 3, 5, 7 à 11 | Responsabilité centrale détaillée. |
| DOC-01 §§ 5.3 et 5.4 | Client, réservations et sessions | §§ 3, 5, 7 à 11 | Exécution logique détaillée. |
| DOC-01 §§ 5.6, 7.1 et 7.4 | Autorisation d'accès et partage central/local | §§ 3, 8, 9, 12 et 13 | Frontières et séquences d'interaction. |
| DOC-02 DMB-01 à DMB-05 | Origine des demandes, parcours, opérateur, consentement et payeur | §§ 7.1 à 7.5 | Règles de parcours et traçabilité. |
| DOC-02 DMB-06 et DMB-08 | Réservation avant paiement et immobilisation temporaire | §§ 5.3, 5.4 et 8 | Distinction réservation/paiement/accès et gestion d'expiration. |
| DOC-02 DMB-07, DMB-19 et DMB-20 | Force majeure, report/remboursement et validation préalable | § 8.6 | Dossier métier M02 ; exécution financière par M03. |
| DOC-02 DMB-09 à DMB-12 | Disponibilité, nettoyage, prolongation, transfert et expiration | §§ 6, 9 et 10 | Calcul de disponibilité et cycle session. |
| DOC-02 DMB-13 à DMB-16 | Formules, stabilité et versionnement des tarifs | §§ 8, 10 et 13 | Dépendance à M03 ; M02 conserve les références tarifaires nécessaires au contexte de réservation. |
| DOC-02 DMB-25 à DMB-27 | Choix, validité et récupération du moyen d'accès | §§ 5.6, 9, 10 et 13 | Coordination avec M04 ; la référence client ne remplace pas un moyen d'accès. |
| DOC-02 DMB-41 et DMB-42 | Communication anonyme et minimisation des données | §§ 5.2, 5.6 et 11 | Références opérationnelles sans compte nominatif obligatoire. |
| DOC-02 DMB-43 à DMB-49 | Fonctionnement dégradé, demandes locales, disponibilité distante et réconciliation | § 12 | Frontière central/local et intégration des opérations locales. |
| DOC-02 DMB-50 et DMB-51 | Perte de communication avec capsule ou dispositif de contrôle d'accès | §§ 6.1, 12.5 et 15 | Exclusion des capsules concernées des nouvelles affectations. |
| DOC-03 FR-CLI-001 à FR-CLI-012 | Parcours client, disponibilité et cycle de réservation | §§ 6 à 9 | Traitement principal par M02. |
| DOC-03 FR-FIN-005 et FR-FIN-009 à FR-FIN-011 | Tarif gelé et confirmation du paiement avant autorisation | §§ 8 et 10 | Contrôle de préconditions ; responsabilité financière chez M03. |
| DOC-03 FR-ACC-001 à FR-ACC-005 | Moyen d'accès, validité et récupération | §§ 9, 10 et 13 | Coordination ; responsabilité de l'autorisation chez M04. |
| DOC-03 FR-OPS-009 à FR-OPS-012 | Prolongation, transfert et expiration | §§ 9 et 10 | Traitement de la session par M02. |
| DOC-03 FR-GOV-007 et FR-GOV-008 | Espace temporaire anonyme et minimisation | § 11 | Références et données client gérées par M02 ; notifications par M09. |
| DOC-03 FR-RES-001 à FR-RES-010 | Connectivité, demandes locales, synchronisation et défaillances | § 12 | Responsabilité métier M02 et dépendance à M10/M05/M04. |
| DOC-04 NFR-PERF-001 et NFR-PERF-002 | Performance, concurrence et événements simultanés | §§ 6, 8, 10 et 14 | Recherche et affectation cohérentes, sans double attribution. |
| DOC-04 NFR-AVL-001 à NFR-AVL-004 | Disponibilité, continuité locale et dégradation maîtrisée | §§ 6, 12 et 15 | Ne pas confirmer une opération dont les conditions ne sont pas vérifiables. |
| DOC-04 NFR-REL-001 et NFR-REL-002 | Intégrité, reprises et prévention des doublons | §§ 8, 10, 12 et 14 | Cohérence des réservations, sessions, reprises et événements. |
| DOC-04 NFR-SEC-001 à NFR-SEC-006 et NFR-PRIV-001 à NFR-PRIV-004 | Sécurité et confidentialité | §§ 5, 7, 11 et 14 | Contrôle des accès, minimisation et protection des références. |
| DOC-04 NFR-SCAL-001, NFR-SCAL-002, NFR-INT-001 et NFR-INT-002 | Évolutivité et intégration de dépendances | §§ 6, 12, 13 et 18 | Évolution multi-stations et traitement des dépendances sans imposer de technologie. |
| DOC-04 NFR-MAINT-001 à NFR-MAINT-003 | Modularité, diagnostic et configuration contrôlée | §§ 3, 13, 14 et 18 | Frontières explicites et responsabilités maîtrisées. |

La matrice indique les exigences prises en compte par M02. Lorsqu'une exigence relève principalement d'un autre module, la présente spécification décrit uniquement l'interaction nécessaire et ne transfère pas à M02 la propriété de cette fonction.

## 21. Historique et statut du document

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M02, à examiner et compléter en revue. | DRAFT — À REVUE |

**Statut du document : DRAFT — À REVUE.**

**Fin du document — `DEC_IMP_002_M02.md`**
