# DEC_IMP_002_M05 — Spécification détaillée du module M05

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M05 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M05 Gestion de l'exploitation technique des capsules |
| Version | 1.0 |
| Statut | VALIDATED |
| Date | 30 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` |
| Module concerné | M05 — Gestion de l'exploitation technique des capsules |

## 1. Objet

Le présent document approfondit exclusivement M05 et décrit comment la plateforme centrale traite les états techniques, anomalies, incidents, nettoyages, maintenances et rétablissements des capsules. Il précise les opérations, contrôles, résultats, erreurs et interactions nécessaires à une future conception et implémentation, sans choisir de technologie.

## 2. Références et autorité documentaire

| Référence | Portée utilisée |
|---|---|
| DOC-00 | §§ 6.2, 6.8 et 6.9 : états capsules, nettoyage, maintenance et incidents. |
| DOC-01 | §§ 5.2, 5.8, 7.1-7.4 et 7.6 : capsules, rôle central/local et défaillances. |
| DOC-02 | DMB-09, DMB-10, DMB-30 à DMB-34, DMB-50, DMB-51 et DMB-57. |
| DOC-03 | § 7.4 FR-OPS-001 à FR-OPS-008 et § 7.7 FR-SAF-001 à FR-SAF-006. |
| DOC-04 | NFR-AVL-003/004, NFR-REL-001/002, NFR-INT-001/002 et NFR-MAINT-001/002. |
| DEC_IMP_002 | § 4 M05 et §§ 5-6. |
| DEC_IMP_002_M01 | Référentiel station/capsule/équipement et rattachements. |
| DEC_IMP_002_M02 | Disponibilité commerciale, fin effective des sessions et cycle de client. |

## 3. Responsabilité et frontière de M05

**Responsabilité :** M05 est propriétaire du suivi métier de l'état technique et opérationnel des capsules, des anomalies et incidents, des processus de nettoyage/vérification, des maintenances et du rétablissement de la disponibilité technique. Il fournit à M02 les indisponibilités qui affectent la disponibilité commerciale.

### 3.1 Périmètre inclus

- réception et suivi des états techniques remontés ;
- signalement d'anomalies et mise en indisponibilité temporaire ;
- registre central des incidents ;
- rétablissement après incident selon les contrôles requis ;
- planification et suivi de la maintenance préventive ;
- enregistrement des interventions correctives/préventives ;
- déclenchement et suivi du nettoyage/vérification post-occupation ;
- indisponibilité après évacuation et vérification avant réouverture ;
- fourniture à M02 des informations techniques nécessaires au calcul commercial.

### 3.2 Éléments exclus

- identité et rattachement des stations/capsules/équipements : M01 ;
- réservations, sessions et disponibilité commerciale : M02 ;
- transport des événements et communications : M10 ;
- exécution physique du nettoyage et réparation : personnel et équipements ;
- habilitations professionnelles et permissions informatiques : M07/M08 ;
- alertes transversales et tableaux de bord : M09.

### 3.3 Frontières obligatoires

- M05 est propriétaire du statut métier de l'incident, de la maintenance et du nettoyage ; M10 transporte les états et événements.
- M01 fournit l'identité de l'équipement ; M05 ne crée pas une identité concurrente.
- M05 gère l'état technique/opérationnel ; M02 combine cette information avec les réservations et sessions pour la disponibilité commerciale.
- La clôture administrative d'une intervention ne remet pas automatiquement une capsule en disponibilité commerciale.
- Une déclaration humaine ne remplace pas un résultat technique lorsque la tâche exige une preuve d'équipement.

## 4. Organisation interne proposée

| Sous-domaine | Responsabilité |
|---|---|
| M05.1 — État technique et indisponibilités | États et restrictions techniques reçus ou déclarés. |
| M05.2 — Incidents et anomalies | Enregistrer, qualifier, suivre et clôturer les incidents. |
| M05.3 — Nettoyage et vérification | Processus post-occupation et étapes obligatoires. |
| M05.4 — Maintenance préventive | Calendriers, échéances, alertes et indisponibilités programmées. |
| M05.5 — Maintenance corrective et rétablissement | Interventions, contrôles et vérification avant rétablissement. |
| M05.6 — Événements de sécurité/évacuation | Indisponibilité et vérification obligatoire avant réouverture. |

## 5. Concepts fonctionnels

- **État technique :** état connu d'une capsule ou d'un équipement, distinct de la disponibilité commerciale.
- **Indisponibilité :** restriction liée à un incident, nettoyage, maintenance ou autre situation documentée.
- **Incident :** événement identifié, qualifié, suivi et conservé au registre central.
- **Intervention :** action corrective/préventive tracée sur un équipement.
- **Processus post-occupation :** nettoyage et vérification après fin effective de l'occupation.
- **Rétablissement :** retour à un état technique autorisé après les contrôles requis.

## 6. Réception et traitement des états techniques

1. M10 transmet à M05 un état ou événement provenant de la borne/capsule, avec son origine, sa station, son équipement et l'horodatage disponibles.
2. M05 vérifie que la station et l'équipement sont identifiés dans M01.
3. M05 confronte l'événement au dernier état connu et aux incidents/interventions en cours.
4. Il enregistre l'information en distinguant les données confirmées, les déclarations humaines et les informations incertaines lorsque la source ne permet pas de conclure.
5. Si l'information entraîne une restriction, M05 crée ou actualise l'indisponibilité correspondante.
6. M05 informe M02 de l'effet sur l'éligibilité technique ; M09 reçoit les événements utiles à la supervision.

M05 ne doit pas inventer un état technique lorsque la communication est perdue. L'absence de donnée récente est différente d'un état fonctionnel confirmé.

## 7. Signalement d'anomalie et mise en indisponibilité

1. Un opérateur ou une source technique signale une anomalie liée à une capsule ou un équipement.
2. M05 vérifie le rattachement à M01 et l'identité de l'auteur ou du système source.
3. Il enregistre un incident avec identifiant, origine, date/heure, station, capsule/équipement, nature et gravité disponible.
4. Lorsqu'une anomalie peut affecter la sécurité, le fonctionnement ou l'utilisation normale, M05 permet une mise en indisponibilité temporaire sans autorisation préalable du chef de station (DMB-30).
5. M05 communique à M02 la restriction pour empêcher de nouvelles affectations incompatibles.
6. M09 reçoit l'événement pour alerte et supervision.

Le droit de mettre hors service ne donne pas automatiquement le droit de remettre en service. La levée d'indisponibilité suit une procédure distincte.

## 8. Registre des incidents

Chaque incident doit comporter les informations prévues par DMB-32 et FR-OPS-002 : identifiant unique, station, capsule ou équipement, date/heure de détection, nature, gravité, origine (automatique ou humaine), interventions, responsable de traitement, résultat final et date/heure de résolution.

Déroulement proposé :
1. création à partir d'une détection ou d'un signalement ;
2. qualification initiale et rattachement à l'équipement ;
3. évaluation de l'impact sur l'état technique et la disponibilité ;
4. suivi du responsable de traitement ;
5. association des interventions, contrôles et justificatifs ;
6. actualisation progressive de la résolution ;
7. clôture lorsque les conditions requises sont satisfaites ;
8. conservation de l'historique après clôture.

Une correction ne supprime pas l'événement initial ; elle est tracée et conserve l'historique.

## 9. Rétablissement après incident

### 9.1 Anomalie simple

1. M05 identifie que l'incident appartient à une catégorie autorisant le rétablissement automatique, selon les critères à définir.
2. Il vérifie que les contrôles techniques requis ont été effectués.
3. Il vérifie les résultats et leur conformité.
4. Si les contrôles sont satisfaisants, M05 enregistre le rétablissement et actualise l'incident.
5. Il informe M02 du nouvel état d'éligibilité.

Une simple sélection manuelle par un opérateur ne suffit pas à rétablir la disponibilité (DMB-31, FR-OPS-003).

### 9.2 Panne nécessitant une intervention

1. M05 crée ou associe une intervention corrective à l'incident.
2. L'intervention est réalisée par un technicien possédant les habilitations professionnelles requises, vérifiées avec M07 ; les permissions applicatives sont contrôlées via M08.
3. M05 enregistre l'équipement, le type et motif, le début, le responsable, les travaux, les pièces remplacées si pertinent et le résultat.
4. Le technicien enregistre la fin de ses travaux et clôture l'intervention réalisée.
5. M05 vérifie la résolution de panne et le bon fonctionnement de l'équipement.
6. Si les conditions sont satisfaites, M05 enregistre le rétablissement technique.
7. Il informe M02 ; la disponibilité commerciale est recalculée par M02.

La clôture administrative de l'intervention ne déclenche pas automatiquement une remise en disponibilité commerciale (FR-OPS-004/006).

## 10. Nettoyage et vérification après occupation

### 10.1 Déclenchement

Le processus post-occupation intervient après la fin effective de l'occupation, pas à la seule expiration de la durée réservée ou de l'autorisation. M02 fournit l'événement métier de fin effective ; la source fiable de cet événement doit être convenue avec M10 et les équipements locaux.

### 10.2 Déroulement

1. M05 reçoit et vérifie l'événement de fin effective rattaché à une session et une capsule.
2. Il crée le processus de nettoyage/vérification correspondant.
3. Il communique l'indisponibilité à M02 ; la capsule n'est pas proposée pendant le processus.
4. Les tâches/étapes sont suivies avec M06 pour leur attribution et leur cycle de vie.
5. M05 reçoit les preuves ou résultats exigés selon la nature de la tâche.
6. Il vérifie que toutes les étapes obligatoires sont achevées et conformes.
7. Il enregistre la clôture et l'état technique résultant.
8. Il informe M02, qui réévalue la disponibilité commerciale.

Un résultat absent, incomplet ou non conforme maintient l'indisponibilité. Une simple déclaration « terminé » ne remplace pas un contrôle technique requis (DMB-10, FR-OPS-007/008, DMB-65).

## 11. Maintenance préventive

1. L'administration centrale habilitée définit les calendriers et fréquences applicables à chaque capsule ou équipement.
2. M05 vérifie la cible via M01 et enregistre les paramètres, leur version, origine et périmètre.
3. M05 calcule les échéances à partir de la configuration approuvée.
4. Il déclenche les alertes nécessaires via M09.
5. Il suit les opérations prévues et réalisées.
6. Si une période d'indisponibilité est requise, M05 la communique à M02 pour exclusion des disponibilités commerciales.
7. Les contrôles et interventions sont historisés.

Les calendriers et fréquences exacts restent des paramètres à spécifier (DMB-33, FR-OPS-005).

## 12. Évacuation et réouverture

Après toute évacuation, la capsule devient indisponible et subit une vérification avant remise en service, quelle que soit la cause. M05 conserve les résultats et déclenche une intervention si une anomalie le nécessite. La clôture d'une alerte par M09 ne suffit pas à remettre la capsule en service ; M05 exige les contrôles prévus par DMB-57 et FR-SAF-006.

Les dispositifs matériels de sortie et d'alerte ne sont pas réalisés par M05. La sortie physique d'urgence demeure indépendante du logiciel.

## 13. Disponibilité technique et relation avec M02

M05 fournit les états techniques, incidents, indisponibilités, nettoyages, maintenances et informations de communication connues. M02 combine ces données avec les réservations, sessions et immobilisations pour calculer la disponibilité commerciale sur une période précise.

Une capsule techniquement opérationnelle peut rester commercialement indisponible, notamment parce qu'elle est réservée ou en nettoyage. M05 ne calcule pas la disponibilité commerciale.

## 14. Interactions

| Interlocuteur | Échanges | Frontière |
|---|---|---|
| M01 | Identité et rattachements des stations/capsules/équipements. | M01 tient le référentiel. |
| M02 | Fin effective de session, éligibilité technique et restrictions. | M02 tient réservations/sessions et disponibilité commerciale. |
| M06 | Tâches de nettoyage, vérification et intervention. | M06 tient le cycle des tâches. |
| M07 | Identité du personnel, compétences et habilitations. | M07 tient les données RH. |
| M08 | Permissions informatiques des intervenants. | M08 tient les permissions. |
| M09 | Incidents, alertes, échéances et indicateurs. | M09 gère supervision et alertes. |
| M10 | États/événements terrain et résultats des contrôleurs. | M10 transporte les messages. |
| Borne/capsule | Détection et états disponibles. | Matériel et logiciel local externes à M05. |

## 15. Scénarios d'erreur

| Situation | Comportement attendu |
|---|---|
| Capsule/équipement inconnu | Ne pas rattacher arbitrairement ; signaler à M01/M10. |
| Perte de communication avec une capsule | Suspendre les nouvelles affectations de cette capsule ; ne pas suspendre automatiquement les autres. |
| Perte du dispositif de contrôle d'accès | Suspendre les nouveaux accès ; préserver la sortie de secours. |
| Signalement sans rattachement fiable | Garder en attente de qualification. |
| Contrôle technique absent ou non conforme | Maintenir l'indisponibilité. |
| Intervention clôturée sans vérification de bon fonctionnement | Ne pas rétablir la disponibilité. |
| Nettoyage incomplet | Maintenir l'indisponibilité et informer M02. |
| Événement technique retransmis | Prévenir la création d'un incident dupliqué non justifié. |
| Réouverture après évacuation sans contrôle | Refuser le rétablissement. |
| État ancien ou incertain | Le marquer comme tel, sans le présenter comme actuel et vérifié. |

## 16. Critères de vérification

- Un opérateur peut signaler une anomalie et mettre temporairement la capsule en indisponibilité sans autorisation préalable du chef de station.
- Chaque incident possède un identifiant et les informations requises ; il reste consultable après clôture.
- Les rétablissements simples exigent les contrôles techniques prévus.
- Les pannes nécessitant une intervention exigent un technicien habilité et une vérification du fonctionnement.
- Les échéances de maintenance sont calculées à partir de paramètres centraux.
- Le nettoyage est déclenché après fin effective d'occupation.
- La capsule reste indisponible jusqu'à achèvement et conformité des étapes obligatoires.
- Une évacuation impose une vérification avant réouverture.
- M02 reçoit les indisponibilités techniques sans transfert du calcul commercial à M05.
- Une défaillance isolée n'indisponibilise pas automatiquement les équipements indépendants.

## 17. Registre des points à décider

| Référence | Sujet ouvert | Conséquence | Référence liée |
|---|---|---|---|
| M05-P01 | Catalogue exact des états techniques et transitions | Normalisation des états. | DOC-00 §6.2 ; DOC-01 §5.2. |
| M05-P02 | Fraîcheur/qualité des données remontées | Distinguer état actuel, ancien ou incertain. | DOC-04 ; M10. |
| M05-P03 | Taxonomie de gravité et qualification des incidents | Routage et escalade. | DMB-30 à DMB-32. |
| M05-P04 | Catégories d'anomalies simples et contrôles automatiques requis | Rétablissement sans décision arbitraire. | DMB-31 ; FR-OPS-003. |
| M05-P05 | Catalogue des étapes/justificatifs de nettoyage | Clôture conforme. | DMB-10, DMB-65 ; FR-OPS-007/008. |
| M05-P06 | Calendriers/fréquences de maintenance par équipement | Planification. | DMB-33 ; FR-OPS-005. |
| M05-P07 | Périmètre des vérifications après évacuation | Conditions de réouverture. | DMB-57 ; FR-SAF-006. |
| M05-P08 | Délai de détection des états et défaillances locales | Comportement en dégradation. | DMB-50/51 ; NFR-AVL-003. |
| M05-P09 | Preuves techniques et capacités des équipements retenus | Qualification de l'intégration. | NFR-INT-001. |
| M05-P10 | Conservation des incidents, états et interventions | Historique et conformité. | DMB-32/34 ; DOC-04. |

## 18. Limites

M05 ne définit pas les procédures physiques de nettoyage/réparation, les capteurs, contrôleurs, protocoles ou modèles techniques des équipements. Il ne remplace ni M06 pour les tâches, ni M02 pour la disponibilité commerciale.

## 19. Traçabilité

| Référence | Couverture |
|---|---|
| DOC-00 §§6.2, 6.8, 6.9 | État des capsules, nettoyage, maintenance, incidents. |
| DOC-01 §§5.2, 5.8, 7.1-7.4, 7.6 | États, rôle central/local et défaillances. |
| DOC-02 DMB-09/10, DMB-30 à DMB-34 | Disponibilité, nettoyage, incident, rétablissement, maintenance. |
| DOC-02 DMB-50/51/57 | Défaillances locales et vérification après évacuation. |
| DOC-03 §7.4 FR-OPS-001 à FR-OPS-008 | Incidents, rétablissement, maintenance, nettoyage. |
| DOC-03 §7.7 FR-SAF-001 à FR-SAF-006 | Alertes et indisponibilité après évacuation. |
| DOC-04 NFR-AVL-003/004, NFR-REL-001/002, NFR-INT-001/002, NFR-MAINT-* | Défaillances, intégrité, interopérabilité et diagnostic. |
| DEC_IMP_002 §§4-6 | Frontières M01/M02/M05/M06/M09/M10. |

## 20. Conclusion de revue

La revue générale de cohérence avec les documents de référence validés n'a identifié aucune contradiction bloquante dans le périmètre de M05. Les responsabilités relatives aux états techniques, incidents, nettoyages, maintenances et rétablissements sont cohérentes avec la décomposition validée. La séparation entre le traitement métier de M05, la gestion des tâches par M06, le calcul de disponibilité commerciale par M02 et le transport des événements par M10 est préservée.

Les points M05-P01 à M05-P10 restent des paramètres ou décisions de conception à préciser. Ils ne constituent pas des blocages à la validation de la présente spécification logique.

## 21. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M05 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 30/12/2026 | Spécification examinée et validée après revue de cohérence ; aucune contradiction bloquante identifiée. | VALIDATED |

**Statut du document : VALIDATED.**

**Fin du document — `DEC_IMP_002_M05.md`**