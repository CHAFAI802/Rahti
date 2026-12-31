# DEC_IMP_002_M07 — Spécification détaillée du module M07

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M07 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M07 Gestion du personnel et des ressources humaines opérationnelles |
| Version | 1.0 |
| Statut | VALIDATED |
| Date | 31 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` |
| Module concerné | M07 — Gestion du personnel et des ressources humaines opérationnelles |

## 1. Objet

Le présent document approfondit exclusivement M07. Il décrit les traitements logiciels centraux nécessaires à la gestion opérationnelle du personnel RAHTI : dossiers, affectations, horaires, présence, pointage, absences, remplacements, badges, codes personnels, formations, qualifications et habilitations professionnelles.

Il précise les opérations, leurs préconditions, leurs séquences de traitement, les résultats attendus, les contrôles, les erreurs et les interactions avec les autres modules et composants. Il constitue un appui à la conception détaillée, au développement et aux tests après sélection des choix techniques.

M07 ne constitue pas un système complet de paie. Il ne gère pas les comptes et permissions applicatives, qui relèvent de M08. Les règles métier et fonctionnelles des documents validés restent prioritaires sur toute proposition d'organisation présentée ici.

## 2. Références et autorité documentaire

| Référence | Sections et exigences utilisées |
|---|---|
| DOC-00 — Vision | §5.4 Personnel opérationnel ; §§6.10 et 7.1 sur l'administration et la plateforme centrale. |
| DOC-01 — Périmètre v1.1 | §§5.9 et 7.1 : employés, administration centrale et supervision centrale. |
| DOC-02 — Exigences métier v1.0 | DMB-35 à DMB-36 ; DMB-58 à DMB-68 pour le travail opérationnel ; DMB-69 à DMB-87 pour la gestion du personnel. |
| DOC-03 — Exigences fonctionnelles v1.0 | §7.5 FR-GOV-001 à FR-GOV-002 ; §7.8 FR-TASK-001 à FR-TASK-013 pour les interactions de tâches ; §7.9 FR-HR-001 à FR-HR-021. |
| DOC-04 — Exigences non fonctionnelles v1.0 | Exigences transversales de sécurité, confidentialité, intégrité, traçabilité, disponibilité, maintenabilité et conformité. |
| DEC_IMP_002 | §4 M07 et §§5 à 7 : responsabilité, limites, collaboration et traçabilité du module. |

### 2.1 Convention de lecture

- Une règle explicitement présente dans DOC-02 ou DOC-03 est une exigence de référence.
- Une séquence proposée dans le présent document explicite une manière d'exécuter cette exigence ; elle reste soumise à revue lorsqu'elle n'est pas entièrement déterminée par les documents amont.
- Tout seuil, délai, format, canal, politique de conservation ou mécanisme encore non défini demeure un paramètre ouvert.

## 3. Responsabilité et frontière de M07

**Responsabilité :** gérer les informations et processus nécessaires à l'organisation opérationnelle du personnel RAHTI et à la preuve des présences et compétences pertinentes.

### 3.1 Périmètre inclus

M07 couvre :

1. le dossier administratif centralisé de chaque employé ;
2. les affectations administratives aux stations ;
3. les fonctions, responsabilités professionnelles et situations administratives ;
4. les horaires de travail définis centralement ;
5. les événements de présence et les pointages ;
6. le traitement des anomalies de pointage ;
7. les absences, remplacements, pauses et heures supplémentaires ;
8. les badges, leur stock local, leur attribution, activation et révocation ;
9. les codes personnels de pointage, leur unicité, confidentialité et réinitialisation ;
10. les compétences, formations, qualifications et habilitations professionnelles ;
11. les contrôles visuels aléatoires de présence, uniquement sous réserve des conditions de conformité prévues.

### 3.2 Éléments exclus

M07 ne prend pas en charge :

- la paie et le calcul complet des rémunérations ;
- la gestion des comptes utilisateurs, rôles et permissions d'accès au logiciel (M08) ;
- la définition et l'exécution des tâches opérationnelles (M06) ;
- l'émission des tableaux de bord, rapports consolidés et journaux d'audit (M09) ;
- les mécanismes physiques du terminal de pointage ou des badges ;
- la vidéosurveillance continue, la reconnaissance faciale automatisée ou l'enregistrement systématique des communications visuelles.

### 3.3 Frontières obligatoires

| Domaine | Propriétaire | Contribution de M07 |
|---|---|---|
| Compte RAHTI et permission logicielle | M08 | Fournit les événements administratifs relatifs à l'employé pouvant nécessiter une adaptation du compte. |
| Habilitation professionnelle et qualification | M07 | Détient la référence, le statut et la période de validité. |
| Attribution d'une tâche | M06 | Fournit les habilitations professionnelles nécessaires au contrôle de compatibilité. |
| Journal d'audit et rapports | M09 | Émet les événements et données de présence utiles. |
| Transport des pointages et données locales | M10 et composants locaux | M07 valide et intègre les événements reçus ; M10 transporte. |
| Dossier et affectation d'un employé | M07 | Propriétaire de ces informations. |

Une habilitation professionnelle n'est pas une permission informatique. La validité d'une habilitation professionnelle ne confère pas à elle seule le droit d'accéder à une fonction logicielle.

## 4. Organisation interne proposée

Les sous-domaines ci-dessous constituent une organisation interne, pas des modules autonomes déjà décidés.

| Référence | Sous-domaine | Responsabilité |
|---|---|---|
| M07.1 | Dossiers et affectations | Identité interne, données administratives, état et affectation administrative. |
| M07.2 | Horaires et présence | Horaires, pointages, présence réelle et anomalies. |
| M07.3 | Absences et temps de travail | Absences, remplacements, pauses et heures supplémentaires. |
| M07.4 | Identification du personnel | Badges, stock, activation, révocation et codes personnels de pointage. |
| M07.5 | Compétences et habilitations | Formations, qualifications et validité des habilitations. |
| M07.6 | Contrôles complémentaires de présence | Déclenchement et suivi des contrôles visuels ponctuels soumis à conformité. |

## 5. Concepts fonctionnels manipulés

M07 doit distinguer au minimum les concepts suivants :

- **Employé :** personne disposant d'un identifiant interne RAHTI et d'un dossier administratif.
- **Affectation administrative :** rattachement décidé centralement entre un employé et une station, avec dates d'effet et historique.
- **Horaire applicable :** définition centrale des plages de travail attendues pour une période et un employé ou groupe concerné, selon les règles restant à préciser.
- **Événement de pointage :** prise ou fin de service effectivement enregistrée, avec employé, station, terminal/source, date et heure.
- **Anomalie de pointage :** incohérence ou événement attendu manquant nécessitant examen.
- **Badge :** identifiant physique personnel de pointage, associé à un employé après décision d'activation centrale.
- **Code personnel :** secret choisi par l'employé, soumis à unicité et confidentialité.
- **Habilitation professionnelle :** qualification ou autorisation liée à une activité, avec dates et historique.
- **Session de formation :** événement planifié avec participants, présence, résultat et justificatifs.
- **Contrôle visuel ponctuel :** demande individuelle et horodatée, non assimilable à de la surveillance continue.

Les états exacts et les transitions détaillées doivent être définis sans contredire les décisions métier correspondantes.

## 6. Gestion du dossier administratif et des affectations

### 6.1 Création d'un dossier employé

**Déclencheur :** décision administrative d'intégrer un employé au réseau RAHTI.

**Séquence de traitement :**

1. L'utilisateur central habilité ouvre une opération de création.
2. Le système vérifie que l'identifiant interne soumis n'est pas déjà attribué.
3. Les données administratives nécessaires sont saisies et contrôlées.
4. La fonction, les responsabilités et la situation administrative initiale sont enregistrées.
5. Le système conserve l'auteur, la date, l'heure et le résultat de la création.
6. Si la création implique une affectation, celle-ci suit le traitement de la section 6.2.
7. M07 émet un événement de création destiné à l'audit et, le cas échéant, à M08 pour le traitement séparé du compte applicatif.

**Résultat :** un dossier employé identifiable, consultable selon les habilitations, avec historique initial.

**Refus ou erreur :** identifiant déjà utilisé, données obligatoires absentes ou incohérentes, acteur non habilité. Aucun dossier incomplet ne doit être présenté comme créé.

### 6.2 Affectation administrative à une station

DMB-77 attribue la décision finale à l'administration centrale. Le chef de station peut proposer une affectation, une mutation ou un renfort, avec justification ; il ne modifie pas directement l'affectation administrative.

**Traitement proposé :**

1. Le chef de station ou un acteur autorisé soumet une proposition, avec employé, station visée, motif et date souhaitée.
2. M07 vérifie l'existence du dossier et la cohérence minimale de la demande.
3. La proposition est enregistrée sans modifier l'affectation active.
4. Un décideur central habilité examine la proposition et accepte ou refuse.
5. En cas d'acceptation, la décision, son auteur et sa date d'effet sont enregistrés.
6. À la date d'effet, M07 clôt l'affectation précédente selon les règles applicables et active la nouvelle.
7. L'historique conserve proposition, décision, dates et motif.
8. Les modules concernés reçoivent l'événement de changement d'affectation ; M08 traite séparément les permissions applicatives éventuelles.

**Contrôles :** aucune mutation effective avant décision centrale ; les dates d'effet doivent être cohérentes avec les affectations existantes ; les propositions et décisions restent consultables.

### 6.3 Suspension temporaire ou départ définitif

DMB-79 réserve la décision à l'administration centrale.

1. Une demande ou un signalement peut être enregistré par un acteur autorisé.
2. M07 conserve la nature du cas, le motif, les éléments soumis et l'auteur du signalement.
3. L'administration centrale décide de la suspension ou du départ et fixe la date d'effet.
4. M07 met à jour la situation administrative à la date convenue et conserve l'historique.
5. M07 émet un événement vers M08 pour que celui-ci désactive séparément le compte et les permissions à la date d'effet.
6. Les badges et codes de pointage concernés sont révoqués ou désactivés conformément à la décision ; les tâches en cours sont signalées à M06 pour réattribution selon ses propres règles.
7. Les affectations administratives sont clôturées lors d'un départ définitif.

Une indisponibilité de communication avec un composant local ne doit pas être interprétée comme une confirmation de révocation effective si celle-ci ne peut pas être vérifiée localement. L'état d'application doit rester traçable et signalé.

## 7. Horaires, pointages et temps de présence

### 7.1 Définition des horaires

DMB-72 réserve à l'administration centrale la définition et la modification des horaires. M07 doit :

1. enregistrer une nouvelle définition d'horaire ou une modification ;
2. vérifier l'autorisation de l'acteur et la cohérence des dates d'effet ;
3. conserver la version précédente et la nouvelle version ;
4. rendre applicable la définition à compter de sa date d'effet ;
5. mettre les horaires applicables à disposition des fonctions de suivi et de comparaison.

Les règles de groupes, rotations, exceptions et calendriers détaillés restent à spécifier lorsqu'elles ne sont pas couvertes par les documents validés.

### 7.2 Enregistrement d'un pointage

Le pointage normal utilise un badge personnel associé à un code personnel confidentiel, conformément à DMB-70.

**Séquence logique attendue :**

1. Le dispositif local reçoit une présentation de badge et la saisie du code associé.
2. Le composant local vérifie les éléments nécessaires selon le mécanisme qui sera défini dans les spécifications de pointage.
3. Il détermine la nature de l'opération (prise ou fin de service) selon les règles applicables.
4. Il enregistre l'événement avec l'identifiant de l'employé, la station, le terminal, la date et l'heure.
5. En cas de connexion, l'événement est transmis à la plateforme ; en cas de déconnexion, il est conservé localement jusqu'à transmission.
6. M07 reçoit l'événement, vérifie son origine, son rattachement et sa cohérence, puis l'intègre à l'historique individuel.
7. M07 compare les événements reçus aux horaires applicables et détecte les anomalies selon les règles définies.

M07 ne doit pas créer un pointage central fictif lorsque l'événement local n'a pas été reçu. L'événement conserve sa provenance et son horodatage d'origine.

### 7.3 Analyse des présences et détection des anomalies

M07 compare horaires planifiés et pointages réels afin de détecter notamment :

- prise de service sans fin correspondante ;
- fin de service sans prise préalable ;
- prises ou fins successives incohérentes ;
- pointage hors horaire ;
- pointage manquant ;
- incohérence temporelle ou de rattachement.

**Déroulement proposé :**

1. Sélectionner les événements concernant l'employé et la période examinée.
2. Appliquer la version d'horaire qui était en vigueur.
3. Détecter les écarts selon les règles approuvées.
4. Créer une anomalie avec références aux événements sources, motif, station, employé et date.
5. Notifier le chef de station selon les règles de notification gérées par M09.
6. Permettre l'examen et la résolution par le responsable habilité.
7. Conserver l'anomalie, la décision, le motif et la trace des corrections éventuelles.

Une correction ne doit pas effacer l'événement initial ; elle doit être enregistrée comme une opération distincte, liée à l'événement corrigé.

### 7.4 Pointage manuel exceptionnel

DMB-71 permet au chef de station d'autoriser exceptionnellement un pointage manuel en cas d'anomalie, avec motif et traçabilité.

M07 doit distinguer : événement de pointage normal, anomalie constatée et correction/pointage exceptionnel autorisé.

Le système vérifie l'habilitation du chef de station, exige le motif, conserve l'identité de l'autorisateur et l'horodatage, puis intègre l'événement comme une opération exceptionnelle.

Cette voie ne doit pas devenir une méthode normale de pointage ni neutraliser les contrôles du badge et du code.

**Un pointage manuel exceptionnel ne peut pas être utilisé pour contourner un blocage temporaire actif de la fonction de pointage déclenché conformément à DMB-86.** Le blocage doit être traité selon la procédure de déblocage contrôlé avant la reprise du pointage.

### 7.5 Continuité locale et synchronisation des pointages

Les pointages peuvent être enregistrés localement pendant une coupure, puis synchronisés. M07 doit accepter les événements transmis par M10 seulement après vérification de leur source, de leur station et de leur identifiant de traitement.

Les retransmissions ne doivent pas créer plusieurs pointages pour un même événement local. Les conflits ou événements incomplets sont placés dans un état de traitement identifiable et signalés ; ils ne doivent pas être corrigés silencieusement.

## 8. Absences, remplacements et heures supplémentaires

### 8.1 Absences

Le chef de station assure le traitement opérationnel des demandes d'absence. Il examine les demandes, vérifie les éléments nécessaires et décide de leur autorisation ou de leur refus, conformément à FR-HR-007.

L'administration centrale définit les règles générales applicables à la gestion des absences.

Le chef de station enregistre également les absences constatées, notamment les absences imprévues, et assure leur signalement conformément aux règles applicables.

**Traitement proposé :**

1. Enregistrement de la demande d'absence ou du constat d'absence.
2. Identification de l'employé et de la période concernée.
3. Qualification du type d'absence.
4. Examen de la demande par le chef de station.
5. Autorisation ou refus par le chef de station, avec conservation de la décision et de son motif.
6. Enregistrement de la période et de la date d'effet.
7. Mise à jour de la disponibilité opérationnelle affichée aux modules concernés.
8. Conservation de l'historique de la demande, de la décision et des événements associés.

Les catégories d'absence, justificatifs et pièces requises ne sont pas inventés ici : ils restent liés aux paramètres et procédures à définir.

### 8.2 Remplacement local ou demande de renfort

Selon DMB-76, le chef de station peut réorganiser les tâches et affectations du personnel présent, dans le respect des habilitations ; lorsque les effectifs sont insuffisants, il demande un renforcement à l'administration centrale.

M07 enregistre l'absence et met à disposition les informations de présence et habilitations utiles à M06.

Les changements d'organisation locale sont enregistrés dans le périmètre du module concerné. Une demande de renfort est soumise à décision centrale ; elle ne crée pas automatiquement une affectation administrative.

### 8.3 Heures supplémentaires

M07 détecte les dépassements par comparaison entre horaire applicable et pointages réels. Un dépassement constitue une heure supplémentaire potentielle et non une autorisation acquise.

Le chef de station assure la gestion des heures supplémentaires conformément à FR-HR-006.

**Traitement proposé :**

1. Le dépassement est calculé et enregistré comme élément à examiner.
2. Le chef de station examine les heures supplémentaires potentielles.
3. Le chef de station prend la décision d'autorisation ou de refus dans le cadre des règles applicables.
4. La décision, son motif, son auteur et les dates concernées sont conservés.
5. Les heures effectuées et les heures autorisées restent distinguées.
6. Les événements et informations nécessaires sont mis à disposition des fonctions de suivi et de reporting concernées.

M07 ne constitue pas un système complet de paie et ne calcule pas les rémunérations correspondantes.

## 9. Badges et codes personnels de pointage

### 9.1 Stock local des badges

Chaque station dispose d'un stock local de badges de remplacement. M07 conserve le référentiel central des identifiants, de leur station d'appartenance et de leur statut, et reçoit les mouvements locaux de stock.

Les mouvements d'entrée, sortie, remise, attribution, activation, révocation et remplacement doivent être historisés.

Le chef de station peut remettre un badge de remplacement du stock de sa station et transmettre son identifiant à l'administration centrale. Il ne peut pas associer ni activer le badge.

### 9.2 Association et activation d'un badge

1. La station transmet l'identifiant du badge remis et l'employé concerné.
2. M07 vérifie l'identifiant, le stock d'origine, l'état du badge et l'absence d'une association incompatible.
3. La demande est présentée à l'administration centrale.
4. Après décision centrale, M07 enregistre l'association et l'état d'activation.
5. L'état d'activation est transmis au dispositif local concerné par M10.
6. La confirmation locale d'application est attendue et tracée ; sans confirmation, le système ne doit pas présenter le badge comme opérationnel.

En cas de déconnexion, l'activation reste en attente. Toute exception de pointage suit exclusivement DMB-71, sans contourner un éventuel blocage actif de la fonction de pointage.

### 9.3 Perte, compromission, révocation et remplacement

Lorsqu'une perte ou compromission est signalée, M07 enregistre l'événement et déclenche le processus de révocation sans délai selon la procédure centrale définie.

L'ancien badge doit être rendu inutilisable. Un nouveau badge issu du stock local reste inactif jusqu'à association et activation centrales. L'ensemble des étapes est historisé.

### 9.4 Code personnel de pointage

Le code est défini par l'employé, unique à l'échelle du réseau et confidentiel. M07 doit :

- enregistrer une demande de définition ou réinitialisation ;
- contrôler l'unicité sans révéler l'identité du titulaire d'un code déjà utilisé ;
- ne jamais afficher ni restituer l'ancien code en clair ;
- conserver le code au moyen d'un mécanisme sécurisé qui sera précisé dans les choix de sécurité ;
- vérifier l'identité de l'employé selon la procédure avant réinitialisation ;
- appliquer les limites de demandes configurées centralement et tracer chaque étape.

Les exigences de longueur, complexité, stockage et procédure de vérification restent à spécifier ; aucun algorithme ou mécanisme particulier n'est imposé ici.

### 9.5 Blocage temporaire après tentatives incorrectes

M07 comptabilise les tentatives incorrectes. Lorsque le seuil configuré par l'administration centrale est atteint, il déclenche le blocage temporaire de la seule fonction de pointage et une alerte au chef de station.

Le compte professionnel de l'employé ne doit pas être automatiquement suspendu.

Le blocage, l'alerte et le déblocage contrôlé sont historisés.

Le pointage manuel exceptionnel prévu par DMB-71 ne constitue pas une voie de contournement de ce blocage. La fonction de pointage ne peut être réutilisée qu'après le traitement du blocage et son déblocage contrôlé selon la procédure applicable.

## 10. Formations, compétences et habilitations professionnelles

### 10.1 Référentiel des compétences et habilitations

M07 conserve les habilitations professionnelles, leur attribution, leur date d'effet, leur date d'expiration lorsqu'elle s'applique, leur renouvellement et leur révocation.

L'administration centrale décide des renouvellements et révocations. Les dates d'échéance sont surveillées et peuvent déclencher des alertes préventives.

Une habilitation expirée bloque l'attribution d'une tâche qui l'exige. M06 interroge M07 pour contrôler la compatibilité d'un employé avec une tâche. M07 ne décide pas de l'attribution de la tâche.

### 10.2 Formations

M07 suit les formations réalisées par employé, les compétences et habilitations associées, les justificatifs, les formations obligatoires non réalisées et les échéances de renouvellement.

Les sessions de formation comprennent les éléments définis par DOC-02/DOC-03 : intitulé, objectifs, organisme, participants, dates, horaires, lieu, présence effective, résultats et justificatifs.

L'administration centrale définit et valide les programmes ; le chef de station peut proposer des participants et consulter les besoins de son équipe.

**Séquence proposée :** création/planification par un acteur central habilité ; proposition de participants localement ; validation centrale ; suivi de la présence ; saisie des résultats et justificatifs ; mise à jour des compétences/habilitations lorsque les conditions applicables sont satisfaites ; conservation de l'historique.

Les règles de qualification entre une formation et une habilitation doivent être définies explicitement ; une simple présence à une session ne confère pas automatiquement une habilitation si une décision ou un résultat est requis.

## 11. Contrôles visuels aléatoires de présence

Le dispositif prévu par DMB-87 et FR-HR-020/021 est distinct du pointage normal et reste conditionné à la conformité juridique, à l'information des employés et aux formalités requises.

Les contrôles sont ponctuels, aléatoires et non continus. Leur déclenchement et leur fréquence sont définis ou configurés dans le cadre de l'administration centrale.

Lorsque toutes les conditions préalables auront été confirmées :

1. l'administration centrale déclenche un contrôle aléatoire visant un employé enregistré comme présent ;
2. M07 génère ou enregistre un identifiant unique et un horodatage pour le contrôle ;
3. la demande de communication visuelle en direct est acheminée par les composants appropriés ;
4. le contrôle peut inclure un défi ponctuel destiné à vérifier le caractère direct de la communication et à limiter le risque d'utilisation d'une vidéo préenregistrée ;
5. le responsable habilité examine le résultat ;
6. M07 enregistre une catégorie de résultat : contrôle réussi, anomalie constatée, absence de réponse ou problème technique ;
7. une absence de réponse ou un problème technique ne produit pas automatiquement une conclusion d'absence ni une sanction ;
8. les métadonnées et résultats nécessaires sont conservés selon les règles de protection applicables.

Le système ne met pas en place de vidéosurveillance continue, de reconnaissance faciale automatisée ni d'enregistrement systématique des communications.

M07 ne doit pas activer cette fonction tant que les conditions de conformité ne sont pas satisfaites et tracées.

## 12. Interactions avec les autres modules et composants

| Interlocuteur | Échanges attendus | Frontière |
|---|---|---|
| M06 — Tâches | M07 fournit présence, disponibilité et habilitations professionnelles ; reçoit les références des tâches/interventions si nécessaires à l'historique. | M06 reste propriétaire du cycle de vie des tâches. |
| M08 — Gouvernance | M07 transmet création, suspension, départ et changements administratifs ; M08 applique séparément les règles du compte et des permissions. | M07 ne modifie pas directement les permissions applicatives. |
| M09 — Supervision et audit | M07 émet les événements sensibles, anomalies, alertes et indicateurs de présence utiles. | M09 conserve et présente les journaux/alertes ; M07 reste propriétaire des données RH. |
| M10 — Intégration | Transmission des pointages, états de terminaux, badges, événements locaux et demandes de contrôle visuel. | M10 transporte et identifie les échanges sans décider des règles RH. |
| Borne et dispositifs locaux de pointage | Réception d'événements horodatés, application locale des règles autorisées, stockage temporaire en mode dégradé. | Les caractéristiques et mécanismes physiques restent à spécifier. |

## 13. Scénarios d'erreur et de dégradation

| Situation | Comportement attendu de M07 |
|---|---|
| Identifiant employé déjà utilisé | Refuser la création et préserver le dossier existant. |
| Proposition d'affectation sans décision centrale | La conserver en attente ; ne pas changer l'affectation active. |
| Modification directe par un chef de station | Refuser la modification administrative centralisée. |
| Badge inconnu, déjà attribué ou révoqué | Refuser l'association/activation et signaler le motif. |
| Activation de badge en déconnexion | Maintenir en attente ; ne pas déclarer l'activation effective. |
| Pointage local transmis plusieurs fois | Reconnaître la répétition et ne pas créer un second événement métier. |
| Pointage sans source ou station vérifiable | Ne pas l'intégrer comme pointage confirmé ; le placer en traitement d'anomalie. |
| Code personnel déjà utilisé | Refuser sans révéler le titulaire. |
| Seuil de tentatives incorrectes atteint | Bloquer temporairement le pointage, alerter et tracer sans suspendre automatiquement le compte. |
| Tentative de pointage manuel pendant un blocage actif | Ne pas autoriser le contournement du blocage. |
| Habilitation expirée | La signaler invalide pour les tâches qui l'exigent. |
| Contrôle visuel non conforme juridiquement | Maintenir la fonction non activée. |
| Absence de réponse à un contrôle visuel | Enregistrer ce résultat sans conclure automatiquement à une absence. |

## 14. Critères de vérification

La spécification devra permettre de vérifier notamment que :

1. chaque employé dispose d'un dossier central unique et historisé ;
2. les affectations ne changent qu'après décision centrale ;
3. les horaires sont définis centralement et versionnés ;
4. les pointages conservent employé, station, source, nature et date/heure ;
5. les pointages locaux sont intégrés sans duplication après synchronisation ;
6. les anomalies sont détectées, notifiées et traitées sans effacer les traces initiales ;
7. le pointage manuel exceptionnel exige autorisation et motif et ne permet pas de contourner un blocage actif ;
8. les absences sont traitées par le chef de station conformément à FR-HR-007 ;
9. les heures supplémentaires sont gérées par le chef de station conformément à FR-HR-006 ;
10. un badge local de remplacement ne devient actif qu'après association et activation centrale ;
11. les codes personnels sont uniques et ne sont jamais exposés en clair ;
12. le blocage après tentatives incorrectes ne suspend que la fonction de pointage ;
13. les habilitations expirées empêchent les tâches qui les exigent ;
14. les formations et contrôles visuels sont historisés ;
15. les contrôles visuels sont ponctuels et aléatoires, et ne sont activés qu'après satisfaction des préalables de conformité ;
16. aucun compte ou permission applicative n'est administré par M07.

## 15. Registre des points restant à décider

| Référence | Point ouvert | Conséquence pour l'implémentation |
|---|---|---|
| M07-OD-01 | Modèle détaillé des informations administratives d'un employé et données obligatoires | Schéma du dossier et validations. |
| M07-OD-02 | Règles d'unicité et format de l'identifiant interne | Création et recherche des dossiers. |
| M07-OD-03 | Modèle d'affectations multiples, temporaires ou successives et gestion des dates d'effet | Historique et règles de cohérence. |
| M07-OD-04 | Modèle exact des horaires, cycles, exceptions et calendriers | Calcul des présences et anomalies. |
| M07-OD-05 | Référence temporelle, tolérances et règles de correction des pointages | Horodatage et traitement des anomalies. |
| M07-OD-06 | Données d'identification technique des terminaux locaux de pointage et responsabilités exactes de la borne | Contrat d'intégration local. |
| M07-OD-07 | Seuil, période de comptage, durée et déblocage du pointage bloqué | Configuration de sécurité. |
| M07-OD-08 | Règles détaillées d'absence, justificatifs et modalités de traitement | Cycle de décision et conservation. |
| M07-OD-09 | Modèle de disponibilité des employés, pauses et organisation des remplacements | Interactions avec M06. |
| M07-OD-10 | Paramètres de calcul et de gestion des heures supplémentaires | Comparaison et traitement par le chef de station. |
| M07-OD-11 | Structure, états, réapprovisionnement et inventaire physique du stock de badges | Gestion locale et rapprochement. |
| M07-OD-12 | Délais et mécanismes de confirmation de révocation d'un badge local | Traitement des situations déconnectées. |
| M07-OD-13 | Longueur, complexité, stockage et récupération du code personnel | Spécification de sécurité. |
| M07-OD-14 | Procédure de vérification d'identité avant réinitialisation du code | Workflow de réinitialisation. |
| M07-OD-15 | Catalogue des compétences, habilitations et durées de validité | Référentiel professionnel. |
| M07-OD-16 | Critères de conversion d'une formation en qualification/habilitation | Décision et historique. |
| M07-OD-17 | Cadre juridique, formalités, information, fréquence et modalités du contrôle visuel | Activation conditionnelle de DMB-87. |
| M07-OD-18 | Durées de conservation par catégorie de données RH et événements | Politique de conservation. |

Ces points ne remettent pas en cause les règles validées dans le présent document ; ils signalent les paramètres et mécanismes qui n'ont pas encore été spécifiés.

## 16. Limites de cette spécification

Ce document ne choisit aucun langage, framework, base de données, protocole, dispositif de pointage, fournisseur matériel, produit d'authentification ou solution d'hébergement.

Il ne décrit pas la paie. Il ne transforme pas les propositions de séquence en nouvelles décisions métier sans validation. Il ne transfère pas à M07 les responsabilités de M06, M08, M09 ou M10.

## 17. Traçabilité

| Domaine traité | Références principales |
|---|---|
| Dossiers et affectations | DOC-02 DMB-77 à DMB-79 ; DOC-03 FR-HR-009 à FR-HR-011. |
| Horaires et pointages | DOC-02 DMB-69 à DMB-74 ; DOC-03 FR-HR-001 à FR-HR-006. |
| Absences et remplacements | DOC-02 DMB-75 à DMB-76 ; DOC-03 FR-HR-007 à FR-HR-008. |
| Badges et codes | DOC-02 DMB-70, DMB-83 à DMB-86 ; DOC-03 FR-HR-002, FR-HR-015 à FR-HR-019. |
| Formations et habilitations | DOC-02 DMB-80 à DMB-82 ; DOC-03 FR-HR-012 à FR-HR-014. |
| Contrôle visuel | DOC-02 DMB-87 ; DOC-03 FR-HR-020 à FR-HR-021. |
| Gouvernance et tâches | DOC-02 DMB-35 à DMB-36, DMB-67 ; DOC-03 FR-GOV-001 à FR-GOV-002 et §7.8. |
| Disponibilité, intégrité, sécurité et confidentialité | DOC-04 exigences transversales applicables. |

## 18. Points de revue proposés

La revue de M07 a porté particulièrement sur :

- la frontière entre données RH (M07) et permissions applicatives (M08) ;
- la frontière entre habilitation professionnelle (M07) et attribution des tâches (M06) ;
- le traitement des pointages locaux et leur synchronisation sans duplication ;
- la distinction entre événement initial et correction de pointage ;
- l'activation exclusivement centrale des badges de remplacement ;
- l'articulation entre pointage manuel exceptionnel et blocage de la fonction de pointage ;
- la répartition des responsabilités relatives aux absences et aux heures supplémentaires ;
- les conditions strictes d'activation des contrôles visuels DMB-87.

Les clarifications apportées à la suite de cette revue sont intégrées dans la présente version.

## 19. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M07 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 31/12/2026 | Intégration des clarifications relatives aux absences et heures supplémentaires ; corrections du pointage manuel, du blocage de pointage et des contrôles visuels ; revue générale et validation du document. | VALIDATED |

**Statut du document : VALIDATED — Version 1.0.**

**Fin du document — `DEC_IMP_002_M07.md`**
