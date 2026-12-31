# DEC_IMP_002_M06 — Spécification détaillée du module M06

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M06 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M06 Gestion des opérations quotidiennes et des tâches |
| Version | 1.0 |
| Statut | VALIDATED |
| Date | 31 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` |
| Module concerné | M06 — Gestion des opérations quotidiennes et des tâches |

## 1. Objet

Le présent document approfondit exclusivement M06. Il précise la gestion des journées d'exploitation, des transmissions entre équipes, des tâches récurrentes ou ponctuelles, de leur attribution et de leur cycle de vie.

Il décrit le comportement logique attendu pour servir d'appui à la conception, au développement et aux tests ultérieurs, sans choisir de technologie.

## 2. Références et autorité documentaire

| Référence | Portée utilisée |
|---|---|
| DOC-00 | §§ 4.2, 5.4 et 6 : objectifs opérationnels, personnel et capacités du logiciel. |
| DOC-01 | §§ 5.8-5.10, 7.1-7.4 : nettoyage, maintenance, personnel et séparation central/local. |
| DOC-02 | DMB-58 à DMB-68 ; DMB-67 et DMB-80 pour les habilitations. |
| DOC-03 | § 7.8 FR-TASK-001 à FR-TASK-013 ; § 7.9 pour l'interface avec la gestion du personnel. |
| DOC-04 | NFR-REL-001/002, NFR-MAINT-001/002/003 et exigences transversales de sécurité et de traçabilité. |
| DEC_IMP_002 | § 4 M06 et §§ 5-6. |
| DEC_IMP_002_M05 | Incidents, nettoyage, maintenance et preuves techniques relevant de M05. |

## 3. Responsabilité et frontières de M06

**Responsabilité :** M06 organise et suit le travail opérationnel quotidien dans les stations, y compris les journées d'exploitation, les transmissions entre équipes et le cycle de vie des tâches.

### 3.1 Périmètre inclus

- ouverture et clôture des journées opérationnelles ;
- application des horaires de journée configurés centralement ;
- transmissions obligatoires entre équipes ;
- définition centrale des tâches communes et obligatoires, fréquences, échéances, priorités, compétences et preuves attendues ;
- génération des occurrences de tâches ;
- attribution locale et réattribution contrôlées ;
- suivi des états, retards, blocages, justificatifs et clôtures ;
- contrôle des conditions d'attribution et de réattribution au regard des habilitations professionnelles ;
- signalement des tâches obligatoires non réalisées à l'administration centrale ;
- événements à transmettre à M09 pour les alertes et rapports.

### 3.2 Éléments exclus

- dossiers administratifs, horaires individuels, pointages et habilitations professionnelles : M07 ;
- comptes et permissions informatiques : M08 ;
- traitement métier des incidents, interventions, états techniques et nettoyage : M05 ;
- calcul financier et gestion des recettes et transactions : M03 ;
- génération et transport des notifications transversales : M09/M10 ;
- exécution physique des tâches, réalisée par le personnel.

### 3.3 Frontières obligatoires

- M06 possède le cycle de vie des tâches et le suivi des journées opérationnelles.
- M07 fournit les informations relatives aux employés, à leurs affectations, à leur disponibilité et à leurs habilitations professionnelles.
- M08 contrôle séparément la permission de l'utilisateur d'effectuer une action dans RAHTI.
- M05 est propriétaire de l'incident, de l'intervention, de l'état technique et du processus de nettoyage ; M06 gère les tâches d'exécution éventuellement créées pour ces processus.
- M09 produit et diffuse les alertes ; M06 fournit les événements déclencheurs et leurs informations.
- M10 assure le transport et la coordination des événements techniques entre les composants ; il ne se substitue pas à M05 pour la responsabilité métier des états techniques.

## 4. Organisation interne proposée

| Sous-domaine | Responsabilité |
|---|---|
| M06.1 — Journée d'exploitation | Configuration appliquée, ouverture, clôture et bilan par station. |
| M06.2 — Transmission entre équipes | Saisie, consultation, prise en compte et historique des transmissions. |
| M06.3 — Catalogue de tâches | Définitions centrales, fréquences, échéances, priorités et preuves requises. |
| M06.4 — Planification et attribution | Génération des occurrences, attribution et réattribution. |
| M06.5 — Exécution et cycle de vie | États, retards, blocages, justificatifs et clôture. |
| M06.6 — Contrôle et suivi | Habilitations, tâches obligatoires, priorités et événements à superviser. |

## 5. Concepts fonctionnels

- **Journée d'exploitation :** période de référence opérationnelle d'une station, définie par une heure de début et une heure de clôture ; elle peut traverser minuit.
- **Transmission :** compte rendu de passation entre équipe sortante et équipe entrante.
- **Définition de tâche :** règle centrale décrivant une tâche, son déclencheur, sa fréquence, son échéance, sa priorité, les compétences et habilitations requises ainsi que les justificatifs attendus.
- **Occurrence de tâche :** exécution attendue d'une définition pour une station, une capsule, une période ou un événement.
- **Affectation :** attribution d'une occurrence à un employé disposant des habilitations nécessaires.
- **Justificatif :** preuve adaptée à la nature de la tâche.
- **Retard :** situation détectée automatiquement lorsque l'échéance est dépassée sans que la tâche soit terminée. Le retard doit rester identifiable indépendamment de l'état d'avancement ; sa représentation comme état distinct ou indicateur associé reste à préciser conformément à DMB-64 et FR-TASK-008.
- **Priorité :** niveau d'importance attribué à une tâche parmi les quatre niveaux métier : critique, haute, normale et basse.

## 6. Configuration et cycle de la journée d'exploitation

### 6.1 Configuration centrale

L'administration centrale définit pour chaque station l'heure de début et l'heure de clôture de sa journée opérationnelle (DMB-59).

M06 conserve la configuration, son périmètre et sa période d'effet.

Les modifications sont soumises aux permissions de M08 et à la gestion contrôlée des paramètres de DOC-04.

Les opérations réalisées dans la station doivent être rattachées à la journée opérationnelle correspondante, conformément aux horaires configurés, indépendamment du simple changement de date à minuit.

### 6.2 Ouverture automatique ou intervention manuelle

1. À l'heure configurée, M06 déclenche automatiquement la procédure d'ouverture de la station.
2. Il enregistre le début de la journée et crée le contexte opérationnel correspondant.
3. Il recueille les états opérationnels connus des capsules auprès de M05, M10 assurant le transport des événements techniques nécessaires.
4. Il recense auprès de M05 les incidents non résolus et les opérations de maintenance en cours.
5. Il recense auprès de M02 les réservations et sessions actives.
6. Il enregistre le résultat des vérifications et les situations nécessitant une intervention.
7. Il transmet le résultat au chef de station via M09.

Le chef de station peut intervenir manuellement lorsque la situation l'exige.

Toute intervention manuelle doit obligatoirement :

- être effectuée par un membre du personnel disposant des habilitations requises ;
- comporter un motif justifiant l'intervention ;
- être associée à l'identité de son auteur ;
- être horodatée ;
- être conservée dans l'historique des opérations.

Les permissions applicatives nécessaires sont contrôlées séparément par M08.

Une intervention manuelle ne peut pas contourner les contrôles métier ou les exigences de sécurité.

### 6.3 Clôture de journée

1. À l'heure configurée, M06 déclenche automatiquement la procédure de clôture.
2. Il sollicite M03 pour obtenir les résultats financiers nécessaires au bilan quotidien, notamment le calcul des recettes de la journée.
3. Il recense auprès de M02 les réservations encore actives et les sessions clients en cours.
4. Il recense auprès de M05 les incidents non résolus et les opérations de maintenance en cours.
5. Il rassemble les tâches ouvertes, les retards et les transmissions en attente.
6. Il conserve les événements et opérations enregistrés durant la journée.
7. Il établit et enregistre le bilan quotidien de la station.
8. Il rend le bilan consultable aux utilisateurs autorisés et informe le chef de station des résultats et anomalies.

Le calcul des recettes relève de M03. M06 assure leur intégration dans le bilan quotidien sans se substituer au domaine financier.

La clôture ne doit jamais interrompre une session client en cours, ni modifier artificiellement son état ou ses conditions d'utilisation (DMB-58/59).

Les règles de rattachement des événements lorsque la journée traverse minuit doivent être définies sans modifier le principe de continuité des sessions clients.

## 7. Transmission obligatoire entre équipes

1. Chaque changement d'équipe dans une station déclenche ou exige une transmission obligatoire.
2. M06 identifie les membres du personnel sortant et entrant à partir des informations fournies par M07.
3. Il prépare le contexte opérationnel comprenant notamment :
   - les capsules occupées ou indisponibles ;
   - les incidents non résolus ;
   - les opérations de maintenance en cours ;
   - les tâches et opérations non terminées ;
   - les observations utiles à la continuité de l'exploitation.
4. L'équipe sortante complète les informations relevant de son observation.
5. M06 enregistre l'identification des intervenants, la date, l'heure et le contenu de la transmission.
6. L'équipe entrante peut consulter les informations transmises.
7. La prise en compte de la transmission est enregistrée selon la procédure retenue.
8. L'historique demeure conservé et accessible selon les permissions de M08.

La transmission ne clôture pas les tâches ou incidents. Elle assure la continuité de l'information et conserve les responsabilités des intervenants ainsi que l'état des opérations au moment de la relève (DMB-61).

## 8. Définition et génération des tâches

### 8.1 Définition centrale

L'administration centrale définit les tâches communes et obligatoires, leurs fréquences, échéances, priorités, compétences et habilitations requises ainsi que les justificatifs attendus (DMB-63, DMB-65, DMB-68).

1. Un administrateur central habilité soumet une définition ou une modification.
2. M06 vérifie la complétude de la définition et son périmètre d'application.
3. M06 conserve la version de la définition, son auteur et sa date d'effet.
4. M06 empêche une définition ou une intervention locale de supprimer ou contourner une tâche obligatoire définie centralement.
5. La définition est rendue applicable aux stations selon sa portée.
6. Les priorités des tâches obligatoires définies centralement sont appliquées conformément aux règles de gestion des priorités.

### 8.2 Génération d'une occurrence

Une tâche peut être récurrente, déclenchée par une échéance ou créée ponctuellement dans le périmètre autorisé du chef de station.

1. M06 identifie le déclencheur : calendrier, événement métier ou création ponctuelle autorisée.
2. Il vérifie que la tâche s'applique à la station et à la période concernées.
3. Il crée une occurrence identifiable avec priorité, échéance, prérequis et justificatif attendu.
4. Il rattache les références d'équipement, d'incident, de nettoyage ou d'opération lorsque pertinentes via M01/M05.
5. Il place l'occurrence dans son état initial.

Les tâches couvrent notamment les capsules, le nettoyage, la maintenance, l'exploitation, la sécurité et les opérations financières (DMB-62).

Une tâche exigeant un contrôle automatique ne peut pas être clôturée par une simple déclaration humaine.

## 9. Attribution et réattribution

1. Le chef de station consulte les tâches à attribuer dans son périmètre.
2. Il choisit un employé dont la disponibilité et l'affectation sont fournies par M07.
3. M06 vérifie que l'employé relève de la station ou possède une affectation compatible.
4. M06 vérifie auprès de M07 les habilitations professionnelles nécessaires.
5. Le contrôle tient compte de la compatibilité des habilitations, de leur validité à la date de l'attribution, ainsi que de leur éventuelle expiration ou révocation.
6. Une habilitation absente, expirée ou révoquée entraîne le refus de l'attribution lorsqu'elle est requise pour la tâche.
7. M06 vérifie séparément via M08 que l'acteur possède la permission applicative d'effectuer l'attribution.
8. Si toutes les conditions sont satisfaites, M06 enregistre l'attribution, son auteur, l'employé concerné et la date/heure.
9. Une tâche non réalisée peut être réattribuée à un autre employé habilité par le chef de station.
10. L'attribution initiale, les réattributions, leurs auteurs, les dates et les motifs éventuels restent historisés.

Une tâche obligatoire centrale ne peut pas être supprimée localement.

Un opérateur ne peut pas librement rétrograder une tâche critique.

Les contrôles d'habilitation s'appliquent également aux réattributions.

## 10. Exécution, états et justificatifs

### 10.1 Cycle de vie

Les états métier retenus dans DMB-64 sont :

- à attribuer ;
- à effectuer ;
- en cours ;
- en attente ;
- bloquée ;
- terminée ;
- en retard.

Toute modification d'état est horodatée et associée à son auteur.

Le retard doit rester identifiable même lorsque la tâche conserve un état d'avancement tel que « en cours » ou « bloquée ».

La représentation du retard comme état distinct ou comme indicateur associé à l'état d'avancement reste à préciser lors de la conception fonctionnelle détaillée.

Les transitions peuvent être adaptées à la nature de la tâche, mais ne doivent pas contourner les preuves requises.

Une tâche terminée conserve son historique.

### 10.2 Tâches bloquées ou en attente

Une tâche bloquée comporte obligatoirement un motif.

M06 conserve :

- le motif du blocage ;
- l'état précédent ;
- l'auteur du changement ;
- la date et l'heure du changement.

Une tâche en attente ne peut pas être considérée comme terminée.

Les tâches bloquées restent identifiables et leur motif demeure consultable.

### 10.3 Justificatifs et clôture

1. L'employé soumet le résultat de la tâche et les justificatifs prévus dans sa définition.
2. M06 vérifie la présence et le type de preuve requis.
3. Pour une tâche exigeant un résultat technique, M06 attend la preuve provenant de M05/M10 ou de l'équipement compétent.
4. Une simple déclaration humaine ne peut pas remplacer un résultat technique obligatoire.
5. Si les exigences sont satisfaites, M06 passe la tâche à terminée et conserve la trace.
6. Si une preuve obligatoire manque ou n'est pas conforme, la clôture est refusée et la tâche demeure non terminée.

Le justificatif est rattaché à la tâche concernée et conservé dans son historique.

### 10.4 Retards et priorités

M06 détecte automatiquement les échéances dépassées lorsqu'une tâche n'est pas terminée.

Le dépassement déclenche les comportements suivants :

- la tâche est identifiée comme étant en retard ;
- le chef de station reçoit une alerte ;
- les tâches obligatoires non réalisées sont signalées à l'administration centrale ;
- la tâche conserve son état réel d'avancement ;
- une tâche en retard n'est pas automatiquement considérée comme abandonnée ou annulée.

Les tâches utilisent quatre niveaux de priorité :

1. Critique ;
2. Haute ;
3. Normale ;
4. Basse.

Les priorités des tâches obligatoires peuvent être définies centralement.

Le chef de station peut ajuster les priorités locales dans les limites autorisées par l'administration centrale.

Les tâches critiques et hautes déclenchent des alertes immédiates aux responsables concernés.

Toute modification de priorité est enregistrée dans l'historique avec :

- l'identité de l'auteur ;
- la date et l'heure ;
- la valeur précédente ;
- la nouvelle valeur.

Un opérateur ne peut pas rétrograder librement une tâche critique.

## 11. Interactions avec les autres modules

| Module | Informations reçues/fournies | Frontière |
|---|---|---|
| M01 | Références station, capsule et équipement. | M01 tient le référentiel. |
| M02 | Réservations et sessions actives, contexte d'occupation. | M02 tient le cycle client. |
| M03 | Résultats financiers et recettes calculées pour le bilan quotidien. | M03 tient les transactions et le calcul financier. |
| M05 | Incidents, indisponibilités, maintenance, nettoyage et contrôles techniques. | M05 tient les processus techniques et leurs états métier. |
| M07 | Employés, affectations, disponibilités et habilitations professionnelles. | M07 tient les données RH et les habilitations professionnelles. |
| M08 | Permissions de l'acteur qui crée, attribue ou intervient manuellement. | M08 tient les permissions informatiques. |
| M09 | Journées, tâches en retard, bloquées ou critiques, transmissions et événements de suivi. | M09 produit les alertes et le reporting. |
| M10 | Transport et coordination des événements techniques nécessaires au suivi. | M10 assure les communications entre composants sans se substituer aux modules propriétaires des données métier. |

## 12. Scénarios d'erreur

| Situation | Comportement attendu |
|---|---|
| Horaires de journée absents ou incohérents | Ne pas inventer une heure ; signaler l'anomalie de configuration. |
| Capsule ou état inconnu à l'ouverture | Signaler l'information manquante ; ne pas présumer l'équipement opérationnel. |
| Session active à la clôture | Conserver la session active ; ne pas l'interrompre. |
| Transmission d'équipe incomplète | La laisser incomplète et signaler les éléments manquants. |
| Tâche obligatoire supprimée localement | Refuser la suppression ou le contournement. |
| Employé sans habilitation valide | Refuser l'attribution ou la réattribution concernée. |
| Attribution hors périmètre | Refuser. |
| Justificatif technique absent | Refuser la clôture de la tâche. |
| Tâche bloquée sans motif | Refuser la transition. |
| Tâche en retard | Conserver l'état d'avancement, identifier le retard et déclencher les signalements prévus. |
| Tâche obligatoire non réalisée | Signaler la situation à l'administration centrale. |
| Rétrogradation non autorisée d'une priorité critique | Refuser la modification. |
| Intervention manuelle sans habilitation, motif ou identification | Refuser l'intervention. |

## 13. Critères de vérification

- L'ouverture et la clôture sont déclenchées selon les horaires configurés et horodatées.
- La clôture n'interrompt jamais une session client en cours.
- Les recettes du bilan quotidien proviennent du domaine financier M03.
- Une transmission conserve les équipes, les horodatages, les intervenants et les situations transmises.
- Les tâches centrales obligatoires ne peuvent être supprimées ou contournées localement.
- L'attribution et la réattribution vérifient séparément les habilitations professionnelles et les permissions logicielles.
- Les habilitations expirées ou révoquées ne permettent pas une attribution incompatible.
- Les états et transitions des tâches sont tracés.
- Les retards sont détectés automatiquement et signalés au chef de station.
- Les tâches obligatoires non réalisées sont signalées à l'administration centrale.
- Une tâche exigeant une preuve technique ne peut pas être clôturée sur simple déclaration.
- Les réattributions préservent l'historique initial, les auteurs, les dates et les motifs éventuels.
- Les quatre niveaux de priorité métier sont pris en charge.
- Les tâches critiques et hautes déclenchent les alertes immédiates prévues.
- Les modifications de priorité sont historisées.
- Un opérateur ne peut pas rétrograder librement une tâche critique.

## 14. Registre des points à décider

| Référence | Sujet ouvert | Conséquence | Référence liée |
|---|---|---|---|
| M06-P01 | Retard : état distinct ou indicateur associé à l'état d'avancement. | Affecte le cycle et les vues, sans remettre en cause l'identification obligatoire du retard. | DMB-64 ; FR-TASK-008. |
| M06-P02 | Catalogue complet des tâches centrales obligatoires et récurrentes. | Paramétrage initial. | DMB-62/63. |
| M06-P03 | Transitions autorisées par type de tâche. | Contrôle des cycles variables. | DMB-64. |
| M06-P04 | Contenu obligatoire et modalités de prise en compte de la transmission. | Clôture et validation de relève. | DMB-61. |
| M06-P05 | Seuils et règles complémentaires de retard et d'alerte. | Déclenchement prévisible. | DMB-64/66/68. |
| M06-P06 | Types de justificatifs et critères de conformité par tâche. | Clôture vérifiable. | DMB-65. |
| M06-P07 | Règles locales de création de tâches ponctuelles. | Périmètre du chef de station. | DMB-63. |
| M06-P08 | Réattribution à la suite d'une suspension ou d'un départ. | Gestion des tâches actives. | DMB-79. |
| M06-P09 | Rattachement des événements aux journées traversant minuit. | Bilans et périodes. | DMB-58/59. |

## 15. Limites

M06 ne gère ni les données RH ni les incidents techniques comme domaine métier et n'exécute pas physiquement les tâches.

Les justificatifs techniques particuliers, paramètres et règles non décidés restent à spécifier.

Les points du registre de la section 14 ne remettent pas en cause les règles métier déjà validées. Ils identifient les précisions nécessaires aux étapes ultérieures de conception.

## 16. Traçabilité

| Référence | Couverture |
|---|---|
| DOC-02 DMB-58 à DMB-60 | Journée, ouverture, clôture et configuration des horaires. |
| DOC-02 DMB-61 | Transmission entre équipes. |
| DOC-02 DMB-62/63 | Définition, création et attribution des tâches. |
| DOC-02 DMB-64 | Cycle de vie et retards. |
| DOC-02 DMB-65 | Justificatifs et clôture. |
| DOC-02 DMB-66 | Retards, tâches non réalisées et réattributions. |
| DOC-02 DMB-67/80 | Habilitations professionnelles et contrôles d'attribution via M07. |
| DOC-02 DMB-68 | Priorités et règles de modification. |
| DOC-03 § 7.8 FR-TASK-001 à FR-TASK-013 | Exigences fonctionnelles du module M06. |
| DOC-03 § 7.9 | Interface avec la gestion du personnel et des habilitations. |
| DEC_IMP_002 §§ 4-6 | Responsabilités et frontières M05/M06/M07/M08/M09/M10. |
| DOC-04 | Exigences transversales de fiabilité, traçabilité, sécurité, intégrité et maintenabilité. |

## 17. Résultat de la revue générale

La revue générale a permis de vérifier la cohérence de M06 avec les décisions métier, les exigences fonctionnelles et la décomposition architecturale validées.

Les incohérences identifiées ont été corrigées dans la présente version.

Les points restant à préciser dans le registre de la section 14 ne constituent pas des contradictions avec les documents de référence.

Aucune nouvelle responsabilité métier ni aucun choix technologique n'a été introduit.

## 18. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M06 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 31/12/2026 | Revue générale, correction des incohérences et alignement sur les documents validés. | VALIDATED |

**Statut du document : VALIDATED — VERSION 1.0.**

**Fin du document — `DEC_IMP_002_M06.md`**
