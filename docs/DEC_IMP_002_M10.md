# DEC_IMP_002_M10 — Spécification détaillée du module M10

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M10 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M10 Intégration et coordination des communications |
| Version | 1.0 |
| Statut | VALIDATED |
| Date | 31 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` |
| Module concerné | M10 — Intégration et coordination des communications |

## 1. Objet

Le présent document approfondit exclusivement M10. Il précise les traitements logiques de la plateforme centrale nécessaires aux échanges avec les bornes locales des stations et les services externes, à la réception des événements, à la transmission des informations centrales, au suivi de connectivité et à la coordination de la synchronisation après reconnexion.

M10 est un module d'intégration et de transport. Il ne devient pas propriétaire des règles métier, des décisions commerciales ou des états métier appartenant aux autres modules. Il ne communique pas directement avec les contrôleurs électroniques des capsules dans l'architecture de référence : les échanges avec les capsules passent par la borne locale.

## 2. Références et autorité documentaire

| Référence | Sections et exigences utilisées |
|---|---|
| DOC-00 — Vision | §§6.7 et 7.1 à 7.3 : équipements, communications et répartition central/local/capsules. |
| DOC-01 — Périmètre v1.1 | §§5.5 à 5.7 et 7.1 à 7.6 : paiements, accès, borne locale, équipements des capsules, circulation des informations, fonctionnement dégradé et perte de communication. |
| DOC-02 — Exigences métier v1.0 | DMB-17, DMB-23, DMB-24 et DMB-43 à DMB-57. |
| DOC-03 — Exigences fonctionnelles v1.0 | §7.2 FR-FIN-006 à FR-FIN-011 ; §7.5 FR-GOV-006 à FR-GOV-008 ; §7.6 FR-RES-001 à FR-RES-010 ; §7.7 FR-SAF-001 à FR-SAF-006. |
| DOC-04 — Exigences non fonctionnelles v1.0 | NFR-AVL-001 à NFR-AVL-004 ; NFR-REL-001 à NFR-REL-003 ; NFR-INT-001 à NFR-INT-002 ; NFR-MAINT-001 à NFR-MAINT-003 et exigences de sécurité/observabilité applicables. |
| DEC_IMP_002 | §4 M10 et §§5 à 7 : responsabilité, interfaces externes et principes de collaboration. |

## 3. Responsabilité et frontière de M10

**Responsabilité :** assurer les échanges techniques entre la plateforme centrale et les composants ou services externes de RAHTI, acheminer les informations vers les modules propriétaires et coordonner les transmissions interrompues ou reprises.

### 3.1 Périmètre inclus

- échanges bidirectionnels entre la plateforme centrale et les bornes locales ;
- identification technique de la station et de la borne émettrice ;
- réception des états, événements, résultats et données locales transmis par les bornes ;
- vérification technique de la structure, provenance et intégrité des messages selon les contrats à définir ;
- acheminement des informations vers le module central propriétaire ;
- transmission vers les bornes des paramètres, informations et autorisations émis par les modules propriétaires ;
- suivi de la connectivité centrale-locale et des états de synchronisation ;
- reprise contrôlée des échanges interrompus ou retransmis ;
- coordination de la synchronisation et réconciliation après reconnexion ;
- intégration technique avec les prestataires de paiement et services de notification, lorsque ces services sont retenus ;
- acheminement des résultats techniques provenant des équipements automatisés d'encaissement, lorsque ces équipements sont intégrés au système ;
- transmission des événements relatifs aux opérations locales autorisées en fonctionnement dégradé, notamment les paiements, affectations et autorisations produites localement.

### 3.2 Éléments exclus

M10 ne prend pas en charge :

- décisions de réservation, disponibilité commerciale ou affectation de capsule (M02) ;
- détermination des tarifs, confirmation métier des paiements, remboursements et recettes (M03) ;
- décision logique d'autorisation d'accès (M04) ;
- interprétation métier des états techniques, incidents, nettoyages et maintenances (M05) ;
- tâches, RH et droits applicatifs (M06, M07 et M08) ;
- supervision métier, génération des alertes et rapports (M09) ;
- communication directe avec les contrôleurs électroniques des capsules ;
- définition ou modification des règles commerciales pendant une coupure.

### 3.3 Frontières obligatoires

| Sujet | Responsable | Rôle de M10 |
|---|---|---|
| Identité de station, capsule, borne et équipement | M01 pour le référentiel | Utilise les identifiants et vérifie les rattachements transmis. |
| Réservation et affectation | M02 | Transporte demandes et événements ; ne décide pas. |
| Paiement | M03 | Transporte les messages des prestataires, les résultats des équipements automatisés d'encaissement et les événements de paiement local ; M03 décide du statut financier métier. |
| Autorisation d'accès | M04 | Transporte l'autorisation centrale vers la borne et transmet les événements d'autorisation locale après reconnexion ; ne crée pas le droit. |
| Incidents et états techniques | M05 | Transporte les états et événements ; M05 les interprète et gère le cycle incident. |
| Journal, alertes et notifications | M09 | Transporte les événements entrants ou demandes de diffusion ; M09 définit le contenu et la logique d'alerte. |
| Compte et permissions | M08 | Ne décide pas des autorisations applicatives. |

La transmission d'une information par M10 ne constitue pas une validation métier de son contenu. Les validations restent réalisées par les modules propriétaires.

## 4. Organisation interne proposée

| Référence | Sous-domaine | Responsabilité |
|---|---|---|
| M10.1 | Gestion des connexions de stations | Identifier les bornes, suivre les états de connexion et détecter les ruptures/rétablissements. |
| M10.2 | Réception des événements locaux | Recevoir, contrôler techniquement, dédupliquer et acheminer les événements. |
| M10.3 | Transmission centrale vers borne | Acheminer paramètres, configurations et autorisations produites par les modules propriétaires. |
| M10.4 | Synchronisation et réconciliation | Coordonner les transmissions locales différées et confirmer leur intégration centrale. |
| M10.5 | Intégration des services externes | Adapter les échanges avec prestataires et services externes sans déplacer les règles métier. |
| M10.6 | Gestion technique des erreurs d'échange | Suivre échecs, reprises, réponses incertaines, files en attente et diagnostic d'intégration. |

Cette organisation constitue une proposition logique. Elle ne présume pas que les sous-domaines seront des processus, services ou déploiements séparés.

## 5. Composants externes et architecture des échanges

### 5.1 Plateforme centrale et borne locale

Chaque station dispose d'une borne locale qui assure le lien avec les capsules de la station et communique avec la plateforme centrale. Dans le pilote, une borne gère les quatre capsules de la station. L'architecture doit toutefois permettre l'évolution du nombre de stations et d'équipements.

La borne n'est pas une interface générale destinée au client. Elle assure une fonction technique et opérationnelle locale.

Les parcours client sont assistés par un opérateur ou réalisés depuis le smartphone personnel du client, selon les règles validées.

### 5.2 Borne locale et capsules

La borne communique avec les contrôleurs électroniques des capsules au niveau local. Les équipements des capsules exécutent physiquement les commandes autorisées et transmettent les états et événements disponibles.

Les capsules ne sont pas considérées comme des serveurs directement connectés à Internet.

M10 n'intègre donc pas d'interface Internet directe vers chaque contrôleur de capsule dans l'architecture de référence.

### 5.3 Services externes et équipements de paiement

Les services et équipements concernés par les échanges de M10 comprennent notamment :

- les prestataires de paiement électronique par carte bancaire ou QR Code ;
- les équipements automatisés d'encaissement en espèces installés dans les stations ;
- les services de notification et de communication ;
- les autres services externes qui seront retenus et intégrés au système RAHTI.

Les prestataires et équipements ne deviennent pas propriétaires des règles métier RAHTI.

Le prestataire de paiement fournit un résultat technique de transaction ; M03 décide du statut financier métier.

Pour un paiement en espèces par équipement automatisé, le résultat technique doit être transmis au système de paiement RAHTI par le mécanisme d'intégration retenu. M10 assure le transport de cette information vers M03 lorsqu'elle transite par les interfaces relevant de son périmètre.

Pour un paiement en espèces remis directement à un opérateur, l'enregistrement est effectué depuis son compte RAHTI identifié. M03 reste propriétaire de la transaction et de son statut financier.

Un service de notification fournit un résultat de distribution ; M09 reste responsable du contenu et de la génération de la notification, tandis que M10 assure son transport.

Les modalités physiques de raccordement des équipements automatisés à la borne ou aux autres composants locaux restent à définir dans les spécifications techniques. La présente spécification n'impose aucun raccordement particulier.

## 6. Gestion de l'identité technique et de la confiance d'une borne

À chaque échange, M10 doit pouvoir rattacher le message à une borne et à une station reconnues dans le référentiel M01.

**Contrôles logiques proposés :**

1. identifier le point d'entrée et le composant émetteur ;
2. vérifier que l'identifiant de station et de borne existe et que son rattachement est cohérent avec M01 ;
3. contrôler l'authenticité et l'intégrité du message selon le mécanisme de sécurité à décider ;
4. vérifier que le type d'échange est permis pour ce composant ;
5. vérifier la présence des identifiants de message, événement ou corrélation nécessaires ;
6. rejeter ou mettre en quarantaine un message dont l'origine ou l'intégrité ne peuvent pas être établies ;
7. conserver le résultat du contrôle et les éléments de diagnostic non sensibles.

Aucun protocole, certificat ou mécanisme cryptographique spécifique n'est imposé dans cette version.

## 7. Réception et acheminement des événements locaux

### 7.1 Réception

La borne transmet les événements et états qu'elle collecte ou enregistre :

- états des capsules ;
- événements d'accès ;
- sessions et demandes locales ;
- autorisations produites localement pendant le fonctionnement dégradé, selon les règles préalablement autorisées ;
- paiements confirmés localement ;
- résultats techniques des équipements automatisés d'encaissement lorsqu'ils sont transmis par l'environnement local ;
- incidents ;
- pointages locaux lorsque concernés ;
- mouvements et événements relatifs aux badges ;
- alertes d'urgence ;
- état local transmis lors d'une reconnexion.

Les informations transmises doivent préserver leur origine, leur date et heure d'enregistrement ainsi que leur rattachement à la station et au composant concernés.

### 7.2 Contrôle et intégration technique

1. M10 reçoit le message.
2. Il identifie la station et la borne d'origine.
3. Il vérifie la structure et les références requises par le contrat d'échange.
4. Il vérifie l'identifiant stable du message ou de l'événement permettant de reconnaître une retransmission.
5. Il vérifie les références M01 nécessaires au rattachement à une station, capsule ou équipement.
6. Il détermine le module propriétaire à partir du type d'événement selon une table de routage contrôlée.
7. Il transmet l'événement au module propriétaire et conserve l'état technique d'acheminement.
8. Le module propriétaire réalise les contrôles métier et retourne un résultat d'intégration ou de rejet.
9. M10 transmet à la borne l'accusé technique et, lorsque prévu, le résultat d'intégration central.

Un accusé de réception par M10 ne signifie pas à lui seul que le fait métier est validé. Cette distinction doit être conservée dans les échanges et dans le suivi de synchronisation.

Pour une autorisation générée localement pendant une coupure, M10 assure uniquement sa transmission après reconnexion. M04 reste propriétaire de la vérification et de l'intégration métier de l'événement d'autorisation selon les règles applicables.

### 7.3 Routage par propriétaire

| Type d'information reçu | Module destinataire principal |
|---|---|
| Demande locale, réservation, affectation de capsule, session | M02 |
| Confirmation de paiement, transaction et remboursement | M03 |
| Résultat technique d'un équipement automatisé d'encaissement | M03, après transport technique par M10 |
| Tentative d'accès, résultat d'accès, autorisation produite localement, révocation locale | M04 |
| État technique, anomalie, incident, nettoyage/maintenance | M05 |
| Pointage, mouvement de stock de badge et événement personnel local | M07 |
| Événement d'audit, information destinée à la supervision/aux alertes | M09, généralement en parallèle du module métier propriétaire selon contrat |

Pour les paiements en espèces remis directement à un opérateur, l'événement d'enregistrement est associé au compte RAHTI de l'opérateur concerné et transmis à M03 selon le mécanisme d'enregistrement retenu.

Pour les paiements automatisés, M10 transmet le résultat technique de l'équipement ou de l'interface locale correspondante. M03 effectue les contrôles nécessaires et détermine le statut de la transaction.

Pour les autorisations locales créées pendant une coupure, M10 assure la remontée de l'événement vers M04. Cette transmission ne signifie pas que M10 a décidé ou délivré l'autorisation.

Le routage ne modifie pas la propriété métier des données. Les messages mixtes peuvent nécessiter une coordination entre plusieurs modules ; les règles de cette coordination restent à préciser.

## 8. Transmission des informations centrales vers la borne

Les modules centraux produisent des informations destinées au périmètre local : autorisations d'accès, règles et paramètres préalablement autorisés, configurations et informations nécessaires aux opérations locales.

**Séquence logique proposée :**

1. Le module propriétaire demande la transmission d'une information à une station identifiée.
2. M10 vérifie l'existence et le statut de la station et de sa borne dans M01 ainsi que son état de connectivité.
3. M10 contrôle que la donnée possède les attributs, la version et la validité requis par le contrat correspondant.
4. Le message est transmis à la borne.
5. M10 suit l'accusé de réception technique.
6. Lorsque l'application locale doit être confirmée, M10 conserve séparément la réception, l'application et la confirmation correspondante.
7. Le module propriétaire est informé du résultat.

En l'absence de confirmation requise, M10 ne doit pas présenter une configuration ou autorisation comme appliquée localement.

La borne ne doit pas être autorisée à inventer, modifier ou prolonger de sa propre initiative les règles métier centrales.

Une autorisation générée localement dans le cadre du fonctionnement dégradé ne relève pas de cette transmission centrale vers la borne : elle est produite localement par application du processus préautorisé et ses événements sont transmis aux modules propriétaires après reconnexion.

## 9. Surveillance de la connectivité des stations

DOC-02 DMB-48 et DOC-03 FR-RES-001 imposent quatre états distincts :

- connectée et opérationnelle ;
- déconnectée ;
- reconnectée avec synchronisation en cours ;
- reconnectée avec synchronisation terminée.

M10 prend en charge la surveillance technique de la liaison et fournit les changements d'état à M09 pour audit et alerte, ainsi qu'à M02 pour l'application des conséquences sur la réservation distante.

Lorsqu'une station devient injoignable :

1. M10 détecte la perte de communication selon les paramètres à définir ;
2. il conserve le dernier état connu et horodate la transition ;
3. il signale à M09 l'événement pour audit et alerte de l'administrateur central ;
4. il informe M02 afin que la station soit retirée des disponibilités pour les nouvelles réservations à distance ;
5. la station et ses équipements restent enregistrés dans M01 ; aucune suppression du référentiel ne se produit.

La perte de communication avec la plateforme centrale ne doit pas empêcher les opérations locales autorisées par les documents validés. La borne continue à assurer le traitement local dans les limites prévues par DOC-01, DOC-02 et DOC-03.

À la reconnexion, M10 marque l'état « reconnexion/synchronisation en cours » jusqu'à confirmation du processus de synchronisation et de réconciliation.

M02 ne réactive pas les réservations distantes avant la confirmation attendue.

## 10. Retransmissions, reprises et intégrité des échanges

M10 doit gérer les messages et événements susceptibles d'être retransmis à la suite d'une interruption ou d'une réponse incertaine.

Principes de traitement :

- chaque message ou événement reçoit ou porte une référence stable ;
- une retransmission du même événement est reconnue comme telle ;
- deux événements distincts au contenu similaire ne sont pas fusionnés arbitrairement ;
- l'accusé technique de réception est distinct de la confirmation d'intégration métier ;
- les interruptions et reprises conservent l'état du traitement et la traçabilité ;
- une réponse incertaine ne doit pas provoquer une répétition aveugle d'un effet métier ;
- les erreurs non résolues restent identifiables et peuvent être examinées.

Les retransmissions de confirmations de paiement, de résultats d'encaissement ou d'événements d'autorisation ne doivent pas produire de doubles opérations métier.

Le mécanisme concret d'identification, de rétention des références et de reprise n'est pas décidé ici.

## 11. Synchronisation et réconciliation après reconnexion

DMB-49 et FR-RES-008 déterminent le déroulement métier de la reconnexion.

### 11.1 Déclenchement

À la reprise de la communication :

1. M10 identifie le retour de la borne.
2. Il passe l'état de station à « reconnectée avec synchronisation en cours ».
3. La borne transmet tous les événements enregistrés depuis la rupture ainsi que son état opérationnel actuel complet.
4. M10 contrôle l'origine, les références, l'intégrité et la continuité des transmissions.
5. Il distribue chaque événement au module propriétaire.
6. Les modules propriétaires réalisent l'intégration métier, la détection des incohérences et la réconciliation de leurs données.
7. M10 suit les résultats et les événements restant en échec ou en attente.
8. Tant que des événements nécessaires à la réconciliation restent non intégrés ou que des incohérences requises restent non résolues, la synchronisation demeure en cours et la station ne peut pas être considérée comme réconciliée.
9. Lorsque les contrôles et la réconciliation requis sont confirmés par les modules concernés, la plateforme confirme à la borne la réception et l'intégration des données transmises.
10. M10 signale la fin de synchronisation à M02 et M09 ; la station prend l'état « reconnectée avec synchronisation terminée ».

La réception technique de l'ensemble des messages ne suffit donc pas à déclarer la synchronisation terminée. La confirmation d'intégration et de réconciliation attendue doit avoir été obtenue.

### 11.2 Réconciliation

La réconciliation concerne notamment les réservations centrales confirmées avant la déconnexion et les nouvelles demandes locales autorisées pendant la coupure.

Les événements suivants doivent être pris en compte selon leur domaine propriétaire :

- demandes locales, réservations, affectations et sessions : M02 ;
- transactions, confirmations de paiement et résultats d'encaissement : M03 ;
- autorisations produites localement, tentatives d'accès et résultats d'accès : M04 ;
- états techniques, incidents et changements d'état des équipements : M05 ;
- pointages et événements du personnel : M07 ;
- événements d'audit, de connectivité et de supervision : M09.

M02 reste propriétaire de la résolution des conflits de réservation et d'affectation.

M03 reste propriétaire de l'intégration et du rapprochement des paiements.

M04 vérifie la cohérence des autorisations.

M05 traite les états techniques.

M07 traite les événements RH locaux éventuellement transmis.

M09 intègre les événements nécessaires au journal et à la supervision.

M10 coordonne les transmissions et conserve l'état global d'avancement ; il ne décide pas quelle réservation, autorisation ou transaction financière doit prévaloir.

### 11.3 Condition de retour à l'exploitation distante

La station ne redevient éligible aux nouvelles réservations à distance qu'après confirmation de la synchronisation et de la réconciliation par les modules concernés.

Un événement requis encore en attente, rejeté sans résolution ou présentant une incohérence non traitée ne permet pas de considérer la réconciliation comme terminée.

M10 expose l'état confirmé ; M02 applique la réouverture de la station pour la réservation distante lorsque les autres conditions de disponibilité sont satisfaites.

## 12. Intégration des prestataires et équipements externes

### 12.1 Prestataires et équipements de paiement

M10 assure les échanges techniques nécessaires avec les prestataires de paiement électronique :

- transmission d'une demande ;
- réception d'une réponse ou notification ;
- suivi des réponses tardives ;
- gestion technique des retransmissions selon le contrat du prestataire.

M03 valide le résultat métier, la correspondance à la transaction et l'état du paiement.

Un résultat inconnu demeure en attente selon DMB-24. Un simple accusé technique ne confirme pas le paiement.

Pour les équipements automatisés d'encaissement en espèces, M10 assure le transport des résultats techniques reçus par les interfaces locales intégrées au système RAHTI.

M03 reste responsable de l'enregistrement de la transaction, de la confirmation métier et de son intégration financière.

Pour les espèces remises directement à un opérateur habilité, l'enregistrement s'effectue depuis son compte RAHTI identifié. Les informations requises sont transmises à M03 selon le mécanisme retenu.

En fonctionnement dégradé, les confirmations effectivement vérifiables localement sont conservées dans les événements de la station et transmises après reconnexion. Un paiement dont le résultat réel demeure incertain reste en attente ; il ne peut pas être transformé en paiement confirmé par M10.

### 12.2 Service de notification

M09 produit le contenu, la catégorie et les destinataires logiques de la notification.

M10 assure sa transmission via le canal retenu et retourne les résultats disponibles : accepté, rejeté, en attente ou livré lorsque le canal le permet.

Une tentative d'envoi ne vaut pas preuve de livraison.

Les canaux de notification, moyens d'identification, données nécessaires et solutions de remplacement restent à spécifier, notamment afin de préserver l'anonymat client prévu par DMB-41 et DMB-42.

Aucun numéro de téléphone, aucune adresse électronique et aucun compte personnel ne doivent devenir obligatoires du seul fait du choix d'un canal de communication.

## 13. Scénarios d'erreur et de dégradation

| Situation | Comportement attendu de M10 |
|---|---|
| Borne inconnue ou non rattachée à la station annoncée | Refuser ou mettre en quarantaine le message ; ne pas router vers un module métier. |
| Message non authentifiable ou altéré | Refuser l'intégration ; tracer l'incident technique sans divulguer de secret. |
| Message incomplet | Ne pas le présenter comme intégré ; fournir un résultat d'erreur exploitable. |
| Message reçu plusieurs fois | Reconnaître la répétition ; empêcher le double acheminement produisant un effet métier en double. |
| Module propriétaire momentanément indisponible | Conserver un état d'acheminement en attente selon la politique de reprise ; ne pas accuser réception métier. |
| Internet interrompu | Marquer la station déconnectée, conserver le dernier état connu et permettre le fonctionnement local prévu par DOC-01, DOC-02 et DOC-03. |
| Borne reconnectée mais événements incomplets | Maintenir la synchronisation en cours ; ne pas déclarer la station réconciliée. |
| Événement local incohérent | Acheminer au module propriétaire pour traitement contrôlé ou signaler l'écart ; ne pas corriger à la place du module. |
| Autorisation d'accès produite localement pendant une coupure | La transmettre à M04 après reconnexion ; ne pas la considérer comme validée par M10. |
| Résultat d'un équipement automatisé d'encaissement incomplet ou incertain | Transmettre l'information disponible à M03 sans transformer l'incertitude en confirmation de paiement. |
| Prestataire de paiement à réponse incertaine | Conserver l'incertitude et demander à M03 de traiter selon DMB-24 ; éviter une répétition aveugle. |
| Service de notification indisponible | Maintenir l'état d'envoi en attente ou échec selon le contrat ; informer M09. |
| Confirmation d'application locale absente | Ne pas déclarer l'autorisation ou configuration comme effectivement appliquée. |
| Événement requis rejeté ou non intégré pendant la synchronisation | Maintenir la synchronisation en cours tant que la situation n'est pas résolue conformément aux règles du module propriétaire. |
| Perte de communication avec une capsule | Transporter les états et événements ; M05 traite l'incident et M02 suspend l'affectation concernée selon DMB-50. |
| Perte de communication avec un dispositif de contrôle d'accès | Transporter les informations disponibles ; M04 et les modules concernés appliquent les règles de suspension des autorisations selon DMB-51 et FR-RES-010. |

## 14. Critères de vérification

1. Les échanges centraux-locaux sont rattachés à une borne et une station reconnues par M01.
2. Aucun échange Internet direct plateforme-capsule ne contourne la borne dans l'architecture de référence.
3. Les événements reçus sont vérifiés puis acheminés au module propriétaire.
4. L'accusé technique et la validation métier sont distingués.
5. Les paramètres et autorisations centrales ne sont présentés comme appliqués qu'après confirmation requise.
6. Les résultats techniques des équipements automatisés d'encaissement sont acheminés vers M03 sans validation financière par M10.
7. Les événements de paiement localement confirmés sont conservés et transmis avec leur origine et leur contexte.
8. Les autorisations produites localement en mode dégradé sont transmises à M04 après reconnexion, sans décision d'autorisation prise par M10.
9. Les quatre états de connectivité sont distingués et historisés.
10. Une station déconnectée est signalée à M02 pour suspension des réservations distantes et reste enregistrée dans M01.
11. Les retransmissions n'entraînent pas de doublons métier.
12. La reconnexion déclenche la transmission des événements manquants et de l'état local complet.
13. Les conflits sont traités par les modules propriétaires, non résolus arbitrairement par M10.
14. La synchronisation ne passe à l'état terminé qu'après confirmation de l'intégration et de la réconciliation requises.
15. La station reste exclue des nouvelles réservations distantes jusqu'à confirmation de la synchronisation et de la réconciliation.
16. Les résultats incertains des services externes ne sont jamais transformés en succès métier non vérifié.

## 15. Registre des points restant à décider

| Référence | Point ouvert | Conséquence |
|---|---|---|
| M10-OD-01 | Protocole et mécanisme de communication central-borne | Contrat de transport. |
| M10-OD-02 | Authentification mutuelle et gestion des identités techniques | Confiance des composants. |
| M10-OD-03 | Formats, enveloppes, versions et schémas des messages | Validation et compatibilité. |
| M10-OD-04 | Identifiants des messages/événements et règles de déduplication | Retransmissions sans doublons. |
| M10-OD-05 | Accusés techniques, accusés d'intégration et confirmation d'application | Suivi fiable des échanges. |
| M10-OD-06 | Détection de perte de connexion, délais, fréquence de surveillance et seuils | États de connectivité. |
| M10-OD-07 | Capacité, durée et politique de conservation des événements en attente | Continuité et saturation. |
| M10-OD-08 | Stratégie de reprise, ordre de traitement et priorités des messages | Synchronisation. |
| M10-OD-09 | Modalités détaillées de clôture de synchronisation lorsque certains événements sont rejetés ou en attente, dans le respect de l'obligation de résolution des incohérences avant confirmation de la réconciliation | Réconciliation et réouverture distante. |
| M10-OD-10 | Contrats avec prestataires de paiement, équipements automatisés d'encaissement et mécanismes de vérification des résultats | Intégration M03. |
| M10-OD-11 | Canaux et prestataires de notifications | Intégration M09. |
| M10-OD-12 | Compatibilité, versionnement et qualification des équipements multi-fournisseurs | NFR-INT-001. |
| M10-OD-13 | Politique de mise à jour des bornes et compatibilité des versions | Maintenabilité et interopérabilité. |
| M10-OD-14 | Référence temporelle, tolérance de dérive et représentation des horodatages | Cohérence temporelle centrale/locale. |
| M10-OD-15 | Diagnostic des incidents réseau et règles de signalement | Observabilité et maintenance. |
| M10-OD-16 | Politique de gestion des messages non reconnus, incomplets ou incompatibles | Résilience et sécurité. |

## 16. Limites de cette spécification

Aucun protocole, format définitif, fournisseur, mécanisme cryptographique, base de données, système de messagerie ou mode de déploiement n'est choisi.

Les comportements métier des modules propriétaires ne sont pas déplacés vers M10.

La borne conserve son rôle local et les capsules restent des équipements physiques pilotés indirectement via la borne.

M10 assure le transport des résultats des prestataires et équipements externes, sans devenir propriétaire des décisions métier relatives aux paiements, autorisations ou opérations locales.

## 17. Traçabilité

| Domaine | Références principales |
|---|---|
| Répartition central/local/capsules | DOC-00 §§6.7 et 7 ; DOC-01 §§7.1 à 7.4. |
| Interfaces et composants locaux | DOC-01 §§5.5 à 5.7 et §6. |
| Connectivité des stations | DOC-02 DMB-47 à DMB-49 ; DOC-03 FR-RES-001 et FR-RES-002. |
| Fonctionnement dégradé | DOC-01 §§7.5 et 7.6 ; DOC-02 DMB-43 à DMB-51 ; DOC-03 FR-RES-003 à FR-RES-010. |
| Paiements électroniques et espèces | DOC-02 DMB-17, DMB-23 et DMB-24 ; DOC-03 FR-FIN-006 à FR-FIN-011. |
| Autorisations locales et centrales | DOC-01 §§5.6, 5.7 et 7.5 ; DOC-02 DMB-25, DMB-45 et DMB-46 ; DOC-03 FR-RES-004 et FR-RES-006. |
| Notifications | DOC-02 DMB-40 à DMB-42 ; DOC-03 FR-GOV-006 à FR-GOV-008. |
| Urgences et sécurité des personnes | DOC-02 DMB-52 à DMB-57 ; DOC-03 FR-SAF-001 à FR-SAF-006. |
| Interopérabilité et dépendances | DOC-04 NFR-INT-001 et NFR-INT-002. |
| Intégrité et reprises | DOC-04 NFR-REL-001 à NFR-REL-003. |
| Disponibilité et dégradation | DOC-04 NFR-AVL-001 à NFR-AVL-004. |
| Modularité, configuration et diagnostic | DOC-04 NFR-MAINT-001 à NFR-MAINT-003. |

## 18. Points de revue proposés

La revue de M10 a vérifié en priorité :

- que M10 ne prend aucune décision métier à la place des modules propriétaires ;
- que la borne reste l'intermédiaire entre le central et les équipements des capsules ;
- que l'accusé de réception technique ne vaut pas confirmation métier ;
- que les résultats techniques des équipements automatisés d'encaissement sont transmis à M03 sans validation financière par M10 ;
- que les autorisations produites localement en mode dégradé sont remontées vers M04 après reconnexion ;
- que la réconciliation est pilotée par les modules propriétaires et non résolue arbitrairement par M10 ;
- que les événements requis non intégrés ou les incohérences non résolues empêchent la confirmation de fin de synchronisation ;
- que la station ne redevient pas éligible aux réservations distantes avant confirmation de synchronisation et de réconciliation ;
- que les prestataires de paiement et notification sont intégrés sans transférer à M10 les règles métier de M03 et M09 ;
- que les opérations locales autorisées restent possibles en cas de coupure centrale ;
- que les événements transmis conservent leur origine et leur traçabilité.

Les précisions issues de cette revue sont intégrées dans la présente version. Les paramètres qui restent à définir sont conservés dans le registre de la section 15.

## 19. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M10 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 31/12/2026 | Clarification de l'intégration des équipements automatisés d'encaissement ; ajout du routage des autorisations produites localement vers M04 après reconnexion ; précision des conditions de clôture de synchronisation et de réconciliation ; revue générale et validation du document. | VALIDATED |

**Statut du document : VALIDATED — VERSION 1.0.**

**Fin du document — `DEC_IMP_002_M10.md`**
