# DEC_IMP_002_M08 — Spécification détaillée du module M08

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC_IMP_002_M08 |
| Projet | RAHTI — راحتي |
| Document | Spécification détaillée — M08 Administration et gouvernance du système |
| Version | 1.0 |
| Statut | VALIDATED |
| Date | 31 décembre 2026 |
| Décision parente | `DEC_IMP_002.md` |
| Module concerné | M08 — Administration et gouvernance du système |

## 1. Objet

Le présent document approfondit exclusivement M08. Il précise comment la plateforme centrale administre les comptes des utilisateurs professionnels, les rôles, permissions, responsabilités attribuées et périmètres d'accès aux fonctions et données RAHTI.

Il décrit les opérations de création, activation, modification, attribution de droits, contrôle d'accès, suspension et révocation logique, ainsi que les contrôles et interactions nécessaires. Il sert d'appui à la conception, au développement et aux tests ultérieurs, sans imposer de technologie d'authentification ou de gestion des identités.

M08 ne gère pas les dossiers administratifs des employés ni leurs habilitations professionnelles : ces responsabilités appartiennent à M07. Il ne définit pas les règles métier des modules fonctionnels dont il protège l'accès.

M08 gère la traduction des responsabilités effectivement attribuées en autorisations applicatives. Il ne remplace pas les modules propriétaires pour l'attribution des responsabilités métier, des tâches ou des habilitations professionnelles.

## 2. Références et autorité documentaire

| Référence | Sections et exigences utilisées |
|---|---|
| DOC-00 — Vision | §5 acteurs ; §7.1 système central ; §8 sécurité et séparation des responsabilités. |
| DOC-01 — Périmètre v1.1 | §§5.9 et 7.1 : employés, administrateurs et gestion centrale. |
| DOC-02 — Exigences métier v1.0 | DMB-02 à DMB-03 ; DMB-35 à DMB-37 ; DMB-67 ; DMB-79 à DMB-80. |
| DOC-03 — Exigences fonctionnelles v1.0 | §7.5 FR-GOV-001 à FR-GOV-003 ; FR-HR-011 à FR-HR-012 pour les frontières avec l'état administratif et les habilitations professionnelles ; exigences fonctionnelles relatives aux actions des utilisateurs professionnels. |
| DOC-04 — Exigences non fonctionnelles v1.0 | Exigences transversales de sécurité, authentification, autorisation, moindre privilège, protection des secrets, journalisation, confidentialité et maintenabilité. |
| DEC_IMP_002 | §4 M06, M07, M08, M09 et M10 ; §§5 à 7 : responsabilité et limites des modules et principes de collaboration. |

## 3. Responsabilité et frontière de M08

**Responsabilité :** administrer les utilisateurs professionnels et contrôler leur accès aux fonctions et aux informations de la plateforme centrale selon les responsabilités et périmètres qui leur sont attribués.

### 3.1 Périmètre inclus

- gestion des comptes professionnels utilisés pour accéder à RAHTI ;
- activation, désactivation, suspension et révocation des accès applicatifs ;
- définition et attribution des rôles et permissions ;
- gestion de la représentation applicative des responsabilités effectivement attribuées, pour déterminer les autorisations correspondantes ;
- association des rôles et permissions aux périmètres réseau ou station concernés ;
- vérification des autorisations avant exécution d'une fonction ou consultation d'une donnée ;
- application des restrictions d'accès résultant de l'état administratif transmis par M07 ;
- traçabilité des opérations administratives sensibles ;
- prise en compte des événements d'état administratif émis par M07, dans les conditions définies par la présente spécification.

La représentation applicative d'une responsabilité dans M08 ne constitue pas une attribution de responsabilité métier. M08 ne crée pas une affectation administrative de personnel, ne décide pas d'une attribution de tâche et ne délivre pas d'habilitation professionnelle. Il applique les autorisations logicielles correspondant aux responsabilités établies par les modules propriétaires.

### 3.2 Éléments exclus

M08 ne prend pas en charge :

- la création et l'administration du dossier RH de l'employé (M07) ;
- les habilitations professionnelles, compétences et qualifications (M07) ;
- le cycle de vie des tâches et l'attribution opérationnelle (M06) ;
- le contenu des règles métier de réservation, paiement, accès capsule, incidents ou rapports ;
- le journal central comme fonction de consultation et conservation (M09) ;
- les moyens physiques de badge et pointage du personnel ;
- les références anonymes et l'espace temporaire du client (M02) ;
- l'administration des identités techniques, des comptes ou des moyens d'authentification propres aux équipements externes.

### 3.3 Distinctions obligatoires

| Notion | Propriétaire | Sens |
|---|---|---|
| Compte professionnel | M08 | Identité applicative utilisée pour accéder au logiciel. |
| Permission logicielle | M08 | Autorisation d'exécuter une fonction ou consulter une donnée dans RAHTI. |
| Rôle applicatif | M08 | Regroupement de permissions correspondant à un ensemble d'accès logiciels. |
| Responsabilité métier attribuée | Module propriétaire du domaine concerné | Responsabilité ou activité effectivement confiée à l'utilisateur dans le fonctionnement de RAHTI. |
| Représentation applicative d'une responsabilité | M08 | Traduction d'une responsabilité métier établie en permissions et périmètres d'accès. |
| Habilitation professionnelle | M07 | Compétence ou qualification nécessaire à une activité ou tâche. |
| Attribution d'une tâche | M06 | Décision opérationnelle d'attribuer une tâche à un employé dans le respect des habilitations. |
| Décision métier | Module propriétaire du domaine | Décision métier que la permission permet seulement de demander ou exécuter si les préconditions sont réunies. |

Une permission informatique ne prouve pas une compétence professionnelle. Une habilitation professionnelle ne confère pas automatiquement une permission informatique. Les deux contrôles peuvent être nécessaires pour une même opération, chacun dans son domaine.

La représentation d'une responsabilité dans M08 ne donne pas à ce module le pouvoir de créer ou modifier la responsabilité métier sous-jacente.

## 4. Organisation interne proposée

| Référence | Sous-domaine | Responsabilité |
|---|---|---|
| M08.1 | Comptes professionnels | Cycle de vie du compte applicatif. |
| M08.2 | Rôles et permissions | Catalogue des droits et attribution contrôlée. |
| M08.3 | Responsabilités et périmètres | Représentation applicative des responsabilités attribuées et application de l'isolation par station ou réseau. |
| M08.4 | Contrôle d'autorisation applicatif | Vérification avant consultation ou commande logicielle. |
| M08.5 | Gouvernance et audit des accès | Gestion des opérations sensibles et émission des traces vers M09. |

Cette organisation interne est une proposition de conception logique. Elle ne préjuge pas d'une séparation physique ou de services techniques.

## 5. Concepts fonctionnels

M08 manipule notamment :

- compte professionnel ;
- état de compte (états détaillés à confirmer) ;
- rôle ou ensemble de permissions ;
- responsabilité applicative associée à une responsabilité effectivement attribuée ;
- permission associée à une fonction ou une catégorie de données ;
- périmètre d'accès (réseau, station ou autre périmètre explicitement défini) ;
- attribution de rôle ou permission avec auteur, date d'effet et historique ;
- décision de suspension ou de révocation ;
- tentative d'accès autorisée ou refusée.

Le modèle exact de rôle, de permission et de délégation doit être validé avant développement. Le présent document ne choisit pas arbitrairement une méthode de contrôle d'accès.

Les données de responsabilité utilisées par M08 doivent provenir des modules propriétaires concernés. Leur représentation dans M08 ne doit pas être interprétée comme une création ou une modification de la responsabilité métier.

## 6. Création et activation d'un compte professionnel

### 6.1 Déclenchement et préconditions

La création d'un compte est initiée par une responsabilité administrative autorisée, dans le respect des règles de délégation définies pour M08.

Le compte doit être rattaché à un utilisateur professionnel identifié et à un dossier ou identifiant de référence géré par M07.

**Préconditions proposées :**

- l'acteur initiateur est authentifié et habilité à demander ou effectuer la création ;
- l'employé ou utilisateur professionnel de référence existe dans le système ;
- l'état administratif transmis par M07 est compatible avec la création et l'activation du compte ;
- aucun compte actif incompatible n'existe déjà pour cette référence ;
- les rôles et périmètres initiaux sont explicitement définis ou laissés sans droit jusqu'à attribution.

### 6.2 Déroulement logique

1. L'administrateur habilité lance la création et sélectionne l'identité professionnelle fournie par M07.
2. M08 vérifie l'existence et l'état administratif de la référence.
3. M08 vérifie l'absence de doublon de compte selon la règle d'unicité qui sera décidée.
4. Le compte est créé dans un état non activé ou en attente tant que les étapes d'activation requises ne sont pas terminées.
5. Les éléments de rôles, permissions et périmètres sont attribués par l'acteur autorisé, selon la matrice approuvée et les limites de ses pouvoirs.
6. Le mécanisme d'authentification retenu réalise l'activation selon la procédure à spécifier.
7. M08 enregistre l'auteur, la date, le résultat et les changements associés.
8. M09 reçoit les événements sensibles pour journalisation et supervision.

Le compte ne doit pas être déclaré opérationnel tant que les contrôles d'activation et d'attribution des droits requis ne sont pas satisfaits.

### 6.3 Refus et cas d'incertitude

Compte de référence absent, doublon, employé suspendu ou parti, état administratif non vérifiable, acteur non autorisé, ou étape d'activation non vérifiée : la création ou l'activation est refusée ou laissée en attente selon le cas.

Le système doit indiquer un état vérifiable, sans divulguer d'informations confidentielles à un utilisateur non habilité.

## 7. Gestion des rôles, permissions et responsabilités

### 7.1 Catalogue des permissions

M08 doit disposer d'une définition contrôlée des opérations logicielles protégées et des catégories de données consultables.

Une permission doit permettre d'exprimer au minimum :

- l'action ou catégorie d'accès concernée ;
- le périmètre auquel elle s'applique ;
- les conditions éventuelles d'attribution ;
- l'état actif ou inactif et l'historique de définition.

La liste exacte des permissions est un travail de conception à réaliser à partir des fonctions de M01 à M10 ; elle ne doit pas être déduite uniquement du titre d'un poste ou d'une affiliation organisationnelle.

Conformément à DMB-02 et DMB-03, le rôle d'opérateur est déterminé par les tâches effectivement réalisées et non par un rattachement organisationnel. Les permissions associées doivent correspondre aux opérations que l'opérateur est effectivement autorisé à effectuer.

Les actions effectuées par un opérateur doivent être rattachées à son compte RAHTI identifié et rester traçables. L'identité du compte professionnel qui réalise une opération ne doit pas être confondue avec l'identité du client pour le compte duquel cette opération est éventuellement réalisée.

### 7.2 Attribution d'un rôle ou de permissions

1. Un administrateur autorisé sélectionne le compte professionnel.
2. Il choisit les rôles ou permissions disponibles dans le catalogue approuvé.
3. Il définit leur périmètre (réseau ou station) et, le cas échéant, leur période d'effet.
4. M08 contrôle que l'acteur possède lui-même le pouvoir d'attribuer ces droits et qu'il ne dépasse pas son propre périmètre de délégation.
5. M08 vérifie que les permissions attribuées correspondent aux responsabilités effectivement établies pour le compte concerné.
6. M08 enregistre l'attribution et sa date d'effet.
7. Les autorisations deviennent applicables selon l'état du compte et les règles de prise d'effet.
8. La modification est historisée et transmise à M09.

Toute opération réservée à l'administration centrale ne peut être exécutée par le chef de station que si une délégation explicite applicable à cette opération a été prévue.

Une personne ayant accès aux données d'une station ne doit pas acquérir automatiquement l'accès aux données d'autres stations. Cette règle est impérative (DMB-36).

### 7.3 Modification et révocation des droits

Toute modification doit identifier l'état précédent, le nouvel état, l'auteur, le motif lorsqu'il est requis et la date d'effet.

Les permissions révoquées ne doivent plus autoriser les nouvelles opérations après leur prise d'effet. L'historique ne doit pas être supprimé lors d'une révocation.

Une modification d'une responsabilité métier par son module propriétaire doit entraîner la réévaluation des autorisations applicatives qui en dépendent, sans que M08 modifie lui-même la responsabilité métier source.

### 7.4 Délégations

DMB-35 prévoit que le chef de station ne dispose pas automatiquement de pouvoirs d'administration commerciale ou technique globale et que les opérations réservées à l'administration centrale ne peuvent être exécutées localement que lorsqu'une délégation explicite est prévue.

Le modèle de délégation est donc un point à spécifier. Aucune délégation implicite ne doit être supposée.

M08 doit appliquer les délégations effectivement définies et ne doit pas déduire une délégation du seul intitulé de fonction, du rattachement à une station ou de la possession d'une permission locale.

## 8. Contrôle d'accès à une fonction ou une donnée

### 8.1 Séquence de contrôle proposée

Avant une opération protégée, M08 reçoit le contexte de l'utilisateur, l'action demandée et le périmètre visé. Il vérifie successivement :

1. existence et état actif du compte ;
2. session d'authentification valide selon le mécanisme retenu ;
3. permission correspondant à l'action demandée ;
4. périmètre d'accès couvrant la station ou les données ciblées ;
5. responsabilité attribuée lorsque la fonction l'exige, en utilisant les informations du module propriétaire de cette responsabilité ;
6. éventuelle restriction liée à l'état administratif reçu de M07.

Si un contrôle requis échoue ou ne peut pas être vérifié, l'accès est refusé.

M08 ne décide pas si l'opération métier est autorisée au regard de la réservation, du paiement, de l'état capsule ou de l'incident : cette validation appartient au module métier propriétaire.

### 8.2 Contrôle sur les données

Le périmètre doit être appliqué au niveau de toute lecture, recherche, modification, exportation et action qui porte sur des données liées à une station. Il ne suffit pas de masquer une station dans une interface si les données restent accessibles par une autre voie.

Le contrôle doit notamment respecter les périmètres définis par DMB-36 et FR-GOV-002 :

- **Opérateur :** accès limité aux informations nécessaires aux demandes et opérations qu'il traite.
- **Chef de station :** accès aux informations opérationnelles et financières de sa station.
- **Technicien :** accès aux informations relatives aux équipements, incidents et interventions qui le concernent.
- **Administrateur central :** accès aux informations et fonctions de supervision de l'ensemble du réseau, selon ses habilitations.

L'accès à une station ne confère pas automatiquement l'accès aux données d'une autre station.

Pour le journal d'audit, M09 reste propriétaire de la fonction de journalisation, de conservation et de consultation. M08 applique les permissions et périmètres nécessaires à son accès, conformément à DMB-37 et FR-GOV-003.

Les utilisateurs ordinaires ne doivent pas pouvoir modifier ou supprimer les événements enregistrés dans le journal d'audit.

### 8.3 Double contrôle avec les habilitations professionnelles

Lorsqu'une opération exige une qualification professionnelle, le module métier concerné interroge M07 ou vérifie l'information provenant de M07.

M08 ne substitue pas sa permission logicielle à l'habilitation professionnelle. Une tâche confiée par M06 exige le contrôle de permission requis pour l'action informatique et le contrôle d'habilitation professionnelle prévu par les règles de M06 et M07.

M08 ne crée, ne renouvelle et ne révoque aucune habilitation professionnelle.

## 9. Suspension, départ et événements provenant de M07

DMB-79 prévoit que l'administration centrale est seule habilitée à prononcer et enregistrer une suspension temporaire ou un départ définitif. M08 applique la désactivation des accès RAHTI à partir de la décision administrative correspondante.

**Traitement logique proposé :**

1. M08 reçoit de M07 un événement administratif identifié, avec l'employé concerné, le type de décision, la date d'effet et la référence de la décision.
2. M08 vérifie l'origine et l'intégrité de l'événement ainsi que son rattachement à une décision définitive prononcée et enregistrée par l'administration centrale dans M07.
3. M08 vérifie que l'événement reçu correspond à une décision de suspension temporaire ou de départ définitif, et non à une proposition, une demande ou un simple signalement.
4. Il enregistre l'opération de désactivation à réaliser ou réalisée.
5. À la date d'effet, le compte applicatif est désactivé ; les sessions d'accès applicatives concernées sont invalidées selon le mécanisme technique à définir.
6. Toute tentative ultérieure est refusée.
7. M08 émet un événement d'audit vers M09.

Une proposition de suspension ou un signalement de départ transmis par le chef de station ne constitue pas une décision de suspension ou de départ et ne doit pas, à lui seul, déclencher la désactivation du compte par M08.

M08 ne prononce pas de suspension ni de départ. Il applique les décisions centrales définitives enregistrées par M07.

La désactivation du compte applicatif ne supprime pas le dossier M07 ni les historiques de travail.

Un changement d'affectation ne doit pas être assimilé automatiquement à une suspension de compte : il entraîne une réévaluation des périmètres applicatifs selon les règles approuvées.

## 10. Sécurité et traitement des échecs

M08 doit appliquer les exigences de sécurité transversales, notamment authentification, autorisation, moindre privilège, protection des secrets, limitation des informations révélées et traçabilité des opérations sensibles.

Comportements attendus :

- compte désactivé ou inconnu : refus ;
- authentification non vérifiable : refus ;
- permission manquante : refus ;
- station hors périmètre : refus sans divulguer les données ;
- droits ambigus ou contradictoires : refus jusqu'à résolution ;
- service de contrôle d'accès indisponible : ne pas considérer comme autorisée une opération centrale dont l'autorisation requise ne peut pas être vérifiée ; appliquer le comportement dégradé défini pour la fonction concernée ;
- répétition de requête d'administration : ne pas dupliquer les changements ; conserver la trace de tentative et du résultat.

Le refus d'une opération nécessitant une vérification centrale indisponible ne doit pas être interprété comme une révocation générale des opérations locales déjà autorisées. Les opérations locales en mode dégradé restent soumises aux règles et limites prévues par DOC-01, DOC-02 et DOC-03.

Les messages destinés aux utilisateurs ne doivent pas révéler de secrets ou la structure interne des permissions.

## 11. Interactions avec les autres modules

| Module | Échanges | Frontière |
|---|---|---|
| M07 — Personnel | Reçoit l'état administratif, les affectations et les événements de suspension ou départ définitifs enregistrés centralement ; M07 reste propriétaire du dossier et des habilitations professionnelles. | Pas de gestion RH dans M08. |
| M06 — Tâches | Fournit les permissions d'accès aux fonctions de gestion des tâches. | M06 garde le cycle métier des tâches et vérifie les habilitations professionnelles avec M07. |
| M01 — Réseau | Utilise les références de stations pour délimiter l'accès. | M01 reste propriétaire des identités de stations et équipements. |
| M02 à M05 | Fournit la vérification des permissions applicatives avant les opérations de leurs domaines. | Chaque module conserve ses règles métier propres. |
| M09 — Supervision | Émet les événements de création, attribution, modification, refus sensible, suspension et révocation. | M09 conserve le journal et les tableaux de bord ; M08 ne remplace pas M09 pour la journalisation et la supervision. |
| M10 — Intégration | Les échanges techniques nécessaires à la circulation d'événements ou d'informations relatifs aux accès applicatifs sont transportés par M10 lorsque les contrats d'interface le prévoient. | M10 transporte les échanges ; M08 ne gère ni les communications ni les identités techniques des équipements externes. |

## 12. Scénarios d'erreur

| Situation | Réponse attendue |
|---|---|
| Compte associé à un employé inconnu de M07 | Refuser l'activation et signaler l'incohérence. |
| Tentative d'attribution par acteur hors périmètre | Refuser et tracer. |
| Opération réservée à l'administration centrale sans délégation explicite | Refuser l'opération. |
| Permission absente | Refuser l'action. |
| Donnée d'une autre station demandée | Refuser, même si l'utilisateur connaît son identifiant. |
| Compte suspendu ou employé parti sur décision centrale | Bloquer l'accès à compter de la date d'effet. |
| Signalement ou proposition locale de suspension reçu sans décision centrale définitive | Ne pas désactiver le compte sur cette seule base. |
| Affectation changée | Réévaluer les périmètres ; ne pas supposer une révocation globale. |
| Événement M07 reçu en double | Reconnaître la répétition et ne pas exécuter deux fois l'effet. |
| État administratif non vérifiable | Ne pas attribuer de nouveaux privilèges ; appliquer un refus ou une mise en attente selon l'opération. |
| Conflit entre rôle et permission explicite | Appliquer la règle explicite qui sera décidée ; à défaut de règle vérifiable, refuser l'accès. |
| Échec de journalisation d'une opération sensible | Le traitement ne doit pas être considéré comme complètement réussi tant que le niveau de traçabilité requis n'est pas assuré ; comportement exact à préciser. |
| Tentative de gestion d'une identité technique d'équipement par M08 | Refuser ou orienter vers le périmètre de responsabilité défini pour les composants concernés. |

## 13. Critères de vérification

1. Chaque compte est rattaché à un utilisateur professionnel de référence.
2. Les comptes inactifs, suspendus ou révoqués ne peuvent pas accéder aux fonctions protégées.
3. Les permissions sont attribuées par des acteurs autorisés et dans leur propre périmètre.
4. Toute délégation nécessaire à une opération réservée est explicitement prévue et vérifiable.
5. Les accès sont contrôlés pour les fonctions et les données, y compris lors des recherches et exportations.
6. Les données d'une station restent isolées des utilisateurs non autorisés à les consulter.
7. Les droits applicatifs correspondent aux responsabilités effectivement attribuées et ne sont pas déterminés uniquement par le titre ou l'affiliation de l'utilisateur.
8. Les actions effectuées par un opérateur sont rattachées à son compte RAHTI et restent traçables.
9. Les rôles et permissions informatiques sont distincts des qualifications et habilitations professionnelles.
10. Les événements de suspension et de départ provenant de M07 sont appliqués uniquement lorsqu'ils correspondent à une décision définitive de l'administration centrale, à la date d'effet prévue et avec traçabilité.
11. Une proposition ou un signalement local ne déclenche pas à lui seul la suspension ou la désactivation du compte.
12. Les opérations administratives sensibles sont auditables.
13. Les répétitions d'événements ne reproduisent pas plusieurs fois le même effet.
14. Une permission ne contourne jamais les règles métier du module propriétaire.
15. M08 ne prend pas en charge l'administration des identités techniques ou des moyens d'authentification propres aux équipements externes.

## 14. Registre des points restant à décider

| Référence | Point ouvert | Conséquence |
|---|---|---|
| M08-OD-01 | Modèle d'identité et référence unique d'un utilisateur professionnel | Cycle de création et intégration avec M07. |
| M08-OD-02 | Méthode d'authentification, facteurs et récupération de compte | Flux d'accès et sécurité. |
| M08-OD-03 | Catalogue exact des rôles et permissions par fonction | Matrice d'autorisation. |
| M08-OD-04 | Modèle de responsabilités applicatives et de délégations explicites | Gouvernance et limites des administrateurs. |
| M08-OD-05 | Structure des périmètres réseau/station et cas multi-stations | Isolation des données et droits. |
| M08-OD-06 | Règles d'héritage, cumul, priorité et révocation des permissions | Résolution des droits contradictoires. |
| M08-OD-07 | Durée des sessions applicatives, renouvellement et invalidation | Contrôle des sessions. |
| M08-OD-08 | Gestion des comptes temporaires ou prestataires, si autorisés | Cycle de vie particulier. |
| M08-OD-09 | Conditions d'accès d'urgence ou délégation exceptionnelle | Cas particuliers sans contournement des règles. |
| M08-OD-10 | Comportement précis si le service d'autorisation central est partiellement indisponible | Dégradation contrôlée. |
| M08-OD-11 | Contenu et règles de conservation des traces administratives | Interface avec M09 et DOC-04. |
| M08-OD-12 | Délai de propagation des changements de droits aux composants concernés | Cohérence des permissions. |

## 15. Limites de cette spécification

Aucun protocole, fournisseur d'identité, mécanisme cryptographique, framework ou produit d'authentification n'est choisi.

Les rôles et permissions exacts ne sont pas figés ici. Les exigences métier des modules protégés restent sous leur responsabilité.

M08 ne gère pas les dossiers du personnel, les affectations administratives, les habilitations professionnelles, les cycles de vie des tâches, les règles métier des modules fonctionnels ni les identités techniques des équipements externes.

Les exigences de conformité et de sécurité de DOC-04 s'appliquent transversalement.

## 16. Traçabilité

| Domaine | Références |
|---|---|
| Identification du compte et traçabilité des actions de l'opérateur | DOC-02 DMB-02 à DMB-03. |
| Répartition des responsabilités | DOC-02 DMB-35 ; DOC-03 FR-GOV-001. |
| Périmètres d'accès | DOC-02 DMB-36 ; DOC-03 FR-GOV-002. |
| Journalisation des droits et contrôle d'accès aux journaux | DOC-02 DMB-37 ; DOC-03 FR-GOV-003. |
| Gestion des tâches et habilitations | DOC-02 DMB-67, DMB-80 ; DOC-03 FR-TASK-012 et exigences RH correspondantes. |
| Suspension et départ | DOC-02 DMB-79 ; DOC-03 FR-HR-011. |
| Sécurité et maintenabilité | DOC-04 exigences transversales de sécurité, intégrité, confidentialité, traçabilité et maintenabilité. |
| Responsabilités et frontières des modules | DEC_IMP_002 §§4 à 7, notamment M06, M07, M08, M09 et M10. |

## 17. Points de revue proposés

La revue de M08 a particulièrement examiné :

- la séparation M07/M08 entre gestion RH et permissions applicatives ;
- la distinction entre responsabilités métier, habilitations professionnelles et rôles applicatifs ;
- l'application réelle des périmètres station ;
- les pouvoirs de l'administration centrale et les éventuelles délégations ;
- la traçabilité des opérations réalisées par les utilisateurs professionnels ;
- la gestion des événements de suspension et de départ ;
- l'application exclusive des décisions définitives de l'administration centrale pour les suspensions et départs ;
- la séparation entre M08 et M09 pour la journalisation et la supervision ;
- la séparation entre M08 et M10 pour les échanges avec les composants externes ;
- le refus en cas d'incertitude sur les autorisations.

Les corrections issues de cette revue sont intégrées dans la présente version. Les paramètres qui restent à définir sont conservés dans le registre de la section 14.

## 18. Historique et statut

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 30/12/2026 | Première spécification d'implantation logique de M08 soumise à revue. | DRAFT — À REVUE |
| 1.0 | 31/12/2026 | Correction des frontières de responsabilité entre M08 et les modules propriétaires ; clarification de l'application des décisions centrales de suspension et de départ ; alignement des interactions avec M10 ; revue générale et validation du document. | VALIDATED |

**Statut du document : VALIDATED — VERSION 1.0.**

**Fin du document — `DEC_IMP_002_M08.md`**
