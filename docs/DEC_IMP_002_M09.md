# DEC_IMP_002_M09 — Spécification détaillée du module M09

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M09 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M09 Supervision, audit, alertes et rapports |
| Version | 1.0 |
| Statut | VALIDATED |
| Date | 31 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` |
| Module concerné | M09 — Supervision, audit, alertes et rapports |

## 1. Objet

Le présent document approfondit exclusivement M09. Il décrit comment la plateforme centrale collecte les événements à des fins de supervision et de traçabilité, construit les vues de pilotage, génère les alertes et notifications prévues et produit les rapports opérationnels et financiers.

M09 est un module transversal de visibilité et de suivi. Il ne remplace jamais le module propriétaire d'une décision métier : il consomme des événements et données publiés par les modules concernés, les organise, les rend consultables selon les permissions et déclenche les alertes correspondant aux règles approuvées.

M09 assure la supervision centrale et la consolidation des informations. Il ne se substitue pas aux acteurs locaux habilités pour le traitement des alertes nécessitant une intervention sur la station, ni aux modules propriétaires pour les décisions métier et opérationnelles.

## 2. Références et autorité documentaire

| Référence | Sections et exigences utilisées |
|---|---|
| DOC-00 — Vision | §§6.9 à 6.11 : incidents, administration/supervision, rapports et indicateurs ; §7.1 plateforme centrale. |
| DOC-01 — Périmètre v1.1 | §§5.10 et 7.1 : supervision et rapports centraux. |
| DOC-02 — Exigences métier v1.0 | DMB-32 ; DMB-35 à DMB-42 ; DMB-48 ; DMB-52 à DMB-68 ; DMB-80 ; DMB-86 et DMB-87. |
| DOC-03 — Exigences fonctionnelles v1.0 | §7.5 FR-GOV-003 à FR-GOV-006 ; §7.6 FR-RES-001 et FR-RES-002 ; §7.7 FR-SAF-001 à FR-SAF-006 ; §7.8 FR-TASK-001 à FR-TASK-013 ; exigences FR-HR relatives aux alertes et contrôles du personnel. |
| DOC-04 — Exigences non fonctionnelles v1.0 | Exigences transversales de traçabilité, intégrité, sécurité, disponibilité, confidentialité, performance et exploitabilité. |
| DEC_IMP_002 | §4 M02, M05, M06, M07, M09 et M10 ; §§5 à 7 : responsabilité, frontière et échanges. |

## 3. Responsabilité et frontière de M09

**Responsabilité :** fournir une vision consolidée de l'activité RAHTI et assurer le suivi transversal des événements importants au moyen de journaux, alertes, notifications, tableaux de bord et rapports.

### 3.1 Périmètre inclus

- collecte et organisation des événements métier et techniques destinés à l'audit ou la supervision ;
- journal d'audit central organisé et consultable par station ;
- supervision centrale de l'état des stations et de leur connectivité à partir des informations reçues ;
- génération des alertes opérationnelles et centrales à partir des événements définis ;
- génération des notifications destinées aux clients, sans imposer un canal de contact personnel ;
- tableaux de bord automatiquement alimentés et actualisés ;
- rapports consultables sur une période choisie ;
- rapports périodiques quotidiens, hebdomadaires et mensuels ;
- exportation en PDF et Excel ;
- diffusion périodique selon les droits et modalités à définir ;
- suivi transversal des alertes d'urgence et de leur clôture enregistrée par les acteurs habilités ;
- consolidation des événements relatifs aux journées d'exploitation, aux transmissions entre équipes et aux tâches opérationnelles ;
- génération des alertes relatives aux retards de tâches, aux tâches obligatoires non réalisées et aux priorités critiques ou hautes ;
- suivi des événements relatifs aux présences, habilitations et contrôles du personnel lorsque leur supervision ou leur traçabilité est requise.

### 3.2 Éléments exclus

M09 ne prend pas en charge :

- la décision métier et le traitement des réservations, paiements, autorisations, incidents, tâches ou dossiers RH ;
- la résolution technique d'un incident (M05) ;
- la gestion métier des disponibilités et la suspension des réservations à distance pour une station injoignable (M02) ;
- le transport technique des communications et la coordination des synchronisations (M10) ;
- l'authentification et les permissions (M08) ;
- l'exécution physique d'une alerte, le déclenchement matériel d'une évacuation ou l'appel effectif aux services de secours par le personnel ;
- les canaux et protocoles de notification, qui relèvent de l'intégration M10 et des décisions spécialisées.

M09 peut enregistrer et suivre les informations relatives à une escalade vers les services publics de secours. Il ne doit toutefois imposer aucune validation informatique préalable susceptible de retarder l'appel ou une action immédiate de protection.

### 3.3 Frontières importantes

| Domaine | Propriétaire | Rôle de M09 |
|---|---|---|
| Incident équipement | M05 | Affiche le statut, l'historique et les alertes associées ; ne remplace pas M05 pour le registre et le traitement métier des incidents. |
| État technique et opérationnel des capsules | M05 | Consolide et présente les états et événements transmis ; ne décide pas de la remise en service. |
| État de connectivité des stations | M10 pour les échanges techniques et les informations de communication ; M09 pour la supervision centrale ; M02 pour les conséquences sur les réservations distantes | Surveille et présente les états de connectivité, enregistre les pertes et rétablissements dans le journal central et déclenche l'alerte destinée à l'administrateur central. |
| Paiements et recettes | M03 | Utilise les données financières validées pour les tableaux de bord et rapports. |
| Réservation/session | M02 | Utilise les données pour les indicateurs, sans changer leur état. |
| Alertes d'urgence | Personnel habilité de la station pour la vérification, le traitement et la clôture ; M09 pour le suivi central et l'audit ; M10 pour le transport des événements | Assure la visibilité, le suivi central et la traçabilité des alertes transmises, sans remplacer le traitement local ni retarder les secours. |
| Indisponibilité après évacuation | M05 pour l'état opérationnel et les vérifications ; M02 pour la disponibilité commerciale | Suit et présente l'indisponibilité, les vérifications et la décision de remise en service enregistrées par les modules responsables. |
| Permissions de consultation | M08 | Applique les restrictions définies par M08. |
| Transport des messages sortants | M10 | Prépare et route les notifications ; M09 garde la responsabilité de leur contenu et de leur génération métier. |

Pour la connectivité des stations, M09 doit distinguer les états prévus par FR-RES-001 :

- connectée et opérationnelle ;
- déconnectée ;
- reconnectée avec synchronisation en cours ;
- reconnectée avec synchronisation terminée.

La perte de connexion et le rétablissement sont enregistrés dans le journal d'audit central. Lorsqu'une station devient injoignable, M09 génère l'alerte destinée à l'administrateur central.

La suspension des nouvelles réservations à distance relève de M02. M09 ne prend pas cette décision à la place de M02.

Pour les alertes d'urgence, le traitement et la clôture restent sous la responsabilité du personnel habilité de la station concernée. M09 conserve la trace centrale des événements et des opérations transmises, y compris lorsque l'alerte a été traitée localement avant le rétablissement de la communication.

Après une évacuation, la capsule reste indisponible jusqu'à la réalisation et à la validation des vérifications requises. M05 reste propriétaire de l'état opérationnel correspondant et M09 assure le suivi central de l'événement et de ses résultats.

## 4. Organisation interne proposée

| Référence | Sous-domaine | Responsabilité |
|---|---|---|
| M09.1 | Collecte des événements et journal d'audit | Recevoir, contrôler, conserver et rendre consultables les événements sensibles. |
| M09.2 | Moteur de règles d'alerte et notification | Identifier les événements déclencheurs et créer les alertes et notifications attendues. |
| M09.3 | Suivi des alertes | Suivre leur état, leur signalement aux destinataires concernés, les informations de traitement et les clôtures enregistrées par les acteurs compétents. |
| M09.4 | Tableaux de bord | Calculer et présenter les indicateurs automatiquement. |
| M09.5 | Rapports et exports | Produire des rapports sur période et leurs formats autorisés. |
| M09.6 | Diffusion | Organiser les demandes et résultats de diffusion périodique en lien avec M10. |

Cette organisation est une proposition interne. Elle ne constitue pas la validation d'un moteur technique ou d'un produit particulier.

## 5. Concepts fonctionnels

M09 distingue au minimum :

- événement source émis par un module propriétaire ;
- entrée de journal d'audit ;
- alerte opérationnelle ;
- alerte de supervision centrale ;
- notification client ;
- alerte d'urgence ;
- état de traitement d'une alerte ;
- destinataire logique et périmètre de consultation ;
- indicateur et période de calcul ;
- rapport et export ;
- demande de diffusion et résultat de livraison.

L'événement source et sa représentation dans le journal ne doivent pas être confondus. M09 doit conserver la référence à la source, à son module émetteur et à son contexte station lorsqu'ils existent.

Pour les événements d'urgence, M09 doit distinguer l'enregistrement local initial, la transmission vers le central et l'intégration dans le journal central. La transmission centrale ne doit pas remplacer ni interrompre le suivi local obligatoire.

La qualification d'un déclenchement accidentel et la clôture de l'alerte constituent des opérations réalisées par le personnel habilité de la station. M09 conserve les informations et traces correspondantes.

## 6. Collecte et journal d'audit central

### 6.1 Réception d'un événement

1. Un module propriétaire émet un événement métier ou technique qui doit être audité ou supervisé.
2. M09 vérifie la présence des attributs obligatoires définis pour la catégorie d'événement : identifiant, origine, module émetteur, date/heure, station si applicable, type et référence métier.
3. M09 reconnaît les retransmissions d'un même événement selon une référence stable, sans fusionner deux événements métier distincts simplement parce que leur contenu se ressemble.
4. L'événement accepté est inscrit dans le journal central, avec sa provenance.
5. M09 rend l'événement consultable selon les périmètres d'accès.
6. Les données nécessaires au déclenchement d'alertes et au calcul d'indicateurs sont mises à disposition des sous-domaines concernés.

Un événement incomplet ou dont l'origine ne peut pas être vérifiée ne doit pas être présenté comme un fait métier confirmé. Son traitement ou son rejet doit être identifiable.

Lorsqu'un événement est enregistré localement pendant une interruption de communication, il reste conservé au niveau local jusqu'à sa transmission et à la confirmation de son intégration centrale selon les règles de synchronisation. M09 conserve les informations d'origine et de réception afin de préserver la traçabilité.

### 6.2 Intégrité et consultation

Le journal central regroupe les événements de toutes les stations et doit pouvoir être organisé et consulté par station.

Les événements sensibles sont enregistrés automatiquement. Les utilisateurs ordinaires ne peuvent ni modifier ni supprimer les événements enregistrés.

Les corrections nécessaires prennent la forme d'un nouvel événement lié à l'information corrigée, sans effacer la trace initiale.

Les événements relatifs aux incidents, alertes d'urgence, évacuations et interventions doivent conserver leur historique après résolution ou clôture.

Le journal d'audit central de M09 ne remplace pas le registre métier des incidents et leur traitement, qui relèvent des modules propriétaires concernés.

### 6.3 Filtrage et droits

Avant restitution, M09 applique les permissions et périmètres fournis par M08 :

- **Chef de station :** journal de sa station uniquement.
- **Administrateur central :** journaux de l'ensemble du réseau, selon ses permissions.
- **Opérateur et technicien :** événements relevant de leurs opérations et habilitations.

Le filtrage doit s'appliquer aux recherches, détails et exports, pas seulement à l'affichage d'une liste.

Les utilisateurs ordinaires ne peuvent ni modifier ni supprimer les événements enregistrés.

## 7. Génération et suivi des alertes

### 7.1 Déclenchement

DMB-40 et FR-GOV-006 imposent la génération automatique des notifications et alertes à partir des événements métier enregistrés, sans saisie manuelle obligatoire.

Cette génération couvre notamment :

- les événements opérationnels nécessitant une alerte ;
- les pertes de connectivité des stations ;
- les anomalies et incidents ;
- les retards et tâches non réalisées ;
- les tâches obligatoires non réalisées ;
- les tâches critiques et hautement prioritaires ;
- les échéances d'habilitations nécessitant une alerte ;
- les événements de sécurité et d'urgence ;
- les événements de protection du pointage du personnel.

**Séquence proposée :**

1. M09 reçoit un événement validé par son module propriétaire.
2. Il identifie la catégorie d'événement et les règles de notification ou d'alerte actives.
3. Il évalue les conditions de déclenchement et les destinataires logiques.
4. Il crée une alerte ou notification avec identifiant, source, horodatage, catégorie et état initial.
5. Il transmet la demande de distribution à M10 pour le canal approprié lorsqu'un canal externe ou interne doit être utilisé.
6. Il conserve le résultat technique de distribution fourni par M10 sans assimiler une tentative d'envoi à une livraison réussie.

Les canaux exacts demeurent ouverts. Les notifications client doivent respecter DMB-41 et ne pas présumer d'un numéro de téléphone ou d'une adresse électronique.

Pour les tâches, M09 doit notamment prendre en compte les événements et conditions d'alerte définis par DMB-64, DMB-66 et DMB-68, ainsi que FR-TASK-008, FR-TASK-010 et FR-TASK-013.

Le module M06 reste propriétaire du cycle de vie des tâches et de la détection métier des échéances. M09 assure la génération, le suivi et la traçabilité des alertes correspondantes.

### 7.2 Catégories

M09 distingue au minimum :

- **Notifications destinées au client :** informations relatives à sa demande ou réservation et notifications consultables dans son espace temporaire anonyme.
- **Alertes opérationnelles :** alertes destinées au personnel habilité, notamment au chef de station ou aux responsables concernés.
- **Alertes de supervision centrale :** alertes destinées à l'administration centrale.
- **Alertes d'urgence :** événements nécessitant un suivi par le personnel habilité de la station et une visibilité centrale lorsque la communication est disponible.

Les catégories et destinataires précis sont définis à partir des règles métier et fonctionnelles validées.

### 7.3 Cycle de vie d'une alerte

Pour une alerte nécessitant une action humaine, M09 peut suivre son émission, son signalement, sa prise en compte, les informations de traitement, son statut de résolution et sa clôture enregistrée.

M09 ne doit pas prendre la place de l'acteur ou du module responsable du traitement sous-jacent.

La résolution fonctionnelle reste enregistrée par le module responsable du domaine concerné ou par l'acteur habilité lorsque les exigences le prévoient.

Pour les alertes d'urgence, la vérification, le traitement et la clôture sont assurés par un membre du personnel habilité de la station concernée. M09 reçoit et conserve les informations relatives aux opérations réalisées et à leur clôture. Il ne clôture pas lui-même une alerte d'urgence à la place du personnel habilité.

Les alertes ne doivent pas être supprimées ou considérées comme résolues automatiquement du seul fait de leur ancienneté, d'une absence de réponse ou d'un déclenchement déclaré accidentel.

Les priorités, délais d'escalade, accusés de lecture et relances doivent être définis dans les règles ou paramètres correspondants avant implémentation.

## 8. Alertes d'urgence

Les alertes d'urgence issues des capsules doivent être prises en charge localement sans attendre la plateforme centrale. La capsule déclenche l'alerte vers le système local ; celle-ci est transmise au central lorsque la communication est disponible.

Le traitement local doit rester opérationnel pendant une interruption de communication avec la plateforme centrale.

### 8.1 Enregistrement et signalement local

1. Le dispositif physique de la capsule déclenche l'alerte d'urgence sans dépendre d'un smartphone, d'un code personnel ou d'un QR Code.
2. Le système local enregistre immédiatement l'événement et le signale au personnel habilité de la station concernée.
3. Le déclenchement provoque la signalisation lumineuse extérieure prévue afin de permettre au personnel de localiser la capsule concernée. Une signalisation sonore locale peut être prévue de manière optionnelle.
4. L'alerte reste enregistrée localement jusqu'à sa transmission et son intégration centrale confirmée.

M09 ne commande pas directement le dispositif physique de déclenchement ou de signalisation de la capsule. Il reçoit les informations relatives à l'événement par les mécanismes d'intégration prévus.

### 8.2 Vérification, traitement et clôture locale

Toute alerte d'urgence doit faire l'objet d'un suivi obligatoire jusqu'à sa vérification, son traitement et sa clôture par un membre du personnel habilité de la station concernée.

Le système ne doit pas permettre qu'une alerte soit ignorée ou supprimée automatiquement, y compris lorsqu'elle résulte d'un déclenchement accidentel.

Le suivi conserve notamment :

- l'alerte initiale et son identifiant ;
- la station et la capsule concernées ;
- la date et l'heure du déclenchement ;
- les vérifications effectuées ;
- les actions entreprises ;
- l'identité des intervenants ;
- les dates et heures des changements de statut ;
- le résultat du traitement ;
- la clôture effectuée par le personnel habilité.

Le personnel habilité de la station reste responsable de la vérification et du traitement de l'alerte. M09 conserve et présente la trace centrale correspondante.

### 8.3 Qualification d'un déclenchement accidentel

Une alerte ne peut être qualifiée comme résultant d'un déclenchement accidentel qu'après vérification de la situation par un membre du personnel habilité.

La qualification doit obligatoirement conserver :

- le motif justifiant le caractère accidentel du déclenchement ;
- l'identification du membre du personnel ayant effectué la vérification ;
- la date et l'heure de cette vérification.

La clôture de l'alerte ne peut être effectuée que par un membre du personnel habilité.

La qualification accidentelle et la clôture ne suppriment jamais l'événement initial ni son historique. M09 conserve les événements successifs et leurs liens afin de maintenir la traçabilité complète de l'alerte.

### 8.4 Escalade vers les services de secours

Lorsqu'une situation le nécessite, le personnel habilité de la station est responsable de déclencher l'escalade vers les services publics de secours compétents.

M09 doit permettre d'enregistrer l'escalade et d'en suivre les suites à partir des informations transmises.

Aucune validation informatique préalable, décision centrale ou procédure interne ne doit retarder l'appel aux secours ni une action immédiate nécessaire à la protection des personnes.

### 8.5 Évacuation et indisponibilité de la capsule

Toute capsule ayant fait l'objet d'une évacuation doit automatiquement passer en indisponibilité, quelle que soit la cause de l'évacuation.

La capsule reste indisponible jusqu'à la réalisation et à la validation des vérifications requises avant sa remise en service.

La nature et l'étendue des vérifications sont adaptées à l'événement. Lorsqu'une anomalie nécessitant une intervention technique est détectée, la capsule ne peut être remise en service qu'après réalisation de l'intervention et validation des contrôles requis.

M05 reste propriétaire de l'état opérationnel de la capsule et du traitement technique éventuel. M02 prend en compte cette indisponibilité pour la disponibilité commerciale et les affectations.

M09 doit :

1. recevoir et enregistrer l'événement d'évacuation ;
2. conserver son origine, son horodatage et son rattachement à la station et à la capsule ;
3. rendre visible l'indisponibilité et son état de traitement ;
4. enregistrer les résultats des vérifications et les éventuelles interventions reçues des modules propriétaires ;
5. conserver la décision et l'événement de remise en service transmis par le module responsable ;
6. maintenir la traçabilité de l'ensemble des opérations.

M09 ne décide pas lui-même de la remise en service et ne peut pas déclarer une capsule disponible en l'absence de vérification satisfaisante enregistrée.

### 8.6 Indépendance de la sortie d'urgence

La possibilité physique de sortie d'une capsule en situation d'urgence reste indépendante :

- de la validité ou de l'état de la réservation ;
- de la confirmation ou de l'état du paiement ;
- de la disponibilité de la plateforme centrale ;
- du fonctionnement normal du dispositif de contrôle d'accès ;
- de la disponibilité de la connexion réseau.

M09 assure la traçabilité et le suivi des événements correspondants sans introduire de contrôle logiciel susceptible d'empêcher ou de retarder la sortie d'urgence.

## 9. Tableaux de bord et indicateurs

Les tableaux de bord sont alimentés automatiquement par les données enregistrées dans les modules métier. Ils ne doivent pas dépendre d'une saisie manuelle de rapports par les employés.

### 9.1 Vues et périmètres

- le chef de station consulte les indicateurs de sa station ;
- l'administration centrale consulte une vue consolidée du réseau et, selon ses permissions, les vues individuelles des stations.

M09 applique les restrictions M08 à toute donnée, dimension, filtre et export.

### 9.2 Données possibles selon les références validées

Les indicateurs peuvent couvrir notamment :

- réservations et demandes ;
- sessions et durées d'occupation ;
- disponibilité et indisponibilité des capsules ;
- paiements, recettes et transactions ;
- incidents et interventions ;
- connectivité des stations ;
- journées d'exploitation et transmissions entre équipes ;
- tâches, retards, tâches bloquées et niveaux de priorité ;
- présence du personnel et événements RH pertinents ;
- alertes d'urgence et événements d'évacuation.

Ces informations sont utilisées dans les limites des données effectivement enregistrées et des droits de consultation.

M09 ne doit pas recalculer ou modifier les données métier à la place des modules propriétaires.

La définition précise de chaque indicateur (formule, période, source, statut retenu) doit être versionnée ou documentée avant son usage opérationnel.

### 9.3 Actualisation

Le tableau de bord doit être automatiquement actualisé à partir des nouvelles données disponibles.

Le délai cible et le comportement lorsque les sources sont en retard ou indisponibles restent à définir.

Toute donnée partielle ou obsolète doit pouvoir être distinguée lorsque cela affecte l'interprétation.

Pour la connectivité, l'affichage central doit distinguer les états définis par FR-RES-001 : connectée et opérationnelle, déconnectée, reconnectée avec synchronisation en cours et reconnectée avec synchronisation terminée.

## 10. Rapports, exports et diffusion

### 10.1 Génération d'un rapport

1. L'utilisateur autorisé choisit un type de rapport et une période.
2. M09 vérifie ses permissions et son périmètre avec M08.
3. M09 identifie les sources et données requises auprès des modules propriétaires.
4. Il calcule ou assemble le rapport selon la définition approuvée.
5. Il présente le rapport dans la plateforme avec période, périmètre et date de génération.
6. Il permet l'export en PDF ou Excel conformément à DMB-39 et FR-GOV-005.
7. La demande et le résultat de génération ou d'export sont tracés selon les règles applicables.

### 10.2 Rapports périodiques

Le système prend en charge des rapports quotidiens, hebdomadaires et mensuels. La consultation peut porter sur une période choisie.

Les modalités de planification, fuseau ou horloge de référence et fermeture d'une période doivent être cohérentes avec les définitions de journée opérationnelle de M06 et les règles temporelles globales.

Les bilans quotidiens doivent prendre en compte les éléments prévus par DMB-58, notamment les réservations et sessions encore actives, les incidents non résolus, les recettes calculées automatiquement et les événements de la journée.

### 10.3 Diffusion périodique

M09 détermine le rapport à produire, le périmètre, les destinataires logiques autorisés et le calendrier approuvé.

M10 réalise le transport selon les canaux retenus et retourne les résultats disponibles.

Une diffusion ne doit jamais contourner les permissions ou exporter des données hors périmètre.

Les canaux, formats complémentaires, destinataires et politiques de rétention des exports restent à décider.

## 11. Interactions avec les autres modules et composants

| Interlocuteur | Informations reçues ou émises | Frontière |
|---|---|---|
| M01 | Références stations, capsules et équipements pour organiser les événements et rapports. | M01 reste propriétaire des identités du parc. |
| M02 | Réservations, sessions, demandes, fins d'occupation, décisions de disponibilité commerciale et événements associés. | M02 conserve le cycle client, le cycle des sessions et la décision de disponibilité commerciale. |
| M03 | Transactions, confirmations, remboursements, recettes et rapprochements. | M03 reste propriétaire des valeurs financières. |
| M04 | Autorisations, révocations, tentatives d'accès et résultats. | M04 reste propriétaire des autorisations. |
| M05 | Incidents, nettoyages, maintenances, états d'exploitation, événements d'évacuation et résultats des vérifications avant remise en service. | M05 reste propriétaire du traitement technique et des états opérationnels concernés. |
| M06 | Journées, transmissions entre équipes, états des tâches, retards, priorités et événements associés. | M06 reste propriétaire des opérations quotidiennes et du cycle de vie des tâches. |
| M07 | Présences, anomalies, formations, habilitations, alertes d'échéance et événements relatifs aux contrôles visuels. | M07 reste propriétaire des données RH et des habilitations professionnelles. |
| M08 | Permissions et périmètres de consultation. | M08 décide des accès applicatifs. |
| M10 | Réception et transmission des événements des stations, états de connectivité, synchronisations et demandes de diffusion sortante. | M10 assure le transport et l'intégration technique. |
| Borne locale | Événements et états locaux remontés via M10, notamment les alertes d'urgence et leurs informations de traitement. | Pas d'échange central direct avec les contrôleurs de capsule. |

Pour les événements d'urgence, le système local assure l'enregistrement et le suivi initial. M10 transporte les informations vers la plateforme centrale lorsque la communication est disponible. M09 assure leur intégration au journal central et leur visibilité dans la supervision.

## 12. Scénarios d'erreur et de dégradation

| Situation | Comportement attendu |
|---|---|
| Événement retransmis | Ne pas dupliquer une entrée correspondant au même événement source ; conserver la trace du traitement. |
| Événement sans origine identifiable | Ne pas le présenter comme événement métier confirmé ; le signaler ou le placer en traitement contrôlé. |
| Source métier indisponible | Signaler les données manquantes ; ne pas produire un indicateur comme complet si les sources nécessaires ne le sont pas. |
| Canal de notification indisponible | Conserver la notification et son état de distribution ; ne pas la considérer comme livrée. |
| Alerte urgente reçue tardivement après reconnexion | L'enregistrer avec son horodatage d'origine et l'heure de réception, puis la signaler ; ne pas effacer son contexte local. |
| Alerte d'urgence encore ouverte | La maintenir dans l'état de suivi approprié jusqu'à réception de la vérification, du traitement et de la clôture par le personnel habilité de la station. |
| Déclenchement d'urgence déclaré accidentel | Ne pas clôturer automatiquement ; attendre la vérification et la qualification enregistrées par un membre du personnel habilité. |
| Évacuation d'une capsule | Enregistrer l'événement et suivre l'indisponibilité jusqu'à réception des vérifications et de la décision de remise en service par le module responsable. |
| Utilisateur hors périmètre | Refuser consultation, détail, export et diffusion. |
| Génération de rapport interrompue | Identifier l'échec ; ne pas présenter un fichier partiel comme rapport final. |
| Événement de résolution absent | L'alerte reste non résolue ou en attente ; M09 ne suppose pas une clôture. |
| Station déconnectée | Conserver la visibilité de l'état déconnecté ; enregistrer la perte de communication et générer l'alerte centrale prévue. |
| Station reconnectée avec synchronisation en cours | Afficher cet état sans considérer la synchronisation comme terminée. |
| Tâche en retard ou prioritaire | Générer et suivre les alertes prévues sans modifier l'état métier de la tâche à la place de M06. |

## 13. Critères de vérification

1. Les événements requis alimentent automatiquement le journal central.
2. Les événements conservent leur origine, leur module, leur identifiant et leur contexte station lorsque disponible.
3. Le journal est consultable par station selon les permissions ; les utilisateurs ordinaires ne modifient ni ne suppriment les événements.
4. Les retransmissions n'engendrent pas de doublons.
5. Les notifications et alertes sont générées à partir des événements définis sans saisie manuelle obligatoire.
6. La génération est distincte de la livraison par un canal.
7. Les alertes nécessitant un traitement restent ouvertes jusqu'à réception d'une résolution vérifiable.
8. Toute alerte d'urgence est suivie jusqu'à sa vérification, son traitement et sa clôture par un membre du personnel habilité de la station concernée.
9. Une alerte d'urgence ne peut pas être ignorée ou supprimée automatiquement, y compris en cas de déclenchement accidentel.
10. La qualification d'un déclenchement accidentel conserve le motif, l'identité du vérificateur ainsi que la date et l'heure de vérification.
11. La clôture d'une alerte d'urgence est effectuée par un membre du personnel habilité et conserve intégralement l'événement initial et son historique.
12. Les alertes d'urgence sont suivies sans retarder les actions locales et les secours.
13. La sortie d'urgence reste indépendante des mécanismes numériques et de la connexion réseau.
14. Les capsules évacuées restent indisponibles jusqu'à la validation des vérifications requises avant leur remise en service.
15. Les tableaux de bord sont automatiquement alimentés et filtrés par périmètre.
16. Les quatre états de connectivité définis par FR-RES-001 sont distingués et consultables par l'administration centrale.
17. Les pertes et rétablissements de connectivité alimentent le journal central ; une station injoignable déclenche l'alerte destinée à l'administrateur central.
18. Les alertes relatives aux tâches en retard, aux tâches obligatoires non réalisées et aux priorités critiques ou hautes sont générées conformément aux exigences validées.
19. Les rapports quotidiens, hebdomadaires et mensuels sont consultables sur période choisie.
20. Les exports PDF et Excel respectent les permissions et périmètres.
21. Les données partielles, obsolètes ou manquantes ne sont pas présentées comme complètes sans indication.

## 14. Registre des points restant à décider

| Référence | Point ouvert | Conséquence |
|---|---|---|
| M09-OD-01 | Catalogue des événements à auditer par module | Contrats d'événement et couverture de traçabilité. |
| M09-OD-02 | Attributs obligatoires par catégorie d'événement | Validation et structure du journal. |
| M09-OD-03 | Durées de conservation et règles d'archivage | Stockage et accès historique. |
| M09-OD-04 | Taxonomie, priorité, délais d'escalade et accusé de prise en compte des alertes | Cycle de vie et traitement opérationnel, sans modifier les responsabilités déjà définies. |
| M09-OD-05 | Catalogue détaillé des règles de notifications et destinataires | Déclencheurs et génération. |
| M09-OD-06 | Canaux de notification client et personnel | Intégration M10, anonymat client. |
| M09-OD-07 | Catalogue des indicateurs et formules de calcul | Définition des tableaux de bord. |
| M09-OD-08 | Délai d'actualisation et traitement des sources obsolètes | Cohérence d'affichage et fraîcheur. |
| M09-OD-09 | Catalogue des rapports et règles exactes de période | Génération et planification. |
| M09-OD-10 | Planification de la diffusion, destinataires et formats complémentaires | Distribution et contrôle des accès. |
| M09-OD-11 | Catalogue détaillé des événements d'urgence et des informations complémentaires de suivi | Suivi central, intégration des événements locaux et traçabilité, dans le respect des responsabilités de traitement et de clôture définies par FR-SAF-002 et FR-SAF-003. |
| M09-OD-12 | Politique de conservation et protection des exports | Confidentialité et conformité. |
| M09-OD-13 | Objectifs de performance et comportement en charge des vues et rapports | Dimensionnement ultérieur. |

Ces points portent sur des paramètres ou mécanismes de conception non encore déterminés. Ils ne remettent pas en cause les responsabilités métier et fonctionnelles déjà validées.

## 15. Limites de cette spécification

Aucun outil de journalisation, moteur de rapport, système de notification, protocole, format de données interne ou framework n'est retenu.

Les formules d'indicateurs, canaux et durées non validés ne sont pas inventés.

M09 ne devient pas le propriétaire des règles métier ni des opérations qui génèrent les événements.

Il ne se substitue pas aux modules propriétaires pour le traitement et la résolution des incidents, ni au personnel habilité de la station pour la vérification, le traitement et la clôture des alertes d'urgence.

Il ne prend pas de décision de remise en service d'une capsule et ne modifie pas directement sa disponibilité opérationnelle ou commerciale.

## 16. Traçabilité

| Domaine | Références principales |
|---|---|
| Supervision et rôles | DOC-00 §§6.10-6.11 et 7.1 ; DOC-01 §5.10 ; DEC_IMP_002 §4 M09. |
| Journal et périmètres | DOC-02 DMB-35 à DMB-37 ; DOC-03 FR-GOV-001 à FR-GOV-003. |
| Tableaux de bord, rapports et exports | DOC-02 DMB-38 et DMB-39 ; DOC-03 FR-GOV-004 et FR-GOV-005. |
| Notifications | DOC-02 DMB-40 à DMB-42 ; DOC-03 FR-GOV-006 à FR-GOV-008. |
| Connectivité | DOC-02 DMB-48 ; DOC-03 FR-RES-001 et FR-RES-002. |
| Incidents et maintenance | DOC-02 DMB-30 à DMB-34 ; DOC-03 FR-OPS correspondantes ; DEC_IMP_002 §4 M05. |
| Urgences et évacuation | DOC-02 DMB-52 à DMB-57 ; DOC-03 FR-SAF-001 à FR-SAF-006. |
| Journée d'exploitation et transmissions | DOC-02 DMB-58 à DMB-61 ; DOC-03 FR-TASK-001 à FR-TASK-005. |
| Tâches, retards et priorités | DOC-02 DMB-62 à DMB-68 ; DOC-03 FR-TASK-006 à FR-TASK-013. |
| Personnel et habilitations | DOC-02 DMB-69 à DMB-87, notamment DMB-80, DMB-86 et DMB-87 ; DOC-03 FR-HR correspondantes. |
| Exigences transversales | DOC-04 : intégrité, traçabilité, sécurité, confidentialité, disponibilité et maintenabilité. |

## 17. Points de revue proposés

La revue de M09 a particulièrement vérifié :

- que M09 reste un module de consolidation et de visibilité, et non un propriétaire métier parallèle ;
- que le journal central respecte les périmètres d'accès définis ;
- que la génération des alertes et notifications est distincte de leur livraison par un canal ;
- que les alertes d'urgence restent traitées localement jusqu'à leur clôture par le personnel habilité ;
- que la qualification accidentelle et la clôture d'une alerte d'urgence conservent les informations exigées ;
- que les actions d'escalade vers les secours ne sont pas retardées par une validation informatique ;
- que les événements d'évacuation entraînent le suivi de l'indisponibilité jusqu'à la vérification obligatoire avant remise en service ;
- que M05 reste propriétaire des états opérationnels et que M02 reste propriétaire des décisions de disponibilité commerciale ;
- que la supervision centrale de la connectivité est distinguée du transport technique assuré par M10 et des conséquences métier gérées par M02 ;
- que les alertes de retard, de tâches obligatoires non réalisées et de priorités critiques ou hautes sont correctement prises en compte ;
- que les permissions sont appliquées aux tableaux de bord, rapports et exports ;
- que les événements locaux d'urgence et de déconnexion conservent leur temporalité et leur origine ;
- que les indicateurs ne présentent pas des données incomplètes comme complètes.

Les corrections issues de cette revue sont intégrées dans la présente version. Les paramètres qui restent à définir sont conservés dans le registre de la section 14.

## 18. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M09 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 31/12/2026 | Alignement des responsabilités de suivi et de clôture des alertes d'urgence ; clarification de la gestion de l'indisponibilité après évacuation ; clarification de la supervision de la connectivité ; intégration des alertes de tâches dans la traçabilité ; revue générale et validation du document. | VALIDATED |

**Statut du document : VALIDATED — VERSION 1.0.**

**Fin du document — `DEC_IMP_002_M09.md`**
