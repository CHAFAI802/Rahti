# 04 — Exigences non fonctionnelles du projet RAHTI

| Élément | Valeur |
|---|---|
| Projet | RAHTI (راحتي) |
| Document | `04_NON_FUNCTIONAL_REQUIREMENTS.md` |
| Version | 0.1 |
| Statut | DRAFT — PREMIÈRE CONSOLIDATION, À REVUE |
| Date | 27/12/2026 |
| Document de vision | `00_PROJECT_VISION.md` — version 1.0 VALIDATED |
| Document de périmètre | `01_PROJECT_SCOPE.md` — version 1.1 VALIDATED |
| Référence métier | `02_BUSINESS_REQUIREMENTS.md` — version 1.0 VALIDATED |
| Référence fonctionnelle | `03_FUNCTIONAL_REQUIREMENTS.md` — version 1.0 VALIDATED |

---

## 1. Objet du document

Le présent document définit les exigences non fonctionnelles du système logiciel RAHTI. Il précise les qualités attendues du système ainsi que les contraintes transversales auxquelles sa conception, sa réalisation, son exploitation et son évolution devront répondre.

Il complète les exigences fonctionnelles du document `03_FUNCTIONAL_REQUIREMENTS.md`. Alors que le document 03 décrit les comportements que RAHTI doit assurer, le présent document définit les exigences relatives notamment à la performance, à la disponibilité, à la fiabilité, à la sécurité, à la confidentialité, à la résilience, à la maintenabilité et à l'évolutivité.

Les exigences non fonctionnelles doivent être formulées de manière à pouvoir être examinées et, lorsque cela est pertinent, mesurées ou vérifiées par analyse, inspection ou test.

Le présent document ne constitue pas une architecture logicielle ou matérielle, une spécification de sécurité détaillée, un plan de sauvegarde opérationnel, un contrat d'interface, un choix technologique ou un plan de déploiement. Ces éléments seront définis dans les documents spécialisés, en cohérence avec les exigences validées.

## 2. Références documentaires et hiérarchie

Le présent document s'appuie sur les références validées suivantes :

- `00_PROJECT_VISION.md`, version 1.0 VALIDATED : définit la vision, les objectifs de qualité, les principes directeurs et les contraintes générales du projet.
- `01_PROJECT_SCOPE.md`, version 1.1 VALIDATED : définit le périmètre du logiciel, la séparation entre la plateforme centrale, la borne locale et les équipements des capsules, ainsi que les principes de fonctionnement dégradé.
- `02_BUSINESS_REQUIREMENTS.md`, version 1.0 VALIDATED : constitue la référence métier et rassemble les décisions DMB-01 à DMB-87.
- `03_FUNCTIONAL_REQUIREMENTS.md`, version 1.0 VALIDATED : définit les comportements fonctionnels attendus et leurs critères de vérification.

### 2.1 Relation avec les documents précédents

Les documents 00 à 03 constituent les références amont du présent document :

1. Le document 00 définit la vision et les principes directeurs.
2. Le document 01 définit le périmètre du système et la répartition générale des responsabilités.
3. Le document 02 définit les décisions et règles métier validées.
4. Le document 03 traduit ces décisions métier en exigences fonctionnelles.
5. Le présent document 04 définit les qualités et contraintes transversales auxquelles le système doit répondre lorsqu'il réalise les comportements spécifiés dans le document 03.

Le document 04 ne peut ni modifier une règle métier validée ni introduire un comportement fonctionnel qui contredirait le document 03. Toute contradiction doit être signalée et arbitrée formellement dans le document de référence concerné.

### 2.2 Références de traçabilité

Les exigences du présent document peuvent référencer :

- les principes et contraintes de la vision (`DOC-00`) ;
- les sections pertinentes du périmètre (`DOC-01`) ;
- les décisions métier (`DMB-...`) ;
- les exigences fonctionnelles (`FR-...`).

Une référence indique le fondement ou le domaine concerné. Elle ne signifie pas que le présent document remplace l'exigence métier ou fonctionnelle correspondante.

## 3. Règles de lecture et statut des exigences

1. Toutes les exigences de cette version sont proposées et restent soumises à revue. Leur présence dans le document ne vaut pas validation individuelle ou collective.
2. Chaque exigence possède un identifiant stable `NFR-...`, une formulation, un ou plusieurs critères de vérification et des références documentaires.
3. Les valeurs numériques, seuils, capacités, durées, fréquences et objectifs de service non encore décidés restent indiqués comme **À SPÉCIFIER**. Aucune valeur ne doit être choisie arbitrairement.
4. Une exigence peut définir une qualité attendue sans imposer le mécanisme technique qui permettra de l'obtenir. Le mécanisme sera traité dans les documents d'architecture et les spécifications spécialisées.
5. Lorsqu'une exigence dépend d'une capacité matérielle, d'un service externe ou d'une condition juridique ou réglementaire, cette dépendance doit être explicitement prise en compte avant sa mise en œuvre.
6. Les exigences non fonctionnelles doivent être reliées aux scénarios, contrôles et tests appropriés lors de la préparation de la stratégie de vérification.
7. La validation du présent document ne fixera pas automatiquement les paramètres laissés ouverts : leur définition restera soumise à une décision documentée dans le chantier approprié.

### 3.1 Convention d'identification

Les identifiants utilisent le préfixe `NFR` (Non-Functional Requirement), suivi d'un code de domaine et d'un numéro séquentiel.

Les identifiants sont stables et ne doivent jamais être réutilisés. Une exigence retirée ou remplacée doit conserver sa traçabilité historique.

### 3.2 Sens des formulations

- **Le système doit :** exprime une exigence obligatoire proposée.
- **À spécifier :** désigne un seuil, une valeur, une méthode ou un paramètre qui reste à définir.
- **Conditionnel :** indique que l'exigence ne peut être activée ou déployée qu'après satisfaction des conditions mentionnées.
- **Critère de vérification :** décrit les éléments permettant de constater le respect de l'exigence, sans préjuger du choix technique.

## 4. Principes non fonctionnels transversaux

Le système RAHTI doit respecter les principes suivants dans l'ensemble de ses composants et contextes d'utilisation :

1. **Cohérence avec les références validées :** les qualités du système doivent être obtenues sans affaiblir les décisions métier ni les exigences fonctionnelles validées.
2. **Séparation des responsabilités :** les qualités attendues s'appliquent à la plateforme centrale, à la borne locale et aux équipements des capsules en tenant compte de leurs responsabilités respectives.
3. **Sécurité par conception :** la sécurité des utilisateurs, des données, des communications et des opérations doit être intégrée dès la conception.
4. **Continuité contrôlée :** une défaillance ou une interruption ne doit pas conduire à autoriser des opérations qui ne sont pas permises par les règles métier.
5. **Intégrité des données :** les opérations financières, les réservations, les autorisations, les sessions et les événements doivent rester cohérents et traçables.
6. **Évolutivité maîtrisée :** le système doit pouvoir accompagner le passage du pilote à plusieurs stations sans remettre en cause les principes fondamentaux de son fonctionnement.
7. **Indépendance technologique raisonnable :** les choix techniques ne doivent pas créer de dépendance injustifiée à un fabricant lorsque les équipements compatibles permettent une intégration alternative.
8. **Sécurité des personnes prioritaire :** aucun mécanisme logiciel ne doit empêcher ou conditionner la sortie physique d'un occupant en situation d'urgence.
9. **Paramètres explicites :** toute valeur de qualité mesurable doit être définie, justifiée, approuvée et traçable avant d'être utilisée comme critère d'acceptation.

## 5. Exigences non fonctionnelles

### 5.1 Performance et capacité

#### NFR-PERF-001 — Temps de réponse des opérations

**Statut : VALIDÉE**

**Exigence :** Le système doit fournir des temps de réponse adaptés aux opérations réalisées par les clients, les opérateurs, les employés, les responsables de station et l'administration centrale. Les opérations critiques doivent être identifiées séparément des consultations et traitements secondaires.

**Critères de vérification :**
- Les principales catégories d'opérations et leurs scénarios de charge sont identifiés.
- Les temps de réponse sont mesurés dans des conditions de test documentées.
- Les objectifs chiffrés sont définis et approuvés pour chaque catégorie avant la validation des critères de performance.

**Paramètres à spécifier :** objectifs de temps de réponse par opération, conditions de mesure, percentiles retenus et environnement de référence.

**Traçabilité :**
- DOC-00 §11 : les indicateurs quantitatifs et les seuils de performance doivent être établis dans les documents spécialisés.
- DOC-01 §12 : les principes de cadrage prévoient explicitement la définition des exigences non fonctionnelles mesurables.
- DOC-03 §7 : les exigences fonctionnelles identifient les opérations auxquelles les objectifs de temps de réponse devront s'appliquer.

#### NFR-PERF-002 — Capacité de traitement simultané

**Statut : VALIDÉE**

**Exigence :** Le système doit pouvoir traiter les requêtes et opérations simultanées initiées par les clients et les utilisateurs internes, ainsi que les événements générés au niveau des stations et des équipements des capsules, collectés et transmis selon les responsabilités définies dans le système RAHTI.

Le traitement simultané de ces opérations et événements doit préserver leur cohérence et leur traçabilité, sans provoquer d'affectations incompatibles, de double comptabilisation, de perte ou de duplication d'événements.

**Critères de vérification :**
- Les profils de charge et de simultanéité sont définis pour l'installation pilote et pour les évolutions multi-stations. Ils prennent notamment en compte les différentes catégories d'utilisateurs, les opérations réalisées et les événements transmis par les stations et les équipements.
- Des essais de charge et de concurrence sont réalisés sur des scénarios opérationnels représentatifs, notamment les demandes de réservation, les vérifications de disponibilité, les transactions financières, les autorisations d'accès et le traitement des événements.
- Les résultats démontrent le respect des objectifs de capacité et de performance approuvés.
- Les essais confirment que les opérations simultanées ne provoquent ni affectations incompatibles, ni double comptabilisation, ni perte ou duplication d'événements.

**Paramètres à spécifier :** nombre de stations et de capsules prises en charge ; nombre d'utilisateurs simultanés par catégorie ; volume et débit des demandes et transactions par unité de temps ; volume et fréquence des événements transmis par les stations et les équipements ; répartition des opérations simultanées selon leur nature.

**Traçabilité :**
- DOC-00 §§2.1 et 2.2 : installation pilote, augmentation du nombre de capsules et de stations et nécessité d'une gestion centralisée.
- DOC-00 §5 : identification des catégories d'acteurs utilisant le système.
- DOC-00 §12 : évolution vers plusieurs stations, augmentation du parc de capsules et gestion centralisée du réseau.
- DOC-01 §§7.1 à 7.3 : répartition des responsabilités entre plateforme centrale, borne locale et équipements des capsules, notamment la collecte et la transmission des événements.
- DOC-01 §8 : identification des différentes catégories d'utilisateurs du système.
- DOC-01 §12 : principes d'évolutivité, de fiabilité opérationnelle, de traçabilité et de résilience.
- DOC-03 §7.1 (FR-CLI-007 à FR-CLI-009) : disponibilité des capsules et protection des créneaux contre les affectations concurrentes.
- DOC-03 §7.2 (FR-FIN-008 à FR-FIN-011) : cohérence des transactions financières et prévention du double paiement ou de la double comptabilisation.
- DOC-03 §7.5 (FR-GOV-002 et FR-GOV-003) : gestion des accès selon les responsabilités et centralisation des événements d'audit.
- DOC-03 §7.6 (FR-RES-007 et FR-RES-008) : conservation des événements, synchronisation et prévention des pertes et doublons.

#### NFR-PERF-003 — Traitement des pointes d'activité

**Statut : PROPOSÉ — À REVUE**

**Exigence :** Le système doit pouvoir supporter les augmentations temporaires ou brutales du volume et du rythme des requêtes, opérations et transactions liées à l'exploitation des stations RAHTI.

Ces augmentations peuvent notamment résulter de périodes d'affluence concentrées sur une station ou d'une hausse simultanée de l'activité sur plusieurs stations.

Dans les limites des profils de charge approuvés, le système doit maintenir les objectifs de performance et préserver l'intégrité des opérations. Lorsqu'une charge dépasse les capacités approuvées, toute opération qui ne peut pas être correctement traitée doit être explicitement signalée et ne doit pas être présentée comme acceptée ou confirmée.

**Critères de vérification :**
- Les profils de charge habituels et de pointe sont définis pour l'installation pilote et pour les évolutions multi-stations. Ils prennent en compte les variations du volume et du rythme des demandes, des opérations et des transactions.
- Des essais de charge reproduisent les scénarios de pointe approuvés, notamment les épisodes de forte activité sur une station et les augmentations simultanées d'activité sur plusieurs stations.
- Les essais démontrent que les pointes de charge ne provoquent ni perte silencieuse de données ou de transactions, ni double réservation, ni double comptabilisation, ni délivrance d'une autorisation non conforme.
- Les essais de dépassement de capacité vérifient que les opérations impossibles à traiter ne sont pas présentées comme acceptées ou confirmées et que les situations correspondantes sont explicitement signalées.
- Les essais vérifient le retour à un fonctionnement normal après la diminution de la charge, sans perte d'opérations enregistrées ni duplication des traitements.

**Paramètres à spécifier :** profils de charge habituels et de pointe ; volume maximal attendu de requêtes, d'opérations et de transactions par unité de temps ; intensité et durée des pointes ; nombre de stations et de capsules concernées ; répartition des opérations selon leur nature ; capacité maximale approuvée ; comportement attendu en cas de dépassement de capacité ; objectifs de performance pendant les pointes et conditions de retour à un fonctionnement normal.

**Traçabilité :**
- DOC-00 §§2.1 et 2.2 : installation pilote, nécessité d'une gestion coordonnée et centralisée et augmentation du nombre de capsules et de stations.
- DOC-00 §12 : perspectives d'évolution comprenant la multiplication des stations, l'augmentation du parc de capsules et la gestion centralisée du réseau.
- DOC-01 §§7.1 à 7.4 : responsabilités de la plateforme centrale, de la borne locale et des équipements des capsules, gestion des opérations et circulation des informations.
- DOC-01 §12 : principes d'évolutivité, de fiabilité opérationnelle et définition des exigences non fonctionnelles mesurables.
- DOC-03 §7.1 (FR-CLI-007 et FR-CLI-008) : calcul des disponibilités et immobilisation temporaire des créneaux.
- DOC-03 §7.2 (FR-FIN-008 à FR-FIN-011) : enregistrement des transactions, gestion des paiements en attente, prévention des doubles comptabilisations et contrôle des autorisations d'accès.
### 5.2 Disponibilité et continuité de service

#### NFR-AVL-001 — Objectifs de disponibilité de la plateforme centrale

**Statut : VALIDÉE**

**Exigence :** La plateforme centrale doit assurer la disponibilité des fonctions nécessaires à la gestion commerciale et opérationnelle du réseau RAHTI pendant les plages de service définies et approuvées pour le projet.

La disponibilité doit être appréciée à partir de la capacité effective à utiliser les fonctions centrales concernées, et ne doit pas être déterminée uniquement à partir de l'état technique de l'infrastructure.

Le système doit permettre de distinguer les indisponibilités totales de la plateforme, les indisponibilités partielles affectant certaines fonctions ainsi que les interruptions planifiées et non planifiées.

**Critères de vérification :**
- Les périodes pendant lesquelles la plateforme centrale doit être disponible sont définies et approuvées.
- Les fonctions centrales couvertes par les objectifs de disponibilité sont identifiées et classées selon leur importance pour l'exploitation commerciale et opérationnelle.
- Les indisponibilités totales et partielles sont distinguées et identifiables.
- Les interruptions planifiées et non planifiées sont distinguées et enregistrées.
- La disponibilité est mesurée à partir d'indicateurs et de règles de calcul documentés et approuvés.
- Les résultats de mesure permettent de vérifier le respect des objectifs de disponibilité définis pour les périodes de référence.

**Paramètres à spécifier :** objectifs de disponibilité globaux et, si nécessaire, par catégorie de fonctions ; périodes de mesure ; plages de service ; classification des fonctions centrales ; méthode de calcul ; règles de comptabilisation des indisponibilités planifiées et non planifiées ; traitement des indisponibilités partielles ; prise en compte des dépendances aux services externes ; exclusions éventuellement autorisées et approuvées.

**Traçabilité :**
- DOC-00 §3.1 : vision d'un système logiciel professionnel, fiable, sécurisé et évolutif.
- DOC-00 §8.4 : principe de fiabilité opérationnelle et prise en compte des interruptions de connexion, des équipements indisponibles et des incidents dans les scénarios de conception et de test.
- DOC-01 §7.1 : responsabilités de la plateforme centrale dans la gestion des stations, capsules, réservations, sessions, paiements, autorisations d'accès et supervision générale.
- DOC-01 §12 : principes de fiabilité opérationnelle, de continuité contrôlée, de résilience et de définition des exigences non fonctionnelles mesurables.

#### NFR-AVL-002 — Continuité locale contrôlée lors d'une coupure centrale

**Statut : VALIDÉE**

**Exigence :** En cas de perte de communication entre une station et la plateforme centrale, le système RAHTI doit maintenir localement les opérations dont l'exécution est autorisée par les règles métier et les paramètres préalablement définis, mis à disposition localement avant la coupure et encore valides.

Cette continuité doit rester limitée aux opérations pouvant être exécutées à partir des informations, des équipements et des ressources locales effectivement disponibles et vérifiables.

Elle peut notamment comprendre la poursuite des sessions existantes disposant d'autorisations encore valides, ainsi que le traitement des nouvelles demandes effectuées directement sur place, dans les limites du processus local préconfiguré.

La borne locale ne doit ni modifier les règles métier et les tarifs définis centralement, ni accorder des exceptions, ni fonctionner comme une plateforme commerciale autonome.

Les opérations nécessitant une confirmation centrale indisponible ou dont les conditions ne peuvent pas être vérifiées localement doivent être suspendues conformément aux règles applicables.

La station doit rester exclue des nouvelles réservations à distance jusqu'à la confirmation de la synchronisation et de la réconciliation avec la plateforme centrale après le rétablissement de la communication.

**Critères de vérification :**
- Les opérations maintenues et suspendues correspondent au périmètre du fonctionnement dégradé défini dans les documents 01, 02 et 03.
- Les sessions existantes et les autorisations préalablement reçues peuvent continuer à être exécutées uniquement lorsque leur origine, leur intégrité, leur validité et les conditions locales nécessaires peuvent être vérifiées.
- Les nouvelles demandes effectuées directement sur place sont traitées uniquement dans les limites des règles métier préconfigurées, des ressources locales disponibles et des conditions effectivement vérifiables. Le parcours autonome par smartphone n'est proposé que lorsque la connectivité locale nécessaire est disponible.
- Les paiements locaux ne sont considérés comme confirmés que lorsque leur résultat peut être effectivement vérifié par le canal utilisé. Aucune autorisation d'accès n'est délivrée avant confirmation intégrale du paiement.
- Les opérations et événements générés pendant la coupure sont conservés localement avec leur origine, leur rattachement à la station et leur date et heure d'enregistrement, jusqu'à confirmation de leur intégration dans la plateforme centrale.
- Après rétablissement de la communication, la synchronisation et la réconciliation des données locales et centrales sont effectuées et confirmées avant le retour de la station dans les disponibilités proposées aux nouvelles réservations à distance.
- La borne locale ne modifie aucune règle métier, aucun tarif ni aucune limite de fonctionnement définie centralement. Elle ne prend aucune décision commerciale autonome.

**Paramètres à spécifier :** durée maximale du fonctionnement dégradé ; conditions de déclenchement et de détection de la coupure ; liste des opérations autorisées et suspendues ; conditions de validité des règles et paramètres locaux ; informations nécessaires à la vérification locale des disponibilités et des autorisations ; moyens de paiement pouvant être confirmés localement ; conditions de connectivité du parcours autonome par smartphone ; conditions de synchronisation et de réconciliation ; conditions autorisant le retour aux nouvelles réservations à distance.

**Traçabilité :**
- DOC-01 §7.2 : responsabilités de la borne locale en matière de communication avec les capsules, de collecte des événements et de traitement local autorisé.
- DOC-01 §7.4 : répartition des responsabilités entre plateforme centrale, borne locale et équipements des capsules.
- DOC-01 §§7.5.1 à 7.5.6 : fonctionnement dégradé, opérations autorisées et suspendues, exécution des autorisations, conservation des événements, synchronisation, réconciliation et limites de l'autonomie locale.
- DOC-02 DMB-43 : continuité opérationnelle locale, conservation et synchronisation des événements.
- DOC-02 DMB-44 : continuité des sessions et autorisations d'accès existantes.
- DOC-02 DMB-45 : traitement limité des nouvelles demandes locales et conditions des parcours assisté et autonome.
- DOC-02 DMB-46 : confirmation effective et vérifiable des paiements en fonctionnement dégradé.
- DOC-02 DMB-47 : suspension des réservations distantes et prévention des doubles réservations.
- DOC-02 DMB-48 : surveillance de la connectivité et identification des états de connexion.
- DOC-02 DMB-49 : synchronisation et réconciliation après reconnexion.
- DOC-03 §7.6 (FR-RES-001 à FR-RES-008) : détection des déconnexions, suspension des réservations distantes, continuité des autorisations, traitement local des demandes, parcours autonome, confirmation des paiements, conservation des événements et synchronisation après reconnexion.
#### NFR-AVL-003 — Défaillances distinctes et confinement des incidents

**Statut : VALIDÉE**

**Exigence :** Le système doit distinguer les conséquences d'une perte de connexion Internet, d'une perte de communication entre la borne locale et une capsule, d'une perte de communication avec le dispositif de contrôle d'accès et d'une défaillance de la borne locale. Une défaillance affectant un composant ne doit pas entraîner automatiquement l'indisponibilité des composants non concernés lorsque leur fonctionnement indépendant est autorisé et vérifiable.

**Critères de vérification :**
- Chaque catégorie de défaillance fait l'objet de scénarios de test distincts.
- Les conséquences sur les capsules concernées et non concernées sont conformes aux décisions métier.
- Les opérations suspendues et les opérations maintenues sont identifiables.
- Les incidents et les actions de reprise sont traçables.

**Paramètres à spécifier :** délais de détection, mécanismes de signalement et procédures de reprise par type de défaillance.

**Traçabilité :** DOC-01 §§7.5 et 7.6 ; DMB-47 à DMB-51 ; DOC-03 §7.6.

#### NFR-AVL-004 — Dégradation maîtrisée

**Statut : VALIDÉE**

**Exigence :** Lorsqu'une fonction, un équipement ou une dépendance nécessaire à une opération devient indisponible ou ne permet plus de vérifier les conditions requises, le système doit adopter un comportement dégradé explicite et maîtrisé.

Les effets de cette indisponibilité doivent être limités aux fonctions et opérations concernées, sans entraîner automatiquement la suspension des autres fonctions dont le fonctionnement demeure autorisé et vérifiable.

Le système ne doit jamais présenter comme disponible, réalisable, acceptée ou confirmée une opération dont les préconditions ou les résultats ne peuvent pas être vérifiés. Selon les règles applicables, cette opération doit être refusée, suspendue ou maintenue en attente jusqu'à ce que les conditions nécessaires puissent être vérifiées.

Aucune situation de dégradation ne doit permettre de contourner les contrôles métier et les conditions obligatoires relatifs notamment au paiement, aux autorisations d'accès, à la sécurité des personnes et aux habilitations des utilisateurs.

**Critères de vérification :**
- Les fonctions et opérations indisponibles sont identifiées pour chaque scénario de dégradation.
- Les fonctions et opérations non concernées continuent de fonctionner lorsque leur fonctionnement indépendant est autorisé et vérifiable.
- Les utilisateurs concernés reçoivent une information adaptée à la situation réelle et à ses conséquences sur l'opération demandée.
- Une opération dont les préconditions ne peuvent pas être vérifiées n'est jamais présentée comme acceptée ou confirmée.
- Les opérations concernées sont refusées, suspendues ou maintenues en attente conformément aux règles métier applicables.
- La dégradation ne permet aucun contournement des contrôles de paiement, d'autorisation d'accès, de sécurité ou d'habilitation.
- Le rétablissement d'une fonction ou d'une dépendance ne provoque pas la reprise automatique d'une opération lorsque des vérifications préalables restent nécessaires.

**Paramètres à spécifier :** classification des fonctions et dépendances selon leur criticité, comportements autorisés pour chaque situation de dégradation, conditions de refus ou de mise en attente des opérations, informations à communiquer aux utilisateurs concernés et conditions de rétablissement et de reprise.

**Traçabilité :**
- DOC-01 §§7.5.1 à 7.5.6 et §7.6.
- DOC-02 DMB-06, DMB-24 et DMB-45 à DMB-51.
- DOC-03 §7.2 (FR-FIN-009 à FR-FIN-011), §7.3 (FR-ACC-001), §7.5 (FR-GOV-002 et FR-GOV-003) et §7.6 (FR-RES-002 à FR-RES-010).

### 5.3 Fiabilité et intégrité des données

#### NFR-REL-001 — Préservation de l'intégrité des opérations

**Statut : VALIDÉE**

**Exigence :**

Le système doit préserver la cohérence, l'intégrité et l'exactitude des données relatives aux réservations, paiements, remboursements, autorisations d'accès, sessions, capsules et opérations d'exploitation.

Cette préservation doit être garantie y compris lorsque plusieurs actions concurrentes portent sur des données liées, lorsqu'une opération est interrompue pendant son exécution ou lorsqu'un traitement doit être repris à la suite d'une défaillance.

Le système doit empêcher qu'une interruption, une répétition de traitement ou une concurrence entre opérations conduise à des états incohérents, à la perte d'une opération validée ou à son exécution ou sa comptabilisation multiple.

**Critères de vérification :**
- Des scénarios de concurrence sont exécutés sur les opérations critiques afin de vérifier la cohérence des résultats et l'absence de validations incompatibles.
- Des scénarios d'interruption et de reprise sont exécutés afin de vérifier que les opérations conservent un état cohérent et identifiable.
- Les états enregistrés ne présentent pas de contradiction entre les objets liés.
- Les opérations financières ne sont ni perdues ni comptabilisées plusieurs fois du fait d'une reprise, d'une répétition de requête ou d'un traitement concurrent.
- Les autorisations d'accès et les sessions restent cohérentes avec les états et les conditions métier dont elles dépendent.
- Les résultats des tests sont conservés.

**Traçabilité :** DMB-06, DMB-17 à DMB-24, DMB-25 à DMB-29, DMB-43 à DMB-49 ; DOC-03 §§7.1 à 7.6.

#### NFR-REL-002 — Résistance aux répétitions et reprises de traitement

**Statut : VALIDÉE**

**Exigence :**

Le système doit traiter de manière contrôlée les messages, événements et demandes susceptibles d'être retransmis à la suite d'une erreur de communication, d'une interruption ou d'une reprise de traitement.

Il doit pouvoir identifier les traitements déjà reçus ou exécutés afin d'empêcher qu'une répétition technique provoque involontairement la création d'une seconde opération métier, la duplication d'un événement ou la répétition d'un effet déjà produit.

La reprise des transmissions et des traitements interrompus doit préserver la traçabilité des opérations, leur état de traitement et la cohérence des données, y compris lors de la synchronisation et de la réconciliation des événements conservés localement après une interruption de communication.

**Critères de vérification :**
- Les messages et demandes retransmis sont soumis à des règles d'identification permettant de reconnaître les répétitions d'un même traitement.
- Les événements déjà intégrés ne sont pas enregistrés une seconde fois comme de nouvelles opérations métier.
- Deux demandes métier distinctes ne sont pas considérées comme des doublons au seul motif qu'elles présentent un contenu identique.
- Les transmissions interrompues peuvent être reprises sans perte de traçabilité ni répétition involontaire des effets déjà produits.
- La synchronisation et la réconciliation des événements conservés localement ne provoquent pas de duplication des opérations déjà intégrées.
- Les répétitions et anomalies non résolues sont identifiées, tracées et signalées.
- Les résultats des tests sont conservés.

**Paramètres à spécifier :**
- Règles d'identification des messages, événements et demandes.
- Références permettant de distinguer les traitements distincts des retransmissions.
- Stratégie de reprise des transmissions et des traitements interrompus.
- Règles de conservation des références de traitement et des informations nécessaires à la détection des répétitions.

**Traçabilité :** DMB-49 ; DOC-01 §7.5.4 ; DOC-03 FR-RES-007, FR-RES-008 et exigences de synchronisation et de réconciliation.

#### NFR-REL-003 — Fiabilité de la référence temporelle

**Statut : VALIDÉE**

**Exigence :**

Les composants qui produisent ou vérifient des événements horodatés ou des périodes de validité doivent s'appuyer sur une référence temporelle suffisamment fiable pour garantir la cohérence chronologique des opérations, la vérification des périodes de validité et la traçabilité des événements.

En fonctionnement dégradé, la borne locale doit notamment disposer d'une référence temporelle suffisamment fiable pour vérifier les périodes de validité des autorisations exécutées localement et horodater les événements générés pendant une interruption de communication avec la plateforme centrale.

Le système doit détecter et signaler toute perte de fiabilité de la référence temporelle ou tout écart dépassant les tolérances définies.

Une opération dont l'exécution dépend d'une vérification temporelle ne doit pas être confirmée lorsque cette vérification ne peut pas être effectuée de manière fiable.

**Critères de vérification :**
- Les sources de référence temporelle des composants concernés sont identifiées et leur fiabilité peut être évaluée.
- La borne locale conserve une référence temporelle suffisamment fiable pendant une interruption de communication centrale pour vérifier les périodes de validité des autorisations et horodater les événements locaux.
- Les écarts d'horloge dépassant les tolérances définies sont détectables et signalés.
- Les opérations nécessitant une vérification temporelle fiable ne sont pas confirmées lorsque cette condition ne peut plus être satisfaite.
- Les essais couvrent les situations de déconnexion, de dérive temporelle, de perte de fiabilité de la référence locale et de rétablissement de la synchronisation.
- Les résultats des tests sont conservés.

**Paramètres à spécifier :**
- Tolérance de dérive temporelle admissible.
- Sources de référence temporelle et éventuelles sources de secours.
- Conditions permettant de considérer une référence temporelle comme fiable.
- Comportement du système en cas de perte ou d'insuffisance de synchronisation temporelle.
- Règles de resynchronisation et de correction après rétablissement de la communication.

**Traçabilité :** DOC-01 §7.5.3 et §12, principe 11 ; DMB-43 à DMB-49 ; DOC-03 §4, principe 11, et §11.4.

#### NFR-REL-004 — Conservation de l'origine et de l'historique des événements

**Statut : VALIDÉE**

**Exigence :**

Le système doit préserver les informations permettant d'identifier l'origine, le rattachement, l'horodatage et l'historique des événements opérationnels qu'il enregistre ou échange entre les composants locaux et centraux.

Ces informations doivent rester associées aux événements tout au long de leur enregistrement, de leur transmission, de leur synchronisation, de leur réconciliation et de leur consultation.

Le système doit permettre de retrouver la provenance des événements et de reconstituer la succession des opérations et des changements d'état, sans perte des informations d'origine lors des échanges entre les composants locaux et centraux.

**Critères de vérification :**
- Chaque événement peut être rattaché à sa station, à son composant d'origine et, lorsque cela s'applique, à sa capsule ou à son opération métier.
- Lorsque l'événement résulte d'une action d'un utilisateur ou d'un acteur identifié, son origine permet également de retrouver l'auteur de cette action.
- L'origine locale ou centrale d'un événement reste identifiable après transmission, synchronisation et réconciliation.
- L'horodatage initial de l'événement est préservé lors de sa transmission et de son intégration centrale, sans être remplacé par l'horodatage de réception ou d'intégration.
- Les changements d'état et les événements successifs peuvent être reconstitués à partir de l'historique conservé.
- Les informations d'origine et de rattachement ne sont pas perdues à la suite d'une interruption de communication ou d'une synchronisation.
- Les résultats des tests sont conservés.

**Traçabilité :** DMB-36, DMB-37, DMB-49 ; DOC-03 FR-GOV-003, FR-RES-007 et FR-RES-008 ; §§4, 7.4, 7.5 et 7.6.

### 5.4 Sécurité du système et des accès

#### NFR-SEC-001 — Authentification des utilisateurs et des composants

**Statut : VALIDÉE**

**Exigence :**

Les accès aux fonctions internes de RAHTI et les communications entre composants nécessitant une relation de confiance doivent être protégés par des mécanismes d'identification et d'authentification adaptés à la nature des acteurs concernés et à la sensibilité des opérations réalisées.

Le système doit permettre de distinguer les identités des utilisateurs de celles des composants logiciels et des équipements participant aux échanges sécurisés.

L'identité à l'origine d'une opération sensible doit pouvoir être retrouvée, qu'elle résulte d'une action humaine ou d'une opération exécutée par un composant du système.

Les mécanismes d'authentification doivent également permettre de prendre en compte les situations de désactivation, de suspension ou de révocation des identifiants et des moyens d'authentification concernés.

**Critères de vérification :**

- Les catégories d'utilisateurs et de composants nécessitant une identification et une authentification sont identifiées.
- Les accès non authentifiés aux fonctions internes protégées sont refusés.
- Les échanges nécessitant une authentification entre composants ne sont acceptés que lorsque les identités et les conditions de confiance requises sont vérifiées.
- L'identité de l'utilisateur ou du composant à l'origine d'une opération sensible peut être retrouvée dans les traces correspondantes.
- Les identifiants et moyens d'authentification associés à un compte suspendu, désactivé ou révoqué ne permettent plus les accès concernés.
- Les mécanismes d'authentification retenus sont documentés et soumis à une revue de sécurité.

**Paramètres à spécifier :**

- Catégories d'utilisateurs et de composants soumis à authentification.
- Mécanismes d'authentification applicables à chaque catégorie.
- Cycle de vie des identifiants et moyens d'authentification.
- Modalités d'authentification des composants locaux et centraux.
- Conditions éventuelles d'authentification renforcée.
- Articulation entre l'authentification des utilisateurs, l'identification du personnel pour le pointage et les moyens d'accès des clients aux capsules.

**Traçabilité :** DOC-01 §§7 et 12 ; DMB-35, DMB-36, DMB-67, DMB-79, DMB-80, DMB-84 à DMB-86 ; DOC-03 §7.5, notamment FR-GOV-001 à FR-GOV-003.

#### NFR-SEC-002 — Principe du moindre privilège et cloisonnement

**Statut : VALIDÉE**

**Exigence :**

Les utilisateurs, services logiciels et composants de RAHTI ne doivent disposer que des droits et autorisations nécessaires à l'exécution de leurs responsabilités et des opérations relevant de leur périmètre.

L'accès aux fonctions, aux informations et aux ressources doit être contrôlé selon les responsabilités effectivement attribuées, les habilitations applicables et les périmètres opérationnels concernés.

Les données et opérations propres à chaque station doivent être protégées contre les accès et interventions provenant d'autres périmètres, sauf autorisation explicite correspondant aux responsabilités attribuées.

La gestion, la modification, le renouvellement et la révocation des habilitations doivent respecter les responsabilités de l'administration centrale définies par les règles métier.

**Critères de vérification :**

- Les droits accordés aux utilisateurs et aux composants peuvent être rapprochés de leurs responsabilités et opérations autorisées.
- Un utilisateur ne peut accéder qu'aux fonctions et informations relevant de ses habilitations.
- Un utilisateur limité à une station ne peut pas consulter, modifier ou administrer les informations d'une autre station sans habilitation explicite.
- Les tentatives d'accès ou d'opération hors périmètre sont refusées.
- Les opérations sensibles effectuées dans un périmètre sont traçables.
- Les habilitations peuvent être réexaminées, renouvelées ou révoquées par les acteurs autorisés.
- Une habilitation expirée ou révoquée ne permet plus d'effectuer les opérations qui en dépendent.

**Paramètres à spécifier :**

- Modèle de gestion des rôles, responsabilités et habilitations.
- Granularité des droits d'accès aux fonctions, données et ressources.
- Modalités de réexamen des habilitations.
- Procédures de renouvellement, suspension et révocation.
- Règles de gestion des délégations éventuelles.
- Modalités de contrôle des accès entre les composants centraux et locaux.

**Traçabilité :** DOC-01 §§7 et 12 ; DMB-35 à DMB-37, DMB-67, DMB-78 à DMB-80 ; DOC-03 §7.5, notamment FR-GOV-001 à FR-GOV-003.

#### NFR-SEC-003 — Protection des secrets et des codes

**Statut : VALIDÉE**

**Exigence :**

Les mots de passe, codes personnels, moyens d'accès, clés cryptographiques et autres secrets utilisés par RAHTI doivent être protégés contre la divulgation, l'accès non autorisé, l'exposition accidentelle et toute utilisation non autorisée.

Les secrets ne doivent pas être exposés en clair aux utilisateurs, responsables ou composants qui ne sont pas autorisés à les connaître.

Les mécanismes de conservation, de vérification et d'utilisation des secrets doivent garantir un niveau de protection adapté à leur fonction et à la sensibilité des opérations auxquelles ils donnent accès.

Les opérations de création, d'activation, de remplacement, de réinitialisation et de révocation des secrets doivent respecter les règles métier applicables et permettre leur traçabilité.

La compromission ou la perte d'un secret doit pouvoir être traitée sans permettre la réutilisation non autorisée du moyen remplacé ou révoqué.

**Critères de vérification :**

- Les secrets ne sont pas exposés en clair dans les interfaces, journaux, rapports ou informations accessibles aux personnes non autorisées.
- Les mécanismes de conservation et de vérification des secrets sont documentés et soumis à une revue de sécurité.
- Les procédures de création, d'activation, de réinitialisation, de remplacement et de révocation respectent les règles métier validées.
- Un ancien moyen d'accès révoqué ne permet plus d'accéder à la capsule concernée.
- Les codes personnels du personnel restent confidentiels et ne sont pas consultables en clair par les responsables.
- Les procédures de récupération et de réinitialisation ne révèlent jamais l'ancien secret en clair.
- Les essais de sécurité vérifient qu'une personne non autorisée ne peut pas obtenir les secrets protégés à partir des interfaces, journaux ou mécanismes de conservation accessibles.

**Paramètres à spécifier :**

- Exigences de longueur, de complexité et d'unicité des codes lorsqu'elles sont applicables.
- Mécanismes cryptographiques de conservation et de vérification.
- Gestion et protection des clés cryptographiques.
- Modalités de génération et de remplacement des moyens d'accès.
- Procédures de réinitialisation et de révocation.
- Règles de renouvellement et de durée de validité des secrets.
- Limites applicables aux tentatives incorrectes et modalités de protection correspondantes.

**Traçabilité :** DOC-01 §§7 et 12 ; DMB-25 à DMB-29, DMB-84 à DMB-86 ; DOC-03 §7.5 et exigences relatives aux accès clients et à la gestion du personnel.
#### NFR-SEC-004 — Protection des communications

**Statut : VALIDÉE**

**Exigence :**

Les communications entre les composants de la plateforme centrale, les bornes locales, les terminaux, les équipements des capsules et les services externes doivent être protégées contre les accès non autorisés, l'usurpation d'identité, l'altération des informations et toute utilisation non autorisée des échanges.

Les mécanismes de protection doivent être adaptés à la nature des communications, à la sensibilité des informations échangées et aux capacités effectives des composants concernés.

Les échanges nécessitant une relation de confiance doivent permettre de vérifier l'identité des extrémités concernées et l'intégrité des informations transmises.

Les limitations techniques des équipements physiques ou des interfaces de communication doivent être identifiées, documentées et prises en compte dans les spécifications spécialisées, sans conduire à considérer comme fiables des échanges dont l'origine ou l'intégrité ne peut pas être suffisamment vérifiée.

**Critères de vérification :**

- Les catégories de flux de communication entre les composants et systèmes externes sont recensées.
- La sensibilité et les exigences de protection applicables aux différents flux sont identifiées.
- Les mécanismes de protection retenus sont documentés pour chaque catégorie de communication.
- Les essais vérifient le rejet des échanges provenant de sources non autorisées ou présentant une altération détectable.
- Les échanges nécessitant une authentification des extrémités font l'objet d'une vérification de leur identité.
- Les limitations des interfaces matérielles ou des équipements qui ne permettent pas d'appliquer directement certains mécanismes de protection sont identifiées et traitées.
- Les communications sensibles ne sont pas considérées comme fiables lorsque leur origine ou leur intégrité ne peut pas être vérifiée conformément aux exigences applicables.

**Paramètres à spécifier :**

- Protocoles de communication applicables aux différentes catégories de flux.
- Mécanismes cryptographiques de confidentialité et d'intégrité.
- Modalités d'authentification des extrémités.
- Gestion des certificats, clés et secrets de communication.
- Conditions de renouvellement et de révocation des moyens d'authentification.
- Exigences applicables aux communications locales pendant les interruptions de connexion centrale.
- Mesures compensatoires pour les équipements dont les capacités de protection sont limitées.

**Traçabilité :** DOC-00 §§8 et 9 ; DOC-01 §§7, 11 et 12 ; DOC-03 §6.2.

#### NFR-SEC-005 — Comportement sûr en cas d'incertitude

**Statut : VALIDÉE**

**Exigence :**

Lorsqu'une information nécessaire à une opération sensible est absente, invalide, expirée, incohérente ou impossible à vérifier, le système doit appliquer un comportement qui ne confère aucun droit, privilège ou autorisation qui ne soit justifié par les informations disponibles et les règles métier applicables.

Une opération dont les conditions préalables ne peuvent pas être suffisamment vérifiées ne doit pas être considérée comme autorisée ou réussie.

Le traitement de l'incertitude doit être limité aux opérations et fonctions concernées, sans provoquer une interruption injustifiée des autres fonctions pouvant continuer à fonctionner dans des conditions maîtrisées.

Les situations d'incertitude doivent être traitées selon leur nature, avec un refus, une mise en attente ou un autre comportement contrôlé compatible avec les règles métier applicables.

**Critères de vérification :**

- Les scénarios d'informations absentes, invalides, expirées, incohérentes ou non vérifiables sont identifiés et testés.
- Une autorisation d'accès n'est pas délivrée lorsque la confirmation du paiement intégral ou la validité de l'autorisation ne peut pas être établie conformément aux exigences fonctionnelles.
- Un paiement dont le résultat reste incertain demeure en attente et ne déclenche aucune autorisation d'accès.
- Une opération dont le résultat ne peut pas être confirmé n'est pas silencieusement considérée comme réussie.
- Les opérations refusées ou mises en attente conservent un état identifiable et traçable.
- Les motifs du refus ou de la mise en attente peuvent être retrouvés et expliqués aux acteurs autorisés.
- L'incertitude affectant une fonction ne provoque pas automatiquement le blocage des autres fonctions qui peuvent continuer à fonctionner dans des conditions autorisées.
- Les comportements appliqués en fonctionnement dégradé restent conformes aux règles métier validées.

**Paramètres à spécifier :**

- Catégories d'informations critiques et conditions de vérification.
- Traitement des informations expirées, incohérentes ou non disponibles.
- Conditions de refus, de mise en attente et de reprise des opérations.
- Modalités de vérification des paiements et des autorisations.
- Règles de traitement des résultats incertains.
- Modalités de traçabilité et de notification des situations concernées.

**Traçabilité :** DOC-01 §§7 et 12 ; DMB-06, DMB-24, DMB-28, DMB-43, DMB-45 et DMB-46 ; DOC-03 FR-FIN-009 à FR-FIN-011, FR-ACC-006 et exigences relatives au fonctionnement dégradé.

#### NFR-SEC-006 — Réduction de la surface d'attaque et gestion des vulnérabilités

**Statut : VALIDÉE**

**Exigence :**

Les composants logiciels de RAHTI doivent être conçus, configurés et maintenus de manière à limiter leur exposition aux accès, interfaces, services et dépendances qui ne sont pas nécessaires à leurs responsabilités.

Les composants centraux et locaux doivent faire l'objet de mesures permettant d'identifier, d'évaluer et de traiter les vulnérabilités susceptibles de compromettre la confidentialité, l'intégrité, la disponibilité ou le fonctionnement sécurisé du système.

Les mises à jour de sécurité et les corrections doivent être évaluées, déployées et suivies selon des procédures contrôlées adaptées à la nature des composants concernés.

L'état de traitement des vulnérabilités et des mises à jour doit pouvoir être vérifié et retracé.

**Critères de vérification :**

- Les composants logiciels, interfaces, services et dépendances exposés sont inventoriés.
- Les fonctionnalités, services et accès qui ne sont pas nécessaires peuvent être désactivés ou supprimés.
- Les configurations des composants limitent les accès et services aux besoins réels de leur fonctionnement.
- Les vulnérabilités affectant les composants et leurs dépendances font l'objet d'un processus d'identification, d'évaluation, de priorisation et de traitement.
- Les mesures de traitement retenues sont documentées et leur état d'avancement peut être suivi.
- Les mises à jour de sécurité sont évaluées avant leur déploiement.
- Le déploiement des mises à jour sur les composants centraux et locaux est traçable.
- Le résultat des mises à jour peut être vérifié et les échecs de déploiement sont identifiables.
- Les vulnérabilités qui ne peuvent pas être corrigées immédiatement font l'objet de mesures de traitement adaptées et documentées.

**Paramètres à spécifier :**

- Périodicité des évaluations de sécurité et des analyses de vulnérabilités.
- Sources utilisées pour identifier les vulnérabilités des composants et dépendances.
- Critères de qualification et de priorisation des vulnérabilités.
- Délais de traitement selon la criticité.
- Procédures d'application et de vérification des mises à jour.
- Modalités de déploiement des mises à jour sur les composants centraux et locaux.
- Procédures de retour arrière et de récupération après un déploiement défaillant.
- Responsabilités relatives au suivi et au traitement des vulnérabilités.

**Traçabilité :** DOC-00 §§8 et 9 ; DOC-01 §12 ; DOC-03 §6.2.

### 5.5 Confidentialité et protection des données

#### NFR-PRIV-001 — Minimisation et finalité des données

**Statut : VALIDÉE**

**Exigence :**

Les données personnelles et opérationnelles traitées par RAHTI doivent être limitées aux informations nécessaires aux finalités métier, fonctionnelles, opérationnelles, financières, administratives et de sécurité définies pour le système.

Le système ne doit pas introduire de collecte ou de traitement de données client incompatibles avec le principe d'absence de compte personnel et d'identification civile obligatoire défini dans les références métier et fonctionnelles validées.

En particulier, l'utilisation du service par un client ne doit pas être conditionnée à la fourniture de son nom, de son prénom, d'une pièce d'identité, d'un numéro de téléphone ou d'une adresse électronique, ni à la création d'un compte personnel.

Toute collecte ou tout traitement de données supplémentaires doit être justifié par une finalité identifiée, faire l'objet d'une validation préalable et respecter les obligations applicables.

**Critères de vérification :**
- Les catégories de données traitées par RAHTI et leurs finalités sont documentées.
- Les données collectées sont limitées à celles nécessaires aux finalités prévues.
- Les parcours clients peuvent être réalisés sans les données d'identification civile ou les coordonnées personnelles que les exigences validées n'imposent pas.
- Aucune création de compte personnel ni collecte obligatoire de données d'identification civile du client n'est introduite dans les parcours du service.
- Toute donnée supplémentaire envisagée fait l'objet d'une justification et d'une validation avant son intégration dans les traitements.
- Les traitements réalisés restent cohérents avec les finalités documentées.

**Paramètres à spécifier :**
- Inventaire des catégories de données traitées.
- Finalités associées à chaque catégorie.
- Données strictement nécessaires aux différentes opérations du système.
- Procédure de justification et de validation des nouvelles collectes ou des nouveaux traitements.

**Traçabilité :** DMB-27, DMB-41 et DMB-42 ; DOC-03 FR-GOV-007 et FR-GOV-008.
#### NFR-PRIV-002 — Accès limité aux données et confidentialité

**Statut : VALIDÉE**

**Exigence :**

Les données des clients, du personnel, des paiements et de l'exploitation doivent être accessibles uniquement aux utilisateurs et composants disposant des habilitations nécessaires et d'un besoin opérationnel correspondant à leurs responsabilités et à leur périmètre d'intervention.

Le système doit empêcher toute consultation, extraction, communication ou utilisation de données par un acteur ou un composant non autorisé.

Les restrictions de confidentialité doivent s'appliquer aux accès directs aux données ainsi qu'aux informations présentées dans les interfaces, les rapports, les exports, les journaux, les notifications et les autres supports de restitution.

Les données accessibles à un utilisateur doivent être limitées à celles nécessaires à l'exercice de ses responsabilités. L'accès aux informations d'une station ne doit pas permettre d'accéder aux données d'une autre station sans habilitation explicite.

**Critères de vérification :**
- Les catégories de données sont associées à des règles d'accès documentées.
- Les droits d'accès sont déterminés selon les responsabilités attribuées, les habilitations et les périmètres opérationnels.
- Les accès non autorisés aux données sont refusés.
- Un utilisateur ne peut consulter que les données relevant de ses habilitations et de son périmètre.
- Les données d'une station ne sont pas accessibles aux utilisateurs d'une autre station sans autorisation explicite.
- Les données sensibles ne sont pas exposées dans des interfaces, rapports, exports, journaux ou notifications destinés à des acteurs non autorisés.
- Les contrôles de confidentialité couvrent les consultations, les extractions et les restitutions de données.
- Les accès et opérations sensibles restent traçables conformément aux règles de gouvernance et d'audit.

**Paramètres à spécifier :**
- Classification des catégories de données selon leur sensibilité.
- Règles d'accès et de consultation par catégorie de données.
- Restrictions applicables aux rapports, exports et notifications.
- Conditions d'accès aux données centralisées et aux données propres à chaque station.
- Règles de protection des données dans les interfaces et les journaux.
- Modalités de contrôle et de vérification des accès.

**Traçabilité :** DMB-36, DMB-37, DMB-41, DMB-42, DMB-67 et DMB-78 ; DOC-03 §7.5, FR-GOV-002, FR-GOV-003, FR-GOV-007 et FR-GOV-008.

#### NFR-PRIV-003 — Conservation et suppression maîtrisées

**Statut : VALIDÉE**

**Exigence :**

Les durées de conservation, les règles d'archivage et les conditions de suppression ou d'anonymisation des données traitées par RAHTI doivent être définies selon leur nature, leur finalité et les obligations opérationnelles, financières, administratives et réglementaires applicables.

Le système doit permettre l'application des règles de conservation approuvées et garantir que les données ne sont pas conservées au-delà des durées autorisées, sauf lorsqu'une obligation ou une nécessité de conservation dûment justifiée l'exige.

La suppression ou l'anonymisation des données ne doit pas entraîner la disparition des éléments qui doivent être conservés pour assurer la traçabilité des opérations, l'historique des décisions, le suivi des responsabilités ou le respect des obligations applicables.

Les opérations de conservation, d'archivage, de suppression ou d'anonymisation doivent pouvoir être contrôlées et leur exécution vérifiée.

**Critères de vérification :**
- Une politique de conservation est définie pour chaque catégorie de données.
- Les durées et les règles de conservation sont déterminées et approuvées avant la mise en exploitation des traitements concernés.
- Les règles distinguent les données opérationnelles, financières, administratives, les données du personnel et les journaux d'audit.
- Le système permet d'appliquer les règles de conservation et de suppression approuvées.
- Les données arrivées à échéance sont traitées conformément aux règles applicables.
- Les données soumises à une obligation de conservation ne sont pas supprimées prématurément.
- Les opérations de suppression ou d'anonymisation ne compromettent pas les éléments qui doivent rester disponibles pour la traçabilité et l'audit.
- Les exceptions aux règles normales de conservation sont justifiées et tracées.
- L'application des règles de conservation, d'archivage et de suppression peut être vérifiée.

**Paramètres à spécifier :**
- Durées de conservation par catégorie de données.
- Obligations opérationnelles, financières, administratives et réglementaires applicables.
- Conditions et modalités d'archivage.
- Conditions et modalités de suppression et d'anonymisation.
- Règles de conservation des journaux d'audit et des historiques.
- Traitement des exceptions et des obligations particulières de conservation.
- Responsabilités relatives à l'approbation et au contrôle de ces règles.

**Traçabilité :** DMB-36, DMB-37, DMB-78 et DMB-79 ; DOC-03 FR-GOV-003, FR-GOV-007 et FR-GOV-008.
#### NFR-PRIV-004 — Conditions de conformité des contrôles visuels de présence

**Statut : VALIDÉE**

**Exigence :**

Les mécanismes informatiques associés aux contrôles visuels aléatoires et inopinés de présence doivent respecter les limites et conditions définies dans les décisions métier et les exigences fonctionnelles validées.

Ces contrôles doivent être réalisés sous forme de communications visuelles en direct avec les employés enregistrés comme présents, conformément aux modalités autorisées.

Le système ne doit pas mettre en place de vidéosurveillance continue, de reconnaissance faciale automatisée ni d'enregistrement systématique des communications dans le cadre de ces contrôles.

Les résultats des contrôles doivent permettre de distinguer un contrôle réussi, une anomalie constatée, une absence de réponse et un problème technique. Une absence de réponse ou un problème technique ne doit pas être automatiquement interprété comme une preuve d'absence ou comme un motif de sanction à l'encontre de l'employé.

La conception et le déploiement de cette fonctionnalité doivent être conditionnés à la vérification préalable du cadre juridique applicable, à l'information des employés et à l'accomplissement des formalités requises.

La fonctionnalité ne doit pas être activée tant que ces conditions préalables ne sont pas satisfaites.

**Critères de vérification :**
- Les contrôles visuels concernent uniquement les employés enregistrés comme présents.
- Les contrôles sont déclenchés conformément aux responsabilités définies dans les exigences fonctionnelles.
- Les résultats distinguent un contrôle réussi, une anomalie constatée, une absence de réponse et un problème technique.
- Une absence de réponse ou un problème technique ne constitue pas automatiquement une preuve d'absence ou un motif de sanction.
- Aucune vidéosurveillance continue n'est mise en place dans le cadre de ces contrôles.
- Aucune reconnaissance faciale automatisée n'est utilisée.
- Aucune communication n'est enregistrée systématiquement.
- Le cadre juridique applicable est vérifié avant toute activation.
- Les employés sont informés et les formalités requises sont accomplies avant le déploiement.
- La fonctionnalité reste désactivée tant que les conditions préalables ne sont pas satisfaites.

**Paramètres à spécifier :**
- Modalités de vérification préalable du cadre juridique applicable.
- Conditions d'information des employés.
- Formalités requises avant la conception définitive et l'activation.
- Responsabilités relatives à la vérification et à l'autorisation de mise en service.
- Modalités de contrôle du respect des limites définies pour cette fonctionnalité.

**Traçabilité :** DMB-87 ; DOC-03 FR-HR-020 et FR-HR-021.
### 5.6 Évolutivité et capacité d'extension

#### NFR-SCAL-001 — Évolution du pilote vers un réseau multi-stations

**Statut : VALIDÉE**

**Exigence :** Le système doit pouvoir évoluer de l'installation pilote d'une station comprenant quatre capsules vers un réseau comprenant plusieurs stations et un parc de capsules plus important, sans remise en cause des principes de séparation des responsabilités, de cloisonnement des données et de gestion centralisée.

**Critères de vérification :**
- Le périmètre initial du pilote et les scénarios d'extension sont documentés.
- Les essais d'évolutivité couvrent une configuration supérieure au pilote.
- L'ajout d'une station ne nécessite pas de modifier les données ou les droits des autres stations de manière non autorisée.
- Les objectifs de capacité et de performance sont réévalués pour chaque palier de croissance approuvé.

**Paramètres à spécifier :** nombre cible de stations, capsules par station, utilisateurs et volumes d'activité pour chaque palier.

**Traçabilité :** DOC-00 §§2, 3, 8 et 12 ; DOC-01 §§7 et 12 ; DOC-03 §6.1.

NFR-SCAL-002 — Extension fonctionnelle et technique maîtrisée
Statut : VALIDÉE

Exigence :

Le système doit permettre l'ajout de nouvelles fonctionnalités, l'évolution des fonctionnalités existantes et l'intégration de nouveaux équipements sans provoquer de régression involontaire des fonctions existantes ni compromettre la compatibilité des interfaces et des interactions qui doivent être maintenues. Toute évolution doit préserver la cohérence des responsabilités entre les composants et respecter les exigences métier, fonctionnelles et non fonctionnelles validées.

Critères de vérification :
- Les interfaces et les interactions entre les composants concernés sont documentées.
- Les évolutions font l'objet d'une analyse d'impact sur les exigences, les composants et les fonctionnalités existantes.
- Les tests de non-régression couvrent les fonctionnalités existantes affectées par les changements.
- La compatibilité des interfaces et des interactions devant être maintenues est vérifiée après chaque évolution concernée.
- Les versions et les changements déployés sont traçables.
Traçabilité : DOC-00 §§8 et 12 ; DOC-01 §§7 et 12 ; DOC-03 §§2 et 6.2.
### 5.7 Interopérabilité et indépendance vis-à-vis des fournisseurs

#### NFR-INT-001 — Interopérabilité avec les équipements compatibles

**Statut : VALIDÉE**

**Exigence :** Le système doit permettre l'intégration d'équipements de capsules et de composants provenant de fournisseurs différents, sous réserve qu'ils disposent des capacités et interfaces nécessaires au respect des fonctions et exigences de RAHTI.

**Critères de vérification :**
- Les interfaces et capacités nécessaires à l'intégration sont documentées.
- La compatibilité d'un équipement est évaluée au moyen de critères techniques définis.
- L'intégration d'un équipement compatible ne nécessite pas de modifier les règles métier centrales.
- Les limites ou incompatibilités d'un équipement sont identifiées avant son intégration.

**Paramètres à spécifier :** interfaces minimales, protocoles, exigences de compatibilité et processus de qualification des équipements.

**Traçabilité :** DOC-00 §§4, 7 et 8 ; DOC-01 §§7 et 11.

NFR-INT-002 — Maîtrise des dépendances externes
**Statut : VALIDÉE**

**Exigence :**

Les dépendances de RAHTI envers les services, prestataires, équipements et infrastructures externes nécessaires à son fonctionnement doivent être identifiées, documentées et prises en compte dans la conception et l'exploitation du système. Le système doit maîtriser les conséquences de leur indisponibilité, de leurs défaillances ou de réponses incertaines afin de préserver la cohérence des opérations, l'intégrité des données et le respect des règles métier applicables.

**Critères de vérification :**
- Les dépendances externes utilisées ou nécessaires au fonctionnement de RAHTI sont recensées, avec leurs responsabilités et les fonctions du système qui en dépendent.
- Les scénarios d'indisponibilité, d'interruption de communication ou de réponse incertaine des dépendances critiques sont documentés.
- Les opérations concernées appliquent un comportement conforme aux exigences fonctionnelles et aux règles métier validées lorsque l'une de leurs dépendances devient indisponible ou ne fournit pas de résultat vérifiable.
- Les défaillances des dépendances externes ne provoquent pas de validation injustifiée d'une opération, de perte de cohérence des données ou de contournement des contrôles métier.
- Lorsqu'une substitution ou une évolution d'une dépendance est envisagée, ses conséquences sur les fonctions, les interfaces et les opérations existantes font l'objet d'une analyse d'impact avant sa mise en œuvre.
Paramètres à spécifier : prestataires et services retenus, interfaces et responsabilités associées, engagements de service applicables, conditions de détection des défaillances, modalités de reprise et éventuelles solutions alternatives.

**Traçabilité** : DOC-00 §§5.6, 8 et 9 ; DOC-01 §§7, 11 et 12 ; DMB-17, DMB-23, DMB-24 et DMB-40 ; DOC-03 §§5.2.3, 7.2 et 7.5.
### 5.8 Maintenabilité et exploitabilité

####NFR-MAINT-001 — Modularité et séparation des responsabilités
**Statut : VALIDÉE**

**Exigence :**

L'organisation logicielle de RAHTI et les interfaces avec les équipements des capsules doivent préserver la séparation des responsabilités entre la plateforme centrale, la borne locale et les équipements des capsules, ainsi que la séparation des domaines fonctionnels. Les corrections et évolutions doivent pouvoir être circonscrites aux composants concernés, et leurs effets sur les autres composants doivent être maîtrisés.

**Critères de vérification :**
- Les responsabilités, interfaces et dépendances entre composants sont documentées.
- Chaque évolution ou correction fait l'objet d'une analyse permettant d'identifier les composants, domaines fonctionnels et interactions concernés.
- Les modifications sont limitées aux éléments concernés, sauf lorsque des changements complémentaires sont justifiés par l'analyse d'impact.
- Les tests de non-régression permettent de vérifier que les fonctionnalités non concernées restent opérationnelles.
**Traçabilité :** DOC-00 §§4.3, 8.2 et 8.6 ; DOC-01 §§7 et 12 ; DOC-03 §§5.2.1, 5.2.2 et 6.1.
####NFR-MAINT-002 — Diagnostic et maintenance du logiciel
**Statut : VALIDÉE**

**Exigence :**

Les composants logiciels doivent fournir les informations nécessaires au diagnostic des anomalies, à l'identification de leur origine et de leur périmètre, ainsi qu'au suivi des opérations de maintenance portant sur ces composants. Les informations disponibles provenant des composants locaux et des équipements doivent être prises en compte dans les limites de leurs capacités de remontée. Les informations de diagnostic doivent être protégées contre l'exposition de secrets et de données non nécessaires.

**Critères de vérification :**
- Les erreurs et états techniques significatifs utiles au diagnostic sont enregistrés selon des règles documentées.
- Les informations disponibles permettent de distinguer une défaillance centrale, locale, réseau ou liée à un équipement, dans les limites des informations effectivement remontées.
- Les interventions de maintenance portant sur les composants logiciels ainsi que les changements de version sont traçables.
- Les informations de diagnostic sont accessibles uniquement aux personnes habilitées et ne révèlent ni secrets ni données non nécessaires.
**Traçabilité :** DOC-00 §§4.2, 4.3, 8.4, 8.6 et 8.7 ; DOC-01 §§7.6 et 12 ; DMB-32 à DMB-34 ; DOC-03 §§5.2.1 et 7.4.

####NFR-MAINT-003 — Configuration contrôlée
**Statut : VALIDÉE**

**Exigence :**

Les paramètres qui influencent le fonctionnement de RAHTI doivent être identifiés, documentés et soumis à une gestion contrôlée permettant de connaître leur version et leur périmètre d'application. Leur création ou modification doit être réservée aux responsabilités habilitées et faire l'objet d'une traçabilité appropriée.

Les règles métier et les paramètres commerciaux centraux demeurent définis et modifiés par la plateforme centrale. La borne locale ne peut appliquer que les règles et paramètres qui lui ont été préalablement transmis et qui demeurent valides, sans pouvoir les créer ou les modifier de sa propre initiative.

**Critères de vérification :**
- Les catégories de configuration centrale et locale sont distinguées, notamment les paramètres métier et commerciaux centraux, les configurations techniques locales et les paramètres diffusés pour le fonctionnement dégradé.
- Toute modification de configuration est associée à son origine, à sa date et heure, à son périmètre d'application et à la version concernée.
- Les modifications effectuées sans les habilitations ou autorisations requises sont refusées.
- Les paramètres transmis à la borne locale pour le fonctionnement dégradé disposent d'une version et d'un état de validité vérifiables ; les paramètres expirés, invalides ou dont la validité ne peut pas être vérifiée ne sont pas appliqués.
**Traçabilité :** DMB-13 à DMB-16, DMB-33, DMB-35 à DMB-37, DMB-47 à DMB-49 ; DOC-01 §§7.1, 7.2 et 7.5 ; DOC-03 §§7.2, 7.4 et 7.5.
### 5.9 Traçabilité, supervision et observabilité

####NFR-OBS-001 — Observabilité de l'état des composants
**Statut : VALIDÉE**

**Exigence :**

Le système doit fournir des informations suffisantes et actualisées, dans les limites des informations effectivement disponibles, pour connaître et distinguer les états de fonctionnement des composants centraux et locaux, des communications et des équipements surveillés. Il doit permettre d'identifier les défaillances et les pertes de communication sans assimiler automatiquement l'indisponibilité d'un composant à celle de l'ensemble de la station.

**Critères de vérification :**
- Les états de fonctionnement et de connectivité nécessaires à l'exploitation sont identifiables, notamment les états de connexion et de synchronisation des stations définis par DMB-48.
- Les pertes de communication et leurs rétablissements entre la plateforme centrale, les bornes locales et les équipements concernés sont détectables et historisés, dans les limites des capacités de communication disponibles.
- Les informations de supervision distinguent l'indisponibilité d'un composant ou d'une capsule de celle de l'ensemble de la station.
- Les alertes relatives aux défaillances et aux pertes de communication sont adressées aux responsabilités concernées conformément aux habilitations définies.
- Lorsqu'un état ne peut plus être vérifié ou actualisé, cette situation est identifiable et ne doit pas être présentée comme un état opérationnel confirmé.
Paramètres à spécifier : états surveillés par catégorie de composant, sources d'information, délais de détection, fréquence d'actualisation et règles de déclenchement et de transmission des alertes.

**Traçabilité :** DMB-32, DMB-48 à DMB-51 ; DOC-01 §§7.5 et 7.6 ; DOC-03 FR-OPS-002, FR-GOV-006 et FR-RES-001 à FR-RES-010.
####NFR-OBS-002 — Journaux exploitables et protégés
**Statut : VALIDÉE**

**Exigence :**

RAHTI doit produire et conserver des journaux techniques et des journaux d'audit adaptés à leurs finalités respectives, permettant de retrouver les événements nécessaires à l'exploitation, à l'analyse des incidents et à la vérification des opérations sensibles.

Les journaux doivent préserver les informations nécessaires à la reconstitution des événements, notamment leur origine et leur horodatage. Leur intégrité, leur conservation et leur consultation doivent être protégées conformément aux responsabilités et aux habilitations définies. Les informations enregistrées ne doivent pas exposer de secrets ni contenir de données non nécessaires aux finalités de traçabilité et de diagnostic.

**Critères de vérification :**
- Les événements nécessaires sont enregistrés avec leur origine, leur date et leur heure ainsi que leur rattachement à la station et au composant ou à l'opération concernés lorsque cela s'applique.
- Le système maintient un journal d'audit centralisé regroupant les événements des différentes stations et permettant leur organisation et leur consultation par station, conformément aux habilitations définies.
- Les journaux peuvent être consultés uniquement par les utilisateurs disposant des responsabilités et habilitations correspondantes.
- Les utilisateurs ordinaires ne peuvent ni modifier ni supprimer les événements d'audit enregistrés.
- Les informations contenues dans les journaux ne révèlent pas de secrets en clair et ne comportent pas de données personnelles ou opérationnelles excessives.
Paramètres à spécifier : catégories d'événements à enregistrer, informations associées, niveau de détail, durée de conservation par catégorie, capacité de stockage, modalités d'archivage et règles de consultation.

**Traçabilité :** DMB-32, DMB-36 et DMB-37 ; DOC-00 §§8.5 et 8.7 ; DOC-01 §§7.5 et 7.6 ; DOC-03 FR-OPS-002, FR-GOV-003, FR-ACC-006 et FR-RES-001 à FR-RES-010.

####NFR-OBS-003 — Supervision adaptée aux périmètres
**Statut : VALIDÉE**

**Exigence :**

Les informations de supervision, les tableaux de bord et les indicateurs doivent être présentés en respectant les responsabilités, les habilitations et les périmètres d'accès définis. La supervision doit distinguer la vue opérationnelle de chaque station de la vue consolidée du réseau destinée à l'administration centrale. Les informations présentées doivent permettre d'identifier leur origine, leur période de référence et leur état d'actualisation, afin de ne pas présenter comme actuelles des informations anciennes ou indisponibles.

**Critères de vérification :**
- Le chef de station ne peut consulter que les informations et indicateurs relevant du périmètre de sa station et de ses habilitations.
- L'administration centrale dispose des informations individuelles et consolidées prévues dans le cadre de ses responsabilités et de ses habilitations.
- Les tableaux de bord et indicateurs sont alimentés à partir des données enregistrées dans RAHTI, sans nécessiter de saisie manuelle de rapports par les employés.
- Les indicateurs présentés peuvent être rapprochés de leurs sources de données et de leurs périodes de référence.
- Les informations périmées, indisponibles ou correspondant au dernier état connu sont explicitement identifiées, avec une indication de leur dernière actualisation lorsque cette information est disponible.
**Traçabilité :** DMB-35 à DMB-39, DMB-47 à DMB-49 ; DOC-00 §§7.1 et 8.7 ; DOC-01 §§7.1, 7.5 et 12 ; DOC-03 FR-GOV-001 à FR-GOV-005 et FR-RES-001 à FR-RES-008.
### 5.10 Sauvegarde, restauration et reprise

#### NFR-BCP-001 — Sauvegarde des données centrales

**Statut : VALIDÉE**

**Exigence :** Les données et configurations centrales nécessaires à la continuité de l'activité, à la traçabilité des opérations et à la reconstitution de l'historique de RAHTI doivent être couvertes par une politique de sauvegarde documentée, approuvée et appliquée. Cette politique doit permettre de préserver la cohérence des données liées entre elles et protéger les sauvegardes contre les accès non autorisés, l'altération et la perte.
**Critères de vérification :**
1. Les catégories de données et de configurations centrales à sauvegarder sont identifiées et leur périmètre est documenté.
2. La politique définit, pour chaque catégorie concernée, la fréquence des sauvegardes, leur durée de conservation, leur emplacement et les mesures de protection applicables.
3. Les modalités de sauvegarde préservent la cohérence des données liées entre elles.
4. L'exécution des sauvegardes et leurs résultats sont surveillés.
5. Les échecs de sauvegarde ou les anomalies détectées génèrent un signalement destiné aux responsables habilités.
6. L'accès aux sauvegardes et leur modification sont soumis à des mesures de protection et de contrôle appropriées.
**Paramètres à spécifier :** fréquence, rétention, périmètre, emplacement, mécanismes de protection et de chiffrement, responsabilités opérationnelles.

**Traçabilité :** DOC-00 §§8.4 et 8.7 ; DOC-01 §13, point S13 ; DOC-02 DMB-36 et DMB-37 pour les données d'audit et leur protection ; DOC-03 FR-GOV-003 pour le journal d'audit central et les règles de conservation des événements.

#### NFR-BCP-002 — Restauration et vérification des sauvegardes

**Statut : VALIDÉE**

**Exigence :**
Les données et configurations couvertes par la politique de sauvegarde doivent pouvoir être restaurées selon des procédures documentées. La capacité de restauration doit être vérifiée périodiquement au moyen d'essais contrôlés démontrant l'intégrité, la cohérence et l'exploitabilité des éléments restaurés.

**Critères de vérification :**
1. Des procédures documentées couvrent la restauration des données et configurations identifiées dans la politique de sauvegarde.
2. Des essais contrôlés sont réalisés périodiquement à partir de sauvegardes effectivement produites.
3. Les essais vérifient l'intégrité et la cohérence des données restaurées, ainsi que leur exploitabilité pour les fonctions concernées.
4. Les résultats, anomalies, écarts et actions correctives des essais sont documentés et conservés.
5. Les objectifs RPO et RTO sont définis, justifiés et approuvés pour les données et services concernés avant leur mise en exploitation.
6. Les résultats des essais permettent de vérifier si les objectifs de reprise approuvés sont atteignables.
Paramètres à spécifier : objectifs RPO et RTO par catégorie de données ou niveau de criticité, fréquence des essais, périmètre des restaurations, environnements d'essai et responsabilités opérationnelles.

**Traçabilité :** DOC-00 §§8.4 et 8.7 ; DOC-01 §13, point S13 ; DOC-04 §6, PNF-06.

#### NFR-BCP-003 — Préservation des données locales en attente de synchronisation

**Statut : VALIDÉE**
**Exigence :**
La borne locale doit conserver de manière persistante les événements générés localement et l'état opérationnel de la station nécessaires à la synchronisation et à la réconciliation après une coupure. Ces informations doivent rester disponibles jusqu'à confirmation de leur intégration par la plateforme centrale. Le système doit prévenir toute perte ou suppression silencieuse de données non intégrées et traiter explicitement les situations dans lesquelles leur conservation ne peut plus être garantie.

**Critères de vérification :**
1. Les événements dont l'enregistrement local a été confirmé restent disponibles après un redémarrage normal ou contrôlé de la borne, jusqu'à confirmation de leur intégration centrale.
2. La borne conserve l'origine, le rattachement à la station et les informations temporelles nécessaires à la traçabilité des événements.
3. L'état opérationnel local complet nécessaire à la synchronisation et à la réconciliation est conservé et transmis à la plateforme centrale.
4. Une transmission interrompue ou répétée peut être reprise sans perte d'événements ni création de doublons dans les données centrales.
5. Un événement n'est considéré comme intégré qu'après confirmation de son intégration effective par la plateforme centrale.
6. La borne ne supprime ni n'écrase silencieusement les événements dont l'intégration centrale n'a pas été confirmée.
7. Les limites de capacité du stockage local et les seuils d'alerte sont identifiés et surveillés.
8. Les situations de saturation ou de défaillance du stockage génèrent un signalement et déclenchent le comportement de reprise ou de dégradation prévu.
9. Lorsque la conservation persistante des événements ne peut plus être garantie, les opérations locales concernées qui en dépendent ne sont pas poursuivies sans application d'une procédure explicitement définie.
Paramètres à spécifier : capacité locale de stockage, durée maximale de conservation hors ligne, seuils d'alerte, mécanismes de persistance, procédure en cas de saturation, procédure en cas de défaillance du support ou de la borne et limites de récupération des données.

**Traçabilité :** DOC-02 DMB-47 à DMB-49 ; DOC-01 §7.5.4 ; DOC-03 FR-RES-007 et FR-RES-008 ; DOC-04 §6, PNF-08.

### 5.11 Utilisabilité des interfaces

#### NFR-USE-001 — Adaptation des interfaces aux catégories d'utilisateurs

**Statut : VALIDÉE**

**Exigence :** Les interfaces destinées aux clients, opérateurs, employés, responsables de station et administrateurs doivent être adaptées à leurs contextes d'utilisation, à leurs responsabilités et à leurs niveaux d'intervention. Leur organisation doit permettre à chaque catégorie d'utilisateur de comprendre et d'accomplir les tâches relevant de son rôle, sans exposition inutile à des informations ou commandes étrangères à ses responsabilités.

**Critères de vérification :**
- Les interfaces sont évaluées à partir de scénarios représentatifs de chaque catégorie d'utilisateur.
- Les actions et informations accessibles sont cohérentes avec les responsabilités et les habilitations de l'utilisateur.
- Les utilisateurs peuvent identifier les fonctions essentielles relevant de leur rôle et accomplir les parcours correspondants sans difficulté bloquante.
- Les interfaces distinguent clairement les informations opérationnelles, les actions disponibles et les résultats des opérations.
- Les résultats des évaluations d'utilisabilité, les difficultés constatées et les éventuelles corrections sont documentés.

**Traçabilité :** DOC-00 §§3 et 8 ; DOC-01 §§7 et 12 ; DOC-03 §§5 et 7, notamment FR-CLI-003 et les exigences relatives aux rôles et habilitations.

#### NFR-USE-002 — Simplicité et cohérence des parcours clients

**Statut : VALIDÉE**

**Exigence :** Les parcours clients doivent être compréhensibles, cohérents et adaptés aux conditions d'utilisation du service. Pour les demandes effectuées directement dans une station, le système doit prendre en charge les deux modes prévus : le parcours assisté par un opérateur et le parcours autonome réalisé par le client depuis son smartphone personnel.

La borne locale ne constitue pas une interface utilisateur générale destinée au client. Elle peut néanmoins intervenir dans le traitement local d'une demande et dans la génération des moyens d'accès prévus, conformément aux règles métier et fonctionnelles applicables.

**Critères de vérification :**
- Les évaluations d'utilisabilité couvrent séparément les parcours assisté et autonome.
- Les étapes, instructions, messages et résultats des parcours sont compréhensibles pour le client.
- Le parcours assisté permet à l'opérateur d'accompagner le client sans lui retirer la maîtrise de sa demande ni modifier sa qualité de payeur.
- Le parcours autonome peut être réalisé depuis le smartphone personnel du client, sans nécessiter l'utilisation directe de la borne locale comme interface générale de demande.
- L'intervention de la borne locale dans le traitement des demandes et la génération des moyens d'accès reste compatible avec son rôle défini.
- Les difficultés de compréhension, erreurs de manipulation et interruptions rencontrées pendant les évaluations sont relevées et documentées.

**Traçabilité :** DMB-01 à DMB-04 ; DOC-01 §§5 et 7 ; DOC-02 §3.1 et §3.3 ; DOC-03 §§4, 5 et 7.1, notamment FR-CLI-001 à FR-CLI-004.

#### NFR-USE-003 — Messages d'erreur et aide à la reprise

**Statut : VALIDÉE**

**Exigence :** Lorsqu'une opération ne peut pas être réalisée, est interrompue ou présente un résultat incertain, le système doit fournir à l'utilisateur concerné un message compréhensible et adapté à son rôle, indiquant la situation constatée et, lorsque cela est possible et autorisé, l'action de reprise ou la voie de prise en charge appropriée.

Les messages doivent permettre de distinguer les opérations réussies, refusées, échouées, en attente ou dont le résultat ne peut pas être vérifié. Ils ne doivent pas divulguer d'informations sensibles, de secrets d'authentification ou de détails techniques inutiles.

**Critères de vérification :**
- Les principales erreurs, interruptions, situations d'attente et résultats incertains disposent de messages adaptés aux catégories d'utilisateurs concernées.
- Les messages permettent de comprendre la situation et distinguent clairement les états applicables à l'opération.
- Lorsqu'une opération peut être reprise, le système indique une action appropriée sans inciter à répéter aveuglément une opération dont l'exécution pourrait déjà avoir eu lieu.
- Les messages ne dévoilent pas de secrets, d'identifiants confidentiels ou d'informations auxquelles l'utilisateur ne doit pas avoir accès.
- Les scénarios de paiement incertain, de réservation interrompue, d'échec d'autorisation et d'indisponibilité d'une dépendance sont examinés.
- Les messages et les résultats présentés ne contredisent pas l'état réel de l'opération enregistré par le système.

**Traçabilité :** DOC-00 §8 ; DOC-02 DMB-06 ; DOC-03 §§7.1, 7.2, 7.3 et 7.6, notamment FR-CLI-001 à FR-CLI-004, FR-FIN-009 à FR-FIN-011 et FR-RES-001 à FR-RES-010.

### 5.12 Sécurité des personnes et limites du logiciel

#### NFR-SAFE-001 — Indépendance de la sortie physique en situation d'urgence

**Statut : VALIDÉE**

**Exigence :** Aucun comportement logiciel, état de réservation, état de paiement, mécanisme d'authentification, autorisation numérique, fonctionnement du contrôle d'accès normal ou défaut de communication ne doit empêcher, retarder ou conditionner la possibilité physique pour un occupant de quitter une capsule en situation d'urgence.

Cette possibilité doit rester indépendante de la disponibilité de la plateforme centrale, de la borne locale, de la connexion réseau et du fonctionnement du logiciel RAHTI ou de ses composants de contrôle d'accès.

Les mécanismes numériques qui conditionnent normalement l'accès à une capsule ne doivent jamais constituer une condition préalable à sa sortie en situation d'urgence.

**Critères de vérification :**
- Les scénarios de sortie d'urgence sont examinés indépendamment des services numériques, commerciaux et des mécanismes normaux d'autorisation d'accès.
- La sortie physique reste possible en cas d'indisponibilité de la plateforme centrale, de la borne locale, de la connexion réseau ou du logiciel RAHTI.
- Une réservation expirée, annulée ou non payée ne peut pas empêcher la sortie d'un occupant.
- Une défaillance du dispositif normal de contrôle d'accès ne peut pas empêcher la sortie physique.
- Aucun composant logiciel, mécanisme d'authentification ou traitement numérique ne constitue une condition nécessaire à la sortie de secours.
- Les responsabilités et les limites entre les fonctions logicielles de RAHTI et les dispositifs physiques de sécurité sont documentées.

**Limite :** La conception, la réalisation, l'installation et la certification des dispositifs physiques permettant la sortie de secours relèvent de spécifications matérielles et réglementaires distinctes. RAHTI ne constitue pas un dispositif de sécurité physique et ne peut pas se substituer aux mécanismes matériels appropriés.

**Traçabilité :** DMB-56 ; DOC-01 §10.1 ; DOC-03 §4 et §7.7 (FR-SAF-005).

#### NFR-SAFE-002 — Indépendance du déclenchement et de la prise en charge locale d'une alerte d'urgence

**Statut : VALIDÉE**

**Exigence :** Le déclenchement d'une alerte d'urgence depuis une capsule doit pouvoir être effectué au moyen du dispositif physique prévu, sans dépendre de l'utilisation d'un smartphone, d'un code personnel, d'un QR Code ou de la disponibilité de la connexion à la plateforme centrale.

La prise en charge initiale de l'alerte par RAHTI doit pouvoir être assurée localement. L'alerte doit être enregistrée dans le système local et signalée au personnel habilité. Sa transmission à la plateforme centrale intervient lorsque la communication est disponible.

Aucune validation informatique préalable, confirmation centrale ou étape du parcours normal d'accès au service ne doit retarder le déclenchement de l'alerte, une action immédiate nécessaire à la protection des personnes ou l'escalade vers les services publics de secours.

**Critères de vérification :**
- Chaque capsule dispose du dispositif physique prévu permettant de déclencher une alerte sans smartphone, code personnel ou QR Code.
- Le déclenchement est vérifié indépendamment de la disponibilité de la plateforme centrale et de la connexion Internet.
- L'alerte est enregistrée localement et signalée au personnel habilité sans attendre une confirmation de la plateforme centrale.
- La transmission de l'alerte à la plateforme centrale intervient après le rétablissement de la communication, sans perte de l'événement initial.
- Toute alerte reste prise en charge et suivie conformément aux exigences fonctionnelles, y compris lorsqu'elle résulte d'un déclenchement accidentel.
- Aucune validation informatique préalable ne peut bloquer ou retarder l'enregistrement de l'escalade vers les services publics de secours ou une action immédiate de protection.
- Les scénarios de déclenchement, de perte de communication et de rétablissement sont vérifiés et leurs résultats documentés.

**Limite :** La conception, le type, l'emplacement, la protection physique et les caractéristiques du dispositif de déclenchement d'urgence, ainsi que les moyens matériels de signalisation, relèvent de spécifications techniques et de sécurité distinctes. RAHTI assure la prise en charge logicielle, l'enregistrement, le suivi et la transmission des alertes selon les capacités locales et les conditions de communication disponibles.

**Traçabilité :** DMB-52 et DMB-53 ; DMB-55 pour l'absence de retard dans l'escalade vers les secours ; DOC-01 §10 ; DOC-03 §§5.2.2 et 7.7 (FR-SAF-001, FR-SAF-002 et FR-SAF-004).


### 5.13 Conformité et contraintes réglementaires

#### NFR-COMP-001 — Identification, prise en compte et suivi des obligations applicables

**Statut : VALIDÉE**

**Exigence :** La conception, le déploiement et l'exploitation du système logiciel RAHTI doivent prendre en compte les obligations juridiques et réglementaires applicables à son périmètre et aux activités qu'il prend en charge, notamment en matière de protection des données personnelles, de sécurité des personnes, de gestion du personnel, de traitement des paiements et des informations financières.

Les obligations applicables doivent être identifiées, analysées et prises en compte dans les exigences, les spécifications, les configurations et les procédures concernées, en fonction de leur nature et de leur champ d'application.

Toute fonctionnalité dont le déploiement ou l'utilisation est soumis à une condition juridique ou réglementaire préalable doit rester désactivée ou ne pas être déployée tant que les conditions requises n'ont pas été satisfaites et documentées.

Le système et les processus associés doivent permettre de conserver les éléments nécessaires au suivi des décisions de conformité, des validations obtenues et des mesures prises pour répondre aux obligations applicables.

Toute évolution juridique ou réglementaire susceptible d'affecter le système ou ses conditions d'exploitation doit faire l'objet d'une analyse d'impact et, lorsque cela est nécessaire, de mesures correctives documentées.

**Critères de vérification :**
- Les domaines juridiques et réglementaires applicables au système et aux activités qu'il prend en charge sont identifiés et analysés avec les personnes compétentes.
- Les obligations identifiées sont documentées avec leurs sources, leur champ d'application, les responsabilités correspondantes et les exigences, fonctions ou procédures RAHTI concernées.
- La prise en compte des obligations applicables peut être vérifiée à partir des spécifications, configurations, procédures et éléments de preuve correspondants.
- Les fonctionnalités soumises à des conditions juridiques ou réglementaires préalables restent désactivées ou non déployées jusqu'à satisfaction et documentation des conditions requises.
- Les décisions de conformité, les validations, les formalités accomplies et les éventuelles réserves sont documentées et traçables.
- Les exigences de conformité relatives aux données personnelles, à la gestion du personnel et aux traitements financiers sont prises en compte dans les fonctions RAHTI correspondantes.
- Les évolutions réglementaires susceptibles d'affecter RAHTI font l'objet d'une analyse d'impact permettant d'identifier les exigences et composants concernés ainsi que les éventuelles mesures correctives.
- Les écarts de conformité identifiés font l'objet d'une décision et d'un suivi documentés. Un écart empêchant légalement une fonctionnalité d'être déployée ou utilisée ne peut pas être considéré comme résolu par sa simple identification.

**Limite :** Cette exigence porte sur les obligations applicables au système logiciel RAHTI, aux traitements qu'il réalise et aux activités opérationnelles qu'il soutient. Elle ne constitue pas une spécification de conformité exhaustive des installations physiques. La conception, la fabrication, l'installation et la certification des capsules, des équipements électriques, des dispositifs physiques de sécurité et des installations de protection incendie relèvent de spécifications techniques et réglementaires distinctes. Les interactions éventuelles de RAHTI avec ces équipements doivent néanmoins respecter les contraintes applicables à ses propres fonctions.

**Paramètres à spécifier :** référentiel des obligations juridiques et réglementaires applicables, périmètre d'application par domaine, sources de référence, responsables de conformité, modalités et périodicité de veille, conditions préalables au déploiement des fonctionnalités concernées et preuves de conformité attendues.

**Traçabilité :**

- DOC-00 §9.1 et §13, point V09.
- DOC-01 §5.3 et §10.1.
- DMB-17 à DMB-21 ; DMB-41 et DMB-42 ; DMB-52 à DMB-57 ; DMB-69 à DMB-82 ; DMB-87.
- DOC-03 §7.2 (FR-FIN-008 à FR-FIN-016) ; FR-GOV-007 et FR-GOV-008 ; §7.7 (FR-SAF-001 à FR-SAF-006) ; §7.9 (FR-HR-001 à FR-HR-021), notamment FR-HR-021.

## 6. Registre des paramètres non fonctionnels restant à définir

Le présent document définit les exigences non fonctionnelles et les qualités attendues du système RAHTI. Certains paramètres quantitatifs, techniques, opérationnels ou réglementaires nécessaires à leur mise en œuvre restent toutefois à préciser.

Ces paramètres ne constituent pas des exigences en attente de validation du présent document. Ils correspondent à des décisions de conception, de dimensionnement, d'exploitation ou de conformité qui seront prises dans les chantiers spécialisés concernés.

Leur définition devra respecter les exigences non fonctionnelles validées et être justifiée, documentée et approuvée avant toute utilisation comme référence de conception, de configuration ou d'acceptation.

Le registre suivant constitue la référence de suivi de ces paramètres.

| Référence | Paramètre ou décision attendue | Chantier de définition envisagé |
|---|---|---|
| PNF-01 | Temps de réponse cibles par opération et niveau de service | Analyse de charge et critères d'acceptation |
| PNF-02 | Nombre d'utilisateurs simultanés, volumes de transactions et d'événements | Dimensionnement et architecture |
| PNF-03 | Nombre cible de stations et de capsules par palier d'évolution | Planification et architecture |
| PNF-04 | Objectif de disponibilité de la plateforme centrale et période de mesure | Exploitation et architecture |
| PNF-05 | Durée maximale et limites du fonctionnement dégradé | Décision métier et architecture |
| PNF-06 | Objectifs de reprise RTO et de perte de données acceptable RPO | Continuité d'activité et exploitation |
| PNF-07 | Fréquence, rétention, emplacement et protection des sauvegardes | Politique de sauvegarde |
| PNF-08 | Capacité de stockage local et durée de conservation des événements hors ligne | Architecture de la borne locale |
| PNF-09 | Référence temporelle et tolérance de dérive des horloges | Architecture système |
| PNF-10 | Durées de conservation des données, journaux et preuves | Sécurité, conformité et règles métier |
| PNF-11 | Protocoles, mécanismes cryptographiques et gestion des secrets | Architecture de sécurité |
| PNF-12 | Exigences de mise à jour et délais de traitement des vulnérabilités | Sécurité et exploitation |
| PNF-13 | Environnements, terminaux et navigateurs pris en charge | Architecture et spécifications des interfaces |
| PNF-14 | Langues des interfaces et règles de présentation | Spécifications d'interface et validation utilisateur |
| PNF-15 | Engagements de service et comportement des prestataires externes | Analyse des intégrations |
| PNF-16 | Procédures d'exploitation, de surveillance et de maintenance | Exploitation et architecture |
| PNF-17 | Exigences de conformité applicables et formalités nécessaires | Revue juridique et réglementaire |

Ce registre constitue une base de suivi évolutive et ne prétend pas couvrir exhaustivement toutes les décisions qui pourront apparaître au cours de la conception et de la réalisation.

Tout nouveau paramètre identifié devra être ajouté au registre, accompagné de son domaine de rattachement et du chantier chargé de sa définition.

La présence d'un paramètre dans ce registre ne suspend pas la validation du présent document. Elle impose uniquement que ce paramètre soit traité au moment approprié, conformément aux exigences concernées.

## 7. Principes de vérification des exigences non fonctionnelles

Les exigences non fonctionnelles définies dans le présent document devront être vérifiées au cours des différentes étapes de conception, de réalisation, d'intégration et de qualification du système RAHTI.

Les méthodes de vérification seront choisies en fonction de la nature de chaque exigence et pourront combiner les approches suivantes :

- **Analyse documentaire :** examen des architectures, spécifications, politiques, procédures, configurations et contrats d'interface.
- **Inspection :** vérification des paramètres, droits, configurations, journaux, états et éléments de preuve.
- **Tests fonctionnels ciblés :** vérification des comportements de sécurité, de continuité, de reprise et de dégradation associés aux exigences non fonctionnelles.
- **Tests de performance et de charge :** mesure des temps de réponse, volumes de traitement, capacités de simultanéité et comportements sous charge.
- **Tests de résilience :** simulation des pertes de communication, défaillances locales, interruptions de service et scénarios de reprise.
- **Tests de sécurité :** vérification de l'authentification, des habilitations, de la protection des communications, de la confidentialité et de la résistance aux accès non autorisés.
- **Tests de sauvegarde et de restauration :** vérification de la capacité à préserver et restaurer les données et configurations couvertes.
- **Évaluations d'utilisabilité :** observation et évaluation des utilisateurs sur les parcours et interfaces correspondant à leurs responsabilités.

Les méthodes détaillées, les environnements de test, les jeux de données, les scénarios, les résultats attendus et les critères d'acceptation seront définis dans la stratégie de vérification et les documents spécialisés.

Les exigences quantitatives devront être associées à des objectifs mesurables, justifiés et approuvés avant leur utilisation comme critères d'acceptation.

La vérification devra également permettre de conserver les éléments de preuve nécessaires pour démontrer la conformité du système aux exigences validées.

## 8. Principes de cohérence et de maîtrise des exigences non fonctionnelles

La revue du présent document a pour objectif de garantir que les exigences non fonctionnelles couvrent les qualités nécessaires au fonctionnement professionnel du système RAHTI et restent cohérentes avec les références métier et fonctionnelles validées.

Les principes suivants constituent les règles de référence pour la suite du projet :

1. **Couverture des qualités attendues :** les exigences couvrent les domaines nécessaires à la performance, à la disponibilité, à la fiabilité, à la sécurité, à la confidentialité, à l'évolutivité, à l'interopérabilité, à la maintenabilité, à la supervision, à la sauvegarde, à l'utilisabilité, à la sécurité des personnes et à la conformité.

2. **Respect des responsabilités des composants :** les exigences distinguent les responsabilités de la plateforme centrale, de la borne locale et des équipements des capsules, sans attribuer à un composant des responsabilités qui ne relèvent pas de son périmètre.

3. **Respect des décisions métier :** aucune exigence non fonctionnelle ne doit modifier ou affaiblir une décision métier validée dans le document 02.

4. **Cohérence fonctionnelle :** les exigences non fonctionnelles doivent préserver les comportements définis dans le document 03, notamment concernant les réservations, les paiements, les autorisations d'accès, les sessions et le fonctionnement dégradé.

5. **Maîtrise des situations de défaillance :** les interruptions, indisponibilités et incertitudes doivent être traitées de manière explicite, sans autorisation injustifiée ni interruption disproportionnée des fonctions non concernées.

6. **Protection des données :** les exigences de confidentialité doivent respecter les principes de minimisation, les finalités de traitement et les restrictions de collecte validées.

7. **Sécurité des personnes :** les mécanismes logiciels et commerciaux ne doivent jamais compromettre les possibilités physiques de sortie et de déclenchement d'une alerte d'urgence.

8. **Maîtrise des conditions réglementaires :** les fonctionnalités soumises à des conditions juridiques ou réglementaires préalables ne peuvent être activées avant la satisfaction et la documentation de ces conditions.

9. **Maîtrise des paramètres ouverts :** les valeurs et paramètres non encore décidés doivent rester explicitement identifiés et être définis dans les chantiers spécialisés appropriés.

10. **Vérifiabilité :** chaque exigence doit pouvoir être examinée au moyen d'une méthode de vérification adaptée à sa nature.

Ces principes constituent le cadre de référence pour les documents d'architecture, de conception, de sécurité, d'exploitation et de qualification qui seront élaborés ultérieurement.

## 9. Matrice de traçabilité des domaines non fonctionnels

La matrice suivante établit les principales correspondances entre les domaines non fonctionnels du présent document et les références amont du projet RAHTI.

Elle permet de conserver une vision transversale de la couverture des exigences et de faciliter les vérifications de cohérence lors des évolutions du système.

| Domaine non fonctionnel | Références principales |
|---|---|
| Performance et capacité | DOC-00 §§4 et 11 ; DOC-01 §12 ; DOC-03 §6.1 |
| Disponibilité et continuité | DOC-00 §§8 et 9 ; DOC-01 §§7.5 et 7.6 ; DMB-43 à DMB-51 ; DOC-03 §7.6 |
| Fiabilité et intégrité | DMB-06, DMB-17 à DMB-24, DMB-43 à DMB-51 ; DOC-03 §§7.1 à 7.6 |
| Sécurité | DOC-00 §8 ; DOC-01 §12 ; DMB-28, DMB-35 à DMB-37, DMB-67, DMB-80, DMB-84 à DMB-87 ; DOC-03 §7.5 |
| Confidentialité et protection des données | DMB-27, DMB-41, DMB-42, DMB-78, DMB-87 ; DOC-03 FR-GOV-007 et FR-GOV-008 |
| Évolutivité | DOC-00 §§2, 3, 8 et 12 ; DOC-01 §12 ; DOC-03 §6.1 |
| Interopérabilité | DOC-00 §§4, 7 et 8 ; DOC-01 §§7 et 11 |
| Maintenabilité et configuration | DOC-00 §§4 et 8 ; DOC-01 §12 ; DOC-03 §§5 et 7.4 à 7.6 |
| Traçabilité et supervision | DMB-32, DMB-36 à DMB-39, DMB-48 et DMB-49 ; DOC-03 §7.5 |
| Sauvegarde et reprise | DOC-01 §13, point S13 ; DMB-49 ; DOC-03 §7.6 |
| Utilisabilité | DOC-00 §§3 et 8 ; DMB-01 à DMB-04 ; DOC-03 §§4, 5 et 7.1 |
| Sécurité des personnes | DMB-52 à DMB-57 ; DOC-01 §10 ; DOC-03 §§4 et 5.2.2 |
| Conformité | DOC-00 §§9 et 13 ; DMB-52 à DMB-57 et DMB-87 ; DOC-03 §7 |

Cette matrice constitue une référence de traçabilité générale. Elle ne remplace pas les références documentaires propres à chaque exigence individuelle.

Toute modification ultérieure des références amont ou des exigences du présent document devra donner lieu à une vérification de la cohérence de cette matrice et des correspondances individuelles concernées.

## 10. Limites du présent document

Le présent document définit les qualités et contraintes non fonctionnelles attendues du système logiciel RAHTI.

Il ne constitue pas une spécification d'architecture, de conception technique ou de réalisation et ne décide notamment pas :

- de l'architecture logicielle détaillée, des services, des processus ou des mécanismes de déploiement ;
- du modèle de données, des API, des protocoles ou des formats de messages ;
- des technologies, langages, frameworks, systèmes d'exploitation ou fournisseurs d'hébergement ;
- du matériel de la borne locale, des contrôleurs ou des dispositifs intégrés aux capsules ;
- des protocoles cryptographiques, algorithmes ou produits de sécurité particuliers ;
- des valeurs de performance, disponibilité, capacité, rétention, RPO ou RTO qui restent à décider ;
- des dispositifs physiques de protection incendie, d'évacuation et de sécurité des personnes ;
- des engagements contractuels des prestataires ou partenaires externes.

Ces éléments seront définis dans les documents d'architecture, de sécurité, d'exploitation, d'intégration, de conception matérielle et de spécification appropriés.

Les décisions prises dans ces documents devront respecter les exigences non fonctionnelles validées dans le présent document.

Une décision technique ou opérationnelle ne pourra pas être considérée comme justifiée si elle conduit à contourner, affaiblir ou contredire une exigence non fonctionnelle, une règle métier ou une exigence fonctionnelle validée.

## 11. Historique des versions

| Version | Date | Description | Statut |
|---|---|---|---|
| 0.1 | 27/12/2026 | Première consolidation des exigences non fonctionnelles à partir des documents 00 à 03 validés | DRAFT — PREMIÈRE CONSOLIDATION |
| 1.0 | 29/12/2026 | Revue section par section, consolidation des exigences et validation globale du document | VALIDATED |

## 12. Validation et clôture du document

### 12.1 Objet de la validation

La validation du présent document confirme que les exigences non fonctionnelles définies dans ses sections 1 à 5.13 constituent une référence cohérente et suffisamment structurée pour encadrer la conception, la réalisation, l'exploitation et l'évolution du système logiciel RAHTI.

Elle confirme également que les exigences ont été examinées au regard des références amont validées, notamment la vision du projet, son périmètre, les décisions métier et les exigences fonctionnelles.

### 12.2 Résultat de la revue

La revue du document a été effectuée section par section.

Les exigences non fonctionnelles ont été examinées selon les critères suivants :

- cohérence avec la vision et le périmètre du projet RAHTI ;
- conformité aux décisions métier validées ;
- cohérence avec les exigences fonctionnelles validées ;
- clarté et absence d'ambiguïté majeure dans les formulations ;
- pertinence des critères de vérification ;
- identification des paramètres restant à définir ;
- respect des limites entre exigences non fonctionnelles et spécifications techniques spécialisées.

Les corrections et consolidations nécessaires ont été intégrées au document au cours de cette revue.

Les sections finales formalisent les règles de suivi, de vérification, de traçabilité et de clôture applicables à ces exigences.

### 12.3 Paramètres restant à préciser

La validation du présent document ne signifie pas que tous les paramètres techniques, quantitatifs, opérationnels et réglementaires ont été définitivement arrêtés.

Les paramètres recensés à la section 6 restent soumis à leur définition et à leur approbation dans les chantiers spécialisés correspondants.

Leur caractère ouvert ne remet pas en cause la validation des exigences non fonctionnelles qui les encadrent.

Toute valeur ou décision ultérieure devra être justifiée, documentée et cohérente avec les exigences validées.

### 12.4 Portée de la validation

La validation porte sur l'ensemble du présent document, notamment :

- son objet et ses références documentaires ;
- ses principes non fonctionnels transversaux ;
- les exigences non fonctionnelles définies dans la section 5 et leurs critères de vérification ;
- le registre des paramètres restant à définir ;
- les principes de vérification et de maîtrise des exigences ;
- la matrice de traçabilité ;
- les limites et conditions d'utilisation du présent document.

Cette validation ne constitue pas une approbation anticipée de l'architecture, des technologies, des mécanismes de sécurité détaillés, des équipements, des paramètres de service ou des procédures opérationnelles qui seront définis ultérieurement.

Elle ne dispense pas non plus des vérifications juridiques, réglementaires et techniques nécessaires avant le déploiement des fonctionnalités concernées.

### 12.5 Décision finale

**Statut du document : VALIDATED — VERSION 1.0.**

Le document `04_NON_FUNCTIONAL_REQUIREMENTS.md` est considéré comme entièrement examiné et validé.

Il constitue désormais la référence officielle des exigences non fonctionnelles du projet RAHTI.

Toute conception, réalisation, intégration, évolution ou exploitation du système devra respecter les exigences et contraintes définies dans cette version.

Toute modification ultérieure de ces exigences devra faire l'objet d'une analyse d'impact, d'une justification documentée et d'une nouvelle validation selon le processus de gestion documentaire du projet.

La validation du présent document clôt le chantier de définition des exigences non fonctionnelles de niveau projet et autorise le passage aux étapes suivantes de spécification et de conception, dans le respect des références validées.

**Fin du document — `04_NON_FUNCTIONAL_REQUIREMENTS.md`**
