# DEC_IMP_002_M03 — Spécification détaillée du module M03

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M03 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M03 Gestion commerciale et financière |
| Version | 1.0 |
| Statut | VALIDATED |
| Date | 30 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` |
| Module concerné | M03 — Gestion commerciale et financière |

## 1. Objet

Le présent document approfondit exclusivement M03. Il précise les traitements logiques du module, leur séquence d'exécution, leurs contrôles, leurs résultats, les situations d'erreur et les échanges avec les modules propriétaires des domaines associés. Il doit servir d'appui à la conception technique, au développement et aux tests après sélection des choix techniques.

Aucun langage, framework, fournisseur, API, protocole, modèle physique de données ou infrastructure n'est choisi ici.

## 2. Références et autorité documentaire

| Référence | Portée utilisée |
|---|---|
| DOC-00 | §§ 6.4, 6.5 et 7.1 : tarifs, paiements et responsabilités centrales. |
| DOC-01 | §§ 5.5, 7.1 et 7.4 : tarification, paiements, suivi central et répartition central/local. |
| DOC-02 | DMB-05, DMB-13 à DMB-24 ; DMB-43 à DMB-49. |
| DOC-03 | § 7.2 FR-FIN-001 à FR-FIN-016 ; § 7.1 FR-CLI-006 à FR-CLI-010 ; § 7.6 FR-RES-004 à FR-RES-008. |
| DOC-04 | NFR-PERF-001/002, NFR-REL-001/002, NFR-AVL-002/004, NFR-INT-002, exigences de sécurité, confidentialité et maintenabilité. |
| DEC_IMP_002 | § 4 M03 ; §§ 5-6 interfaces et séparation des responsabilités. |
| DEC_IMP_002_M02 | Cycle de réservation/session, demandes de tarif et paiement par M03. |

Les références validées restent normatives. La présente spécification ne crée pas de règle commerciale absente de DOC-02.

### 2.1 Convention de lecture

- **Règle établie :** obligation directement présente dans les documents validés.
- **Déroulement proposé :** séquence d'exécution destinée à rendre cette obligation exploitable par le logiciel ; à examiner en revue.
- **À décider :** paramètre ou cas laissé ouvert. Aucune valeur n'est imposée ici.

## 3. Responsabilité et frontière de M03

**Responsabilité :** M03 est propriétaire de la logique tarifaire et du suivi financier central : versions tarifaires, montants attendus, transactions, confirmations, remboursements et recettes.

### 3.1 Périmètre inclus

- administration centrale des formules et versions tarifaires ;
- sélection de la version applicable et calcul du montant ;
- conservation de la référence tarifaire d'une réservation ;
- création et suivi des demandes de paiement ;
- enregistrement des paiements par carte, QR Code, espèces par équipement automatisé ou espèces remises à un opérateur ;
- traitement des états confirmés, échoués, annulés ou en attente ;
- prévention des doubles paiements et doubles comptabilisations ;
- demandes et exécution de remboursements après décision requise ;
- calcul des recettes et rapprochement des informations financières.

### 3.2 Éléments exclus

- demande, réservation et session : M02 ;
- autorisation logique d'accès : M04 ;
- transport des échanges avec prestataires et équipements : M10 ;
- rapports, tableaux de bord et journal d'audit central : M09 ;
- comptage et détention physique des espèces : équipement et opérations humaines ;
- règles fiscales ou comptables non définies dans les documents validés.

### 3.3 Frontières obligatoires

- M02 fournit le contexte commercial ; M03 ne crée ni ne clôture la réservation ou la session.
- M03 est seul propriétaire de l'état financier confirmé ; M02 ne peut pas déduire la confirmation d'une simple initiation.
- M04 n'émet pas d'autorisation avant confirmation intégrale du paiement par M03.
- M10 transporte les requêtes/réponses externes ; il ne décide pas qu'un paiement est réussi.
- M09 présente les résultats ; il ne modifie pas les transactions sources.

## 4. Organisation interne proposée

| Sous-domaine | Responsabilité |
|---|---|
| M03.1 — Référentiel tarifaire | Formules, versions, dates d'effet, activation et désactivation. |
| M03.2 — Évaluation tarifaire | Sélection de la version applicable, calcul et justification du montant. |
| M03.3 — Orchestration des paiements | Création de demande, sélection du canal, suivi et rattachement à la prestation. |
| M03.4 — Transactions et confirmations | Vérification des résultats, état financier, incertitudes et historique. |
| M03.5 — Remboursements | Demandes, validation préalable, exécution et traçabilité. |
| M03.6 — Recettes et rapprochement | Calcul automatique, ventilation et comparaison avec les encaissements physiques. |

Cette décomposition est interne à M03 ; elle ne crée pas de nouveaux modules principaux ni de processus techniques imposés.

## 5. Concepts manipulés

- **Formule/version tarifaire :** règle commerciale centrale versionnée et datée.
- **Évaluation tarifaire :** résultat de l'application d'une version à une prestation et à des conditions données.
- **Demande de paiement :** sollicitation d'un montant pour une réservation/prestation.
- **Transaction :** enregistrement financier identifiable, associé à la prestation, au montant, au moyen, à la date/heure et à l'état.
- **Confirmation :** résultat effectif et vérifiable fourni par le canal compétent.
- **Demande de remboursement :** demande examinée séparément de son exécution.
- **Recette comptabilisée :** montant issu des transactions confirmées, distinct de l'encaisse physique.

## 6. Administration des tarifs

### 6.1 Création d'une formule

**Règles établies :** plusieurs modèles commerciaux sont possibles ; les formules sont administrées centralement ; la tarification est unifiée entre les stations ; toute modification crée une nouvelle version ; l'historique est conservé (DMB-13 à DMB-16 ; FR-FIN-001 à FR-FIN-004).

**Déroulement proposé :**
1. Un administrateur central habilité initie la création.
2. M03 vérifie que les paramètres requis par le modèle sont présents et cohérents.
3. M03 vérifie qu'aucune règle tarifaire propre à une station n'est introduite.
4. M03 crée une version identifiable et enregistre sa date/heure d'effet.
5. M03 conserve les versions antérieures sans les modifier ni les supprimer.
6. M03 confirme la création et rend la version consultable aux acteurs autorisés.

Une demande incomplète ou non autorisée est refusée sans altérer les versions existantes.

### 6.2 Modification, programmation et désactivation

1. M03 reçoit une demande de modification d'une formule existante.
2. Il vérifie l'autorité du demandeur et la formule ciblée.
3. Il crée une nouvelle version, sans modifier rétroactivement la version utilisée par les réservations existantes.
4. Il enregistre la date/heure d'effet demandée et vérifie les paramètres de programmation, dont les règles de conflit restent à préciser.
5. À la date d'effet, la nouvelle version devient la référence selon les règles approuvées.
6. Une désactivation n'efface jamais l'historique ni ne modifie rétroactivement le tarif d'une réservation payée.

### 6.3 Évaluation du tarif

1. M02 transmet la prestation, la station, la période, la durée et les éléments commerciaux nécessaires.
2. M03 vérifie la complétude et la validité des références, notamment avec M01 si nécessaire.
3. M03 sélectionne la version applicable à la date/heure concernée.
4. M03 applique la formule et produit le montant ainsi que la référence/version et les éléments permettant de justifier le calcul.
5. M03 retourne le résultat à M02. Cette réponse ne crée pas une réservation et ne vaut pas paiement.

Pour une immobilisation non payée, le prix reste garanti pendant sa durée. Après expiration/libération du créneau, une nouvelle demande est réévaluée. Pour une réservation payée, la référence tarifaire est figée et demeure applicable aux prolongations/transferts prévus par DMB-14.

## 7. Création et suivi d'un paiement

### 7.1 Préparation

1. M02 transmet à M03 la réservation/prestation, le montant évalué et les références nécessaires.
2. M03 vérifie que la demande est complète et qu'elle n'est pas déjà couverte par un paiement confirmé incompatible avec une nouvelle collecte.
3. M03 crée une transaction identifiable, rattachée à la prestation, et lui attribue un état initial approprié.
4. Pour un canal nécessitant un équipement ou service externe, M03 demande à M10 l'initiation technique.
5. M03 retourne à M02 la référence et l'état initial de la transaction.

Une transaction initiée n'est pas une transaction confirmée.

### 7.2 Paiement électronique

1. M03 prépare la demande correspondant au canal choisi (carte bancaire ou QR Code de paiement).
2. M10 transmet la demande au prestataire retenu.
3. M10 retourne la réponse et les références techniques à M03.
4. M03 vérifie la correspondance entre la réponse, la transaction attendue, la prestation, le montant et le canal.
5. M03 met à jour l'état financier uniquement si le résultat est effectif et vérifiable.
6. M03 informe M02 du résultat.

Une réponse absente, interrompue, contradictoire ou incertaine ne vaut ni confirmation ni échec : la transaction reste en attente conformément à DMB-24.

### 7.3 Espèces par équipement automatisé

1. M03 crée ou retrouve la transaction liée à la prestation.
2. M10 coordonne les échanges techniques avec l'équipement automatisé.
3. La confirmation n'est admise qu'après détection effective des espèces reçues par l'équipement et transmission du résultat.
4. M03 vérifie l'association à la transaction, au montant, à la station et à l'équipement.
5. M03 enregistre la confirmation et informe M02.

Une simple déclaration d'encaissement sans confirmation de l'équipement ne suffit pas.

### 7.4 Espèces remises directement à un opérateur

1. L'opérateur agit sous son propre compte RAHTI identifié.
2. M03 lui permet de retrouver la transaction correspondant à la demande du client.
3. L'opérateur enregistre la remise effective des espèces.
4. M03 conserve l'identité de l'opérateur, la station, la transaction, le montant et la date/heure.
5. M03 enregistre le résultat et en informe M02.

Le client reste le payeur. L'opérateur est l'intervenant qui enregistre l'encaissement ; il ne devient pas le payeur.

## 8. Confirmation, incertitude et intégrité

### 8.1 Contrôles du résultat

Pour toute transaction, M03 vérifie que le résultat provient du canal compétent, correspond à une transaction connue, porte sur le bon montant et la bonne prestation et n'a pas déjà produit le même effet financier. Il conserve l'historique des transactions confirmées, échouées et annulées.

### 8.2 Paiement en attente

1. M03 conserve l'état « en attente » lorsque le résultat réel n'est pas connu.
2. L'absence de réponse ou l'expiration d'un délai ne transforme pas l'attente en confirmation ou échec.
3. Avant une nouvelle tentative, M03 vérifie le résultat réel de la transaction existante auprès du canal compétent.
4. Les vérifications et la résolution sont tracées.
5. Aucun résultat en attente ne peut être transmis comme paiement intégral confirmé à M02 ou M04.

### 8.3 Paiement intégral

M03 ne transmet le résultat « paiement intégral confirmé » que lorsque toutes les sommes exigibles pour la prestation sont effectivement confirmées. M04 reste responsable de vérifier ce prérequis avant l'autorisation d'accès.

### 8.4 Retransmissions

Les demandes/réponses retransmises ne doivent pas créer une seconde transaction ni une seconde comptabilisation. M03 distingue une retransmission d'un paiement distinct. Les mécanismes précis d'identification et de reprise sont à définir avec M10 conformément à NFR-REL-001/002.

## 9. Remboursements

### 9.1 Demande et validation

1. M02 ou un acteur autorisé transmet la demande, son motif, les justificatifs disponibles et les références financières.
2. M03 vérifie l'existence de la transaction d'origine et conserve le dossier de demande.
3. Le chef de station examine et valide préalablement la demande conformément à DMB-20.
4. M03 conserve le motif, les justificatifs, la décision, l'identité du décideur et la date/heure.

Aucun remboursement n'est exécuté avant validation préalable. Les critères détaillés de force majeure et les justificatifs admissibles restent à formaliser (DMB-07, DMB-19, DMB-20).

### 9.2 Exécution

1. Après décision favorable, M03 prépare le remboursement total ou partiel lié à la transaction d'origine.
2. M10 transmet la demande au prestataire/canal compétent.
3. M03 marque l'exécution uniquement après confirmation effective du canal.
4. Il conserve la relation avec la transaction d'origine et l'historique du remboursement.
5. Il communique le résultat à M02 et M09.

Une demande refusée, échouée ou en attente reste traçable.

## 10. Recettes et rapprochement

1. M03 sélectionne les transactions confirmées de la période opérationnelle concernée.
2. Il calcule automatiquement les recettes quotidiennes.
3. Il ventile les recettes selon les dimensions prévues : station, moyen de paiement et, lorsque pertinent, opérateur ou équipement.
4. Il distingue les recettes issues des transactions des espèces physiquement présentes.
5. Les données de comptage/remise physique sont conservées séparément, selon une procédure qui reste à spécifier.
6. Les écarts entre montant théorique et montant physique sont identifiés sans altérer rétroactivement les transactions sources.
7. Les données agrégées sont mises à disposition de M09.

Le calcul quotidien ne requiert pas de visa humain systématique (DMB-21). La procédure détaillée de comptage physique reste ouverte.

## 11. Paiements locaux et reconnexion

Pendant une coupure centrale, les paiements locaux ne peuvent être confirmés que lorsque le résultat est effectivement vérifiable par le canal utilisé. Les espèces réellement reçues par un opérateur ou un équipement automatisé peuvent être enregistrées localement ; un paiement électronique dont le résultat demeure incertain reste en attente (DMB-43 à DMB-49, FR-RES-004 à FR-RES-008).

À la reconnexion :
1. M10 transmet les événements financiers locaux avec leur origine et leur station.
2. M03 confronte chaque événement aux transactions centrales et locales déjà connues.
3. Il reconnaît les retransmissions et prévient les doubles intégrations/comptabilisations.
4. Toute incohérence reste identifiable et soumise à traitement contrôlé.
5. M03 confirme l'intégration des événements financiers acceptés et informe M02/M09.

M03 ne décide pas seul du retour d'une station aux réservations distantes ; cette condition dépend de la synchronisation/réconciliation globale.

## 12. Interactions

| Interlocuteur | Échanges | Frontière |
|---|---|---|
| M02 | Contexte de prestation, évaluation tarifaire, demande et résultat de paiement, demande de remboursement. | M02 possède réservations et sessions. |
| M04 | Confirmation du paiement intégral. | M04 possède les autorisations. |
| M08 | Permission et périmètre de l'acteur. | M08 possède les permissions informatiques. |
| M09 | Transactions, alertes financières, recettes et agrégats. | M09 assure audit/reporting. |
| M10 | Initiation/réception/reprise des échanges externes et locaux. | M10 transporte ; M03 décide du résultat financier. |
| Prestataire de paiement | Demande et résultat de transaction/remboursement. | Service externe ; résultat à vérifier. |
| Équipement espèces | Détection et résultat du dépôt. | L'équipement détecte physiquement ; M03 enregistre le résultat métier. |

## 13. Scénarios d'erreur

| Situation | Comportement attendu |
|---|---|
| Formule tarifaire absente ou inactive | Ne pas produire un montant confirmé ; retourner une impossibilité à M02. |
| Modification tarifaire non autorisée | Refuser et tracer la tentative. |
| Tarif non déterminable pour la date demandée | Ne pas inventer de tarif ; signaler le point à résoudre. |
| Réponse prestataire absente ou incertaine | Maintenir le paiement en attente. |
| Réponse rattachée à une autre transaction ou à un autre montant | Ne pas l'appliquer ; signaler l'incohérence. |
| Résultat retransmis | Éviter une deuxième comptabilisation. |
| Nouvelle tentative alors qu'un paiement reste incertain | Vérifier d'abord le résultat réel de la transaction initiale. |
| Espèces déclarées sans confirmation du canal compétent | Ne pas confirmer le paiement. |
| Remboursement sans validation préalable | Ne pas exécuter. |
| Écart entre recettes comptabilisées et espèces physiques | Conserver les deux valeurs et signaler l'écart. |

## 14. Critères de vérification

- Les formules sont administrées centralement et leur modification crée une nouvelle version.
- Une prestation identique sous les mêmes conditions reçoit le même tarif dans toutes les stations.
- Le tarif payé reste figé conformément à DMB-14.
- Chaque transaction est traçable et rattachée à une prestation.
- Seul un résultat effectif et vérifiable entraîne la confirmation.
- Un paiement en attente ne provoque aucune autorisation d'accès.
- Le paiement intégral confirmé est distinct d'une simple initiation.
- Les répétitions ne créent ni doubles transactions ni doubles comptabilisations.
- Les remboursements exigent la validation préalable requise.
- Les recettes reposent sur les transactions confirmées et restent distinctes des espèces physiques.
- Les paiements locaux sont intégrés après coupure sans perte ni duplication.

## 15. Registre des points à décider

| Référence | Sujet ouvert | Conséquence | Référence liée |
|---|---|---|---|
| M03-P01 | Paramètres exacts des formules (unités, arrondis, limites, fractionnement) | Empêche de finaliser les calculs. | DMB-13 à DMB-16. |
| M03-P02 | Devise, précision monétaire et règle d'arrondi | Nécessaire aux montants. | Spécification financière. |
| M03-P03 | Tarification de périodes traversant une date d'effet | Nécessaire à la sélection de version. | DMB-14 à DMB-16. |
| M03-P04 | Délais et paramètres de paiement en attente/immobilisation | Nécessaire à la gestion des incertitudes. | DMB-08, DMB-24. |
| M03-P05 | Prestataires et preuves de confirmation retenus | Nécessaire à la qualification des paiements électroniques. | DMB-17, DMB-23, NFR-INT-002. |
| M03-P06 | Résolution des états externes contradictoires | Nécessaire au traitement des paiements incertains. | DMB-18, DMB-24, NFR-REL-001/002. |
| M03-P07 | Procédure de comptage/remise des espèces et responsables | Nécessaire au rapprochement physique. | DMB-21 à DMB-23. |
| M03-P08 | Définition et justificatifs de force majeure | Nécessaire aux reports/remboursements. | DMB-07, DMB-19, DMB-20. |
| M03-P09 | Durées de conservation financières | Nécessaire à l'archivage. | DMB-18, DOC-04. |
| M03-P10 | Compensation d'une opération partiellement exécutée | Nécessaire aux reprises. | NFR-REL-001/002. |

## 16. Limites

Le document ne fixe ni schéma physique de données, ni règles fiscales/comptables non définies, ni prestataires, ni API/protocoles, ni mécanismes cryptographiques. Il dépend de M02 pour le contexte commercial, de M08 pour les permissions, de M10 pour les échanges externes et de M04 pour la suite du processus d'accès.

## 17. Traçabilité

| Référence | Couverture |
|---|---|
| DOC-00 §§ 6.4-6.5, 7.1 | Tarification et paiements au niveau central. |
| DOC-01 §§ 5.5, 7.1, 7.4 | Calcul et suivi central, séparation central/local. |
| DOC-02 DMB-05, DMB-13 à DMB-24 | Payeur, tarifs, transactions, remboursements, recettes. |
| DOC-03 § 7.2 FR-FIN-001 à FR-FIN-016 | Exigences financières. |
| DOC-03 § 7.1 FR-CLI-006 à FR-CLI-010 | Dépendance de réservation/immobilisation à M02. |
| DOC-03 § 7.3 FR-ACC-001, FR-FIN-011 | Paiement intégral avant accès. |
| DOC-02 DMB-43 à DMB-49 ; DOC-03 § 7.6 FR-RES-004 à FR-RES-008 | Paiements locaux et intégration après coupure. |
| DOC-04 NFR-REL-001/002, NFR-INT-002, NFR-SEC-*, NFR-PRIV-* | Intégrité, répétitions, dépendances, sécurité/confidentialité. |
| DEC_IMP_002 §§ 4-6 | Responsabilité et frontières M03/M02/M04/M10. |

## 18. Conclusion de revue

La revue de cohérence de la présente spécification avec les responsabilités des modules associés, les règles métier validées et les exigences fonctionnelles financières n'a identifié aucun point bloquant.

Les points inscrits au registre M03-P01 à M03-P10 demeurent des paramètres ou décisions à préciser ultérieurement. Ils ne remettent pas en cause la validation de la présente spécification logique.

## 19. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M03 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 30/12/2026 | Version examinée et validée après revue de cohérence ; aucun point bloquant identifié. | VALIDATED |

**Statut du document : VALIDATED.**

**Fin du document — `DEC_IMP_002_M03.md`**