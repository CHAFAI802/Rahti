# RAHTI --- Cadrage du chantier de conception de l'architecture logicielle

  Élément                Valeur
  ---------------------- -----------------------------------------------
  Projet                 RAHTI (راحتي)
  Document               `ARCH-00_ARCHITECTURE_SCOPE.md`
  Version                1.0
  Statut                 DRAFT --- À VALIDER
  Date                   29/12/2026
  Nature                 Document de cadrage du chantier architectural
  Référence principale   Documents validés 00 à 04 du projet RAHTI

------------------------------------------------------------------------

## 1. Objet du document

Le présent document organise le chantier de conception de l'architecture
du système logiciel RAHTI, dans le cadre de la réalisation de son **MVP
(Minimum Viable Product)**.

Il définit :

-   les objectifs du chantier architectural ;
-   son périmètre et ses limites ;
-   les documents de référence à respecter ;
-   les principes de conception applicables ;
-   les travaux à réaliser et leur ordre ;
-   les livrables attendus ;
-   les règles de validation et de traçabilité ;
-   les sujets qui devront être reportés vers les spécifications
    spécialisées.

Ce document constitue le cadrage du travail de conception. Il ne définit
pas lui-même l'architecture détaillée du système et ne constitue pas une
autorisation de commencer le développement.

La conception devra aboutir à une architecture suffisamment claire et
vérifiable pour guider les spécifications détaillées et l'implémentation
du MVP, sans anticiper les choix qui relèvent d'autres documents.

## 2. Contexte et références documentaires

### 2.1 Contexte du MVP

RAHTI est un système logiciel destiné à soutenir la gestion et
l'exploitation de capsules individuelles de repos implantées dans des
stations-service.

Le MVP doit permettre de mettre en service une première exploitation
réelle, avec un périmètre fonctionnel maîtrisé. Il doit constituer une
première version exploitable du système, et non une maquette ni une
simple application de réservation.

La conception architecturale doit donc couvrir les responsabilités
nécessaires au fonctionnement cohérent du MVP, tout en évitant de
concevoir ou d'imposer dès cette phase des capacités qui ne sont pas
nécessaires à sa première mise en service.

Le caractère MVP ne permet pas d'écarter les exigences essentielles de
sécurité, de fiabilité, de traçabilité, de disponibilité ou de
fonctionnement dégradé. Ces exigences doivent être prises en compte à un
niveau proportionné au périmètre initial.

### 2.2 Documents de référence

La conception s'appuie prioritairement sur les documents suivants :

  -------------------------------------------------------------------------------------
  Document                              Statut de référence     Rôle
  ------------------------------------- ----------------------- -----------------------
  `00_PROJECT_VISION.md` --- v1.0       VALIDATED               Vision, objectifs et
                                                                principes directeurs du
                                                                projet

  `01_PROJECT_SCOPE.md` --- v1.1        VALIDATED               Périmètre du système
                                                                logiciel et limites de
                                                                responsabilité

  `02_BUSINESS_REQUIREMENTS.md` ---     VALIDATED               Décisions et règles
  v1.0                                                          métier

  `03_FUNCTIONAL_REQUIREMENTS.md` ---   VALIDATED               Exigences
  v1.0                                                          fonctionnelles et
                                                                comportements attendus

  `04_NON_FUNCTIONAL_REQUIREMENTS.md`   VALIDATED               Exigences non
  --- v1.0                                                     fonctionnelles 
                                                            
  -------------------------------------------------------------------------------------

Les documents 00 à 03 constituent les références amont validées. Le
document 04 peut être consulté comme source de travail, mais son contenu
ne doit pas être présenté comme définitivement validé tant que son
statut n'a pas changé.

Les documents de référence ne peuvent pas être modifiés implicitement
par une décision architecturale. Toute contradiction doit être signalée,
analysée et résolue par une décision documentaire explicite dans le
document concerné.

### 2.3 Hiérarchie des exigences

La conception doit respecter l'ordre de référence suivant :

1.  Vision validée du projet.
2.  Périmètre validé du système logiciel.
3.  Décisions et règles métier validées.
4.  Exigences fonctionnelles validées.
5.  Exigences non fonctionnelles, selon leur statut de validation.
6.  Décisions architecturales produites pendant le présent chantier.

Une décision architecturale précise comment organiser le système pour
satisfaire les exigences. Elle ne peut pas redéfinir un besoin métier ni
réduire une exigence validée.

## 3. Objectifs du chantier architectural

Le chantier doit produire une architecture du système logiciel RAHTI
adaptée au MVP et permettant notamment de :

1.  Définir la structure générale du système.
2.  Identifier ses parties constituantes, sous-systèmes et composants
    logiques.
3.  Délimiter clairement les responsabilités de chaque partie.
4.  Définir les frontières entre la plateforme centrale, les moyens
    locaux de station et les équipements des capsules.
5.  Décrire les interactions et les dépendances entre les composants,
    sans spécifier prématurément les contrats techniques détaillés.
6.  Déterminer les responsabilités relatives aux traitements centraux et
    locaux.
7.  prendre en compte les situations de perte de communication,
    d'indisponibilité et de fonctionnement dégradé prévues dans les
    exigences.
8.  Intégrer les préoccupations transversales nécessaires au MVP :
    sécurité, contrôle des accès, traçabilité, supervision, fiabilité et
    maintenabilité.
9.  Assurer la traçabilité entre les exigences de référence et les
    éléments architecturaux qui y répondent.
10. Identifier les sujets nécessitant des spécifications détaillées
    ultérieures.

L'architecture doit être compréhensible, cohérente, proportionnée au MVP
et suffisamment stable pour servir de référence aux travaux de
spécification.

## 4. Périmètre de la conception

### 4.1 Éléments inclus

La conception architecturale couvre les éléments suivants, dans la
mesure où ils sont nécessaires au MVP.

#### 4.1.1 Plateforme centrale RAHTI

Définir l'organisation logique de la plateforme centrale et la
répartition des responsabilités nécessaires à la gestion globale du
système.

La conception devra notamment examiner les domaines fonctionnels
présents dans les exigences validées, tels que :

-   gestion des stations et des capsules ;
-   gestion des clients et des réservations ;
-   gestion des disponibilités et des sessions d'utilisation ;
-   gestion des paiements, de la facturation et des autorisations
    d'accès ;
-   gestion des accès et des moyens d'identification ;
-   gestion des employés, des utilisateurs et des rôles ;
-   gestion des opérations, des tâches, du nettoyage et de la
    maintenance ;
-   suivi des états, événements et incidents ;
-   administration, supervision et reporting.

Cette liste identifie les domaines à prendre en compte. Elle ne préjuge
pas du nombre de composants logiciels, de services ou de modules qui
seront retenus.

#### 4.1.2 Environnement local d'une station

Définir le rôle et les responsabilités du système local installé dans
une station, notamment :

-   son positionnement dans l'architecture globale ;
-   son rôle d'intermédiation et de coordination avec les équipements
    locaux ;
-   les traitements qui relèvent du local et ceux qui relèvent du
    central ;
-   les informations et états qui doivent être échangés avec la
    plateforme centrale ;
-   les limites de son autonomie ;
-   les principes applicables lorsque la communication avec le central
    est interrompue ou rétablie.

La borne locale n'est pas une interface utilisateur destinée directement
au client. Elle constitue un élément informatique local du système.

Le parcours autonome du client s'effectue au moyen de son propre
smartphone. Le parcours assisté peut faire intervenir un opérateur. La
conception devra respecter cette distinction sans imposer à ce stade une
technologie d'interface ou un mécanisme de communication particulier.

La capacité de la borne locale à contribuer à la génération d'un code
personnel et d'un QR Code pour une demande effectuée sur place doit être
prise en compte, sans confondre cette capacité avec les règles métier
d'autorisation d'accès.

#### 4.1.3 Équipements des capsules

Définir les frontières de responsabilité entre le logiciel RAHTI et les
équipements physiques des capsules.

La conception doit identifier, à un niveau architectural :

-   les catégories d'équipements ou de contrôleurs avec lesquels le
    système interagit ;
-   les responsabilités logicielles liées à l'émission de commandes ;
-   les responsabilités liées à la réception et au traitement des états
    et événements ;
-   les principes de détection et de gestion des indisponibilités ;
-   les limites de ce que le système peut considérer comme confirmé ou
    vérifié.

Les caractéristiques matérielles, les références des équipements et les
mécanismes de communication détaillés sont hors du présent chantier.

#### 4.1.4 Interfaces avec les acteurs

La conception doit identifier les grandes catégories d'interfaces
nécessaires aux acteurs du MVP, notamment :

-   clients utilisant leur propre smartphone ;
-   opérateurs intervenant dans le parcours assisté ;
-   employés de station ;
-   responsables et administrateurs autorisés ;
-   personnel chargé de la supervision et de l'exploitation.

Cette identification porte sur les responsabilités et les frontières
logiques. Elle ne constitue pas une conception détaillée des écrans,
parcours graphiques ou API.

#### 4.1.5 Préoccupations transversales

La conception doit traiter les responsabilités architecturales
nécessaires concernant :

-   authentification et contrôle des autorisations ;
-   protection des opérations sensibles ;
-   séparation des responsabilités ;
-   traçabilité des opérations et événements ;
-   gestion des erreurs et des résultats incertains ;
-   disponibilité et continuité de service ;
-   fonctionnement dégradé et reprise après interruption ;
-   supervision et remontée des incidents ;
-   maintenabilité et capacité d'évolution.

Le niveau de détail doit rester architectural. Les mécanismes techniques
précis seront définis dans les spécifications appropriées.

### 4.2 Éléments exclus

Les sujets suivants ne doivent pas faire l'objet de décisions détaillées
dans le présent chantier :

  -----------------------------------------------------------------------
  Domaine                             Traitement ultérieur
  ----------------------------------- -----------------------------------
  Langages de programmation,          Spécification des choix
  frameworks, bibliothèques et outils technologiques

  Systèmes d'exploitation,            Spécifications d'infrastructure et
  environnements d'exécution et       de déploiement
  topologies d'hébergement détaillées 

  Références, caractéristiques et     Spécifications matérielles
  dimensionnement des serveurs,       
  ordinateurs, bornes et équipements  

  Composants électroniques,           Spécifications matérielles et
  contrôleurs et actionneurs          d'intégration
  détaillés                           

  Protocoles réseau, bus, transport   Spécifications des communications
  et communication détaillés          

  Modèle conceptuel et logique de     Spécification du modèle de données
  données, schémas, tables et règles  
  de persistance détaillées           

  Endpoints, méthodes, paramètres,    Spécifications des API et contrats
  schémas de requête et de réponse    d'interface
  des API                             

  Algorithmes et mécanismes           Spécifications de sécurité
  cryptographiques détaillés          

  Configuration, installation,        Spécifications de déploiement et
  automatisation et procédures        d'exploitation
  d'exploitation détaillées           

  Maquettes, charte graphique et      Spécifications d'interface
  conception détaillée des écrans     utilisateur
  -----------------------------------------------------------------------

L'architecture peut identifier le besoin d'un stockage, d'une interface,
d'un mécanisme de communication ou d'un contrôle de sécurité. Elle ne
doit pas choisir leur réalisation technique détaillée.

## 5. Principes directeurs de conception

Les principes suivants encadrent les travaux.

### 5.1 Architecture proportionnée au MVP

La conception doit répondre aux besoins réels de la première mise en
service. Elle ne doit pas introduire de complexité ou de composants
supplémentaires sans justification par une exigence, une contrainte ou
un besoin démontré.

Une capacité future peut être identifiée comme perspective d'évolution,
mais elle ne doit pas être intégrée artificiellement au périmètre du
MVP.

### 5.2 Séparation des responsabilités

Chaque partie du système doit avoir des responsabilités explicites et
des limites identifiables.

Les responsabilités centrales, locales et celles relevant des
équipements physiques doivent être distinguées. Les responsabilités ne
doivent pas être dupliquées sans justification.

### 5.3 Respect des règles métier

Les décisions métier validées restent la référence. En particulier, la
conception doit préserver les distinctions métier entre réservation,
paiement, autorisation d'accès, utilisation effective et état réel d'une
capsule.

### 5.4 Central et local

La répartition des responsabilités entre la plateforme centrale et le
système local doit être explicite.

L'existence d'un traitement local ne signifie pas qu'une opération est
automatiquement autorisée. Les conditions d'autonomie, les données
utilisables localement et les opérations permises en mode dégradé
doivent rester conformes aux règles métier et aux exigences applicables.

### 5.5 Aucune confirmation non vérifiée

L'architecture ne doit pas considérer une commande comme exécutée, un
paiement comme confirmé ou un état d'équipement comme vérifié sans
disposer du résultat ou de la confirmation exigée par les règles
applicables.

Les situations incertaines doivent être représentées et traitées
explicitement.

### 5.6 Sécurité et traçabilité dès la conception

La sécurité, les autorisations et la traçabilité doivent être prises en
compte dans les frontières et responsabilités architecturales. Elles ne
doivent pas être ajoutées uniquement après la conception des composants.

### 5.7 Évolutivité sans surconception

L'architecture doit permettre une évolution raisonnable du système,
notamment l'extension à d'autres stations et capsules, sans imposer au
MVP une architecture inutilement complexe.

### 5.8 Indépendance vis-à-vis des choix technologiques

Les composants et relations seront décrits en termes de responsabilités,
de contrats conceptuels et de flux. Les technologies, produits et
protocoles seront sélectionnés dans les spécifications spécialisées.

## 6. Travaux à réaliser

Le chantier est organisé en étapes successives. Chaque étape doit être
examinée et validée avant que la suivante ne soit considérée comme
acquise.

### Étape 1 --- Cadrage architectural

Objectifs :

-   valider le présent document ;
-   confirmer le périmètre MVP de la conception ;
-   confirmer les références documentaires ;
-   confirmer les livrables et les règles de travail.

Résultat attendu : cadrage architectural validé.

### Étape 2 --- Identification des contraintes et exigences architecturales

Objectifs :

-   examiner les exigences fonctionnelles et non fonctionnelles
    pertinentes ;
-   identifier les exigences ayant un impact sur la structure du système
    ;
-   identifier les contraintes de séparation central/local ;
-   identifier les contraintes liées aux équipements, à la sécurité, à
    la disponibilité et au fonctionnement dégradé ;
-   distinguer les exigences applicables au MVP des perspectives
    ultérieures, sans modifier leur statut documentaire.

Résultat attendu : registre des exigences et contraintes
architecturales, avec références vers les documents sources.

### Étape 3 --- Architecture générale du système

Objectifs :

-   représenter le système RAHTI dans son environnement ;
-   identifier les grandes parties constituantes ;
-   représenter les acteurs et systèmes externes pertinents ;
-   établir les frontières de responsabilité ;
-   décrire les relations principales entre les parties.

Résultat attendu : vue générale de l'architecture du système.

### Étape 4 --- Architecture logique

Objectifs :

-   identifier les domaines et sous-systèmes logiques nécessaires au MVP
    ;
-   répartir les responsabilités ;
-   définir les dépendances et collaborations ;
-   identifier les composants centraux et locaux ;
-   vérifier que la décomposition ne crée pas de responsabilités
    ambiguës ou contradictoires.

Résultat attendu : architecture logique du MVP.

### Étape 5 --- Architecture des interactions

Objectifs :

-   décrire les principales interactions entre les composants ;
-   distinguer les échanges centraux, locaux et ceux avec les
    équipements ;
-   examiner les parcours métier représentatifs du MVP ;
-   décrire les principes de gestion des commandes, événements,
    confirmations et erreurs ;
-   examiner les interactions en cas de perte et de rétablissement de
    communication.

Résultat attendu : vues d'interaction et descriptions des flux
architecturaux.

Les contrats d'API, formats de messages et protocoles ne sont pas
définis à cette étape.

### Étape 6 --- Architecture transversale

Objectifs :

-   répartir les responsabilités de sécurité ;
-   établir les principes de contrôle d'accès ;
-   définir les responsabilités de traçabilité et de journalisation ;
-   examiner les principes de disponibilité, de résilience et de reprise
    ;
-   définir les responsabilités de supervision et de gestion des
    incidents ;
-   vérifier la prise en compte des exigences non fonctionnelles
    disponibles.

Résultat attendu : principes et vues transversales de l'architecture.

### Étape 7 --- Traçabilité et cohérence

Objectifs :

-   relier les exigences aux éléments architecturaux qui les prennent en
    charge ;
-   identifier les exigences sans réponse architecturale ;
-   identifier les éléments architecturaux sans justification
    documentaire ;
-   vérifier la cohérence entre les vues ;
-   consigner les questions ouvertes et les sujets reportés.

Résultat attendu : matrice de traçabilité et registre des points
ouverts.

### Étape 8 --- Revue finale

Objectifs :

-   vérifier la couverture du périmètre MVP ;
-   vérifier la cohérence des responsabilités et des frontières ;
-   vérifier le respect des documents de référence ;
-   vérifier que les choix techniques exclus n'ont pas été introduits
    prématurément ;
-   vérifier que les livrables sont suffisamment précis pour alimenter
    les spécifications spécialisées.

Résultat attendu : dossier d'architecture du MVP soumis à validation.

## 7. Livrables documentaires

Les livrables proposés sont les suivants.

  -----------------------------------------------------------------------------------------
  Référence               Fichier proposé                           Contenu
  ----------------------- ----------------------------------------- -----------------------
  ARCH-00                 `ARCH-00_ARCHITECTURE_SCOPE.md`           Présent document :
                                                                    cadrage, périmètre,
                                                                    méthode et livrables

  ARCH-01                 `ARCH-01_ARCHITECTURAL_REQUIREMENTS.md`   Exigences et
                                                                    contraintes ayant un
                                                                    impact architectural

  ARCH-02                 `ARCH-02_SYSTEM_ARCHITECTURE.md`          Architecture générale
                                                                    et frontières du
                                                                    système

  ARCH-03                 `ARCH-03_LOGICAL_ARCHITECTURE.md`         Décomposition logique,
                                                                    composants et
                                                                    responsabilités

  ARCH-04                 `ARCH-04_INTERACTION_ARCHITECTURE.md`     Interactions,
                                                                    collaborations et flux
                                                                    principaux

  ARCH-05                 `ARCH-05_CROSS_CUTTING_ARCHITECTURE.md`   Sécurité, résilience,
                                                                    traçabilité,
                                                                    supervision et autres
                                                                    préoccupations
                                                                    transversales

  ARCH-06                 `ARCH-06_ARCHITECTURAL_DECISIONS.md`      Décisions
                                                                    architecturales,
                                                                    justifications,
                                                                    conséquences et sujets
                                                                    reportés

  ARCH-07                 `ARCH-07_REQUIREMENTS_TRACEABILITY.md`    Traçabilité des
                                                                    exigences vers les
                                                                    éléments architecturaux

  ---                     `STATUS.md`                               État, version et
                                                                    validation des
                                                                    livrables du chantier
  -----------------------------------------------------------------------------------------

Cette structure est une organisation documentaire de départ. Le contenu
pourra être regroupé ou ajusté si cela améliore la cohérence, sans
perdre les informations attendues.

Les diagrammes nécessaires seront intégrés aux documents concernés ou
placés dans un répertoire dédié, par exemple
`docs/architecture/diagrams/`. Leur format de source devra être conservé
afin de permettre leur maintenance.

## 8. Contenu minimal attendu des livrables

### 8.1 ARCH-01 --- Exigences et contraintes architecturales

Le document devra recenser les exigences et contraintes qui influencent
directement l'architecture. Chaque entrée devra comporter, lorsque
pertinent :

-   un identifiant ;
-   une description synthétique ;
-   la référence source ;
-   son statut ;
-   son applicabilité au MVP ;
-   ses conséquences ou implications architecturales ;
-   les questions restant à résoudre.

Il ne devra pas recopier intégralement les documents d'exigences.

### 8.2 ARCH-02 --- Architecture générale

Le document devra présenter :

-   le contexte du système ;
-   les acteurs et systèmes externes pertinents ;
-   les grandes parties constituantes ;
-   les frontières du système ;
-   les responsabilités de chaque partie ;
-   les relations principales ;
-   les hypothèses et limites de la vue.

### 8.3 ARCH-03 --- Architecture logique

Pour chaque sous-système ou composant logique identifié, le document
devra préciser :

-   son objectif ;
-   ses responsabilités ;
-   les responsabilités explicitement exclues ;
-   ses entrées et sorties au niveau conceptuel ;
-   ses dépendances ;
-   les autres composants avec lesquels il collabore ;
-   les exigences auxquelles il contribue à répondre.

La décomposition doit rester justifiée par les besoins du MVP. Le nombre
de composants ne doit pas être fixé à l'avance.

### 8.4 ARCH-04 --- Architecture des interactions

Le document devra présenter les interactions principales et, lorsque
nécessaire, des scénarios représentatifs :

-   demande de service et réservation ;
-   paiement et confirmation ;
-   attribution et autorisation d'accès ;
-   demande effectuée directement sur place ;
-   parcours assisté et parcours autonome ;
-   début, suivi et fin d'utilisation d'une capsule ;
-   remontée d'état ou d'événement d'un équipement ;
-   indisponibilité d'un composant ou perte de communication ;
-   rétablissement de la communication et rapprochement des états.

Ces scénarios servent à expliquer l'architecture. Ils ne remplacent pas
les exigences fonctionnelles ni les spécifications détaillées.

### 8.5 ARCH-05 --- Architecture transversale

Le document devra préciser les responsabilités architecturales et
principes retenus pour les sujets transversaux. Il devra distinguer les
principes établis des mécanismes techniques restant à spécifier.

### 8.6 ARCH-06 --- Décisions architecturales

Chaque décision importante devra contenir :

-   un identifiant ;
-   un titre ;
-   un statut : PROPOSÉE, VALIDÉE, REJETÉE ou REMPLACÉE ;
-   le contexte et le problème à résoudre ;
-   les exigences et contraintes concernées ;
-   les options examinées, lorsque cela est utile ;
-   la décision retenue ;
-   sa justification ;
-   ses conséquences ;
-   les sujets reportés vers une spécification ultérieure.

Une décision non validée ne doit pas être présentée comme une règle
d'architecture acquise.

### 8.7 ARCH-07 --- Traçabilité

La matrice devra permettre de relier :

-   les exigences fonctionnelles et non fonctionnelles pertinentes ;
-   les composants ou responsabilités architecturales concernés ;
-   les vues ou décisions qui apportent la réponse ;
-   les éventuelles lacunes ou questions ouvertes.

La traçabilité doit permettre de vérifier qu'aucune exigence importante
du MVP n'a été oubliée et qu'aucune responsabilité majeure n'a été
introduite sans justification.

## 9. Règles de gestion du périmètre MVP

Le MVP constitue le périmètre de réalisation initial. Il ne doit pas
être confondu avec la totalité des capacités possibles à terme pour
RAHTI.

Pour chaque capacité examinée, le chantier devra distinguer :

-   **Nécessaire au MVP :** indispensable à la première mise en service
    ou explicitement exigé pour son fonctionnement sûr et cohérent.
-   **Préparation à l'évolution :** point dont l'architecture doit tenir
    compte pour éviter un verrouillage injustifié, sans nécessairement
    l'implémenter dans le MVP.
-   **Hors périmètre du MVP :** capacité qui ne doit pas être conçue ou
    détaillée comme une fonction de la première version.

Cette classification ne doit pas servir à écarter unilatéralement une
exigence validée. Si une exigence de référence paraît incompatible avec
le périmètre initial envisagé, le point doit être signalé et soumis à
décision dans le cadre documentaire approprié.

Aucune fonctionnalité ne doit être ajoutée au MVP uniquement parce
qu'elle serait techniquement intéressante ou faciliterait une évolution
hypothétique.

## 10. Sujets à reporter vers les spécifications spécialisées

À l'issue de la conception, les livrables devront identifier les sujets
à approfondir dans les documents appropriés, notamment :

  ---------------------------------------------------------------------------
  Sujet                   Résultat attendu dans le    Spécification
                          chantier architectural      ultérieure
  ----------------------- --------------------------- -----------------------
  Technologies            Besoins et responsabilités  Choix technologiques
  logicielles             à couvrir                   

  Infrastructure          Rôle des environnements et  Infrastructure et
                          grandes frontières de       déploiement
                          déploiement, si nécessaire  

  Matériel                Catégories d'équipements et Spécifications
                          responsabilités             matérielles
                          d'interaction               

  Communications          Besoins d'échange, sens des Protocoles et
                          flux et contraintes         communications
                          conceptuelles               

  Données                 Responsabilités de gestion  Modèle de données
                          et besoins conceptuels      

  API                     Frontières d'interaction et Contrats et
                          responsabilités des         spécifications d'API
                          producteurs/consommateurs   

  Sécurité                Principes, frontières de    Spécifications de
                          confiance et                sécurité
                          responsabilités             

  Interfaces utilisateur  Catégories d'utilisateurs   Spécifications UI/UX
                          et responsabilités          
                          fonctionnelles des          
                          interfaces                  

  Exploitation            Responsabilités de          Procédures et
                          supervision et de gestion   spécifications
                                                      d'exploitation
  ---------------------------------------------------------------------------

Le report d'un sujet ne signifie pas qu'il est sans importance. Il
signifie que son niveau de détail relève d'un chantier distinct.

## 11. Règles de revue et de validation

### 11.1 Revue progressive

Les documents seront examinés progressivement, selon leur ordre de
dépendance. Une étape ne sera pas considérée comme validée du seul fait
que son contenu a été rédigé.

### 11.2 Statuts documentaires

Les statuts utilisés sont :

-   `DRAFT` : document en cours de rédaction ;
-   `EN REVUE` : document soumis à examen ;
-   `VALIDATED` : document explicitement validé ;
-   `SUPERSEDED` : document remplacé par une version ultérieure.

Le statut `VALIDATED` nécessite une validation explicite. Il ne peut pas
être déduit d'un silence ou d'une absence de commentaire.

### 11.3 Critères généraux d'acceptation

Un livrable peut être proposé à validation lorsque :

1.  son objectif et son périmètre sont clairs ;
2.  il est cohérent avec les documents de référence ;
3.  ses responsabilités et frontières sont explicites ;
4.  les termes utilisés sont définis ou non ambigus ;
5.  les exigences pertinentes sont prises en compte ;
6.  les décisions sont justifiées et leur statut est clair ;
7.  les choix techniques relevant d'autres spécifications ne sont pas
    imposés ;
8.  les hypothèses, limites et questions ouvertes sont signalées ;
9.  il ne contient pas de contradiction non résolue avec un document
    validé.

La revue doit prioritairement identifier les blocages, contradictions,
ambiguïtés ayant un impact architectural et exigences non couvertes. Les
améliorations purement rédactionnelles ne doivent pas retarder
inutilement une validation lorsque le contenu est suffisamment clair.

## 12. Gestion des changements et des points ouverts

Toute évolution du périmètre, des exigences de référence ou d'une
décision architecturale doit être explicitement documentée.

Les points non résolus doivent être consignés avec :

-   une référence ;
-   une description ;
-   leur impact potentiel ;
-   le document ou chantier responsable de leur résolution ;
-   leur statut.

Aucune hypothèse importante ne doit être transformée silencieusement en
décision.

Lorsqu'une question relève d'un choix technologique, matériel,
protocolaire, de données ou d'API, elle doit être reportée vers la
spécification correspondante, avec suffisamment de contexte pour que le
sujet puisse y être traité.

## 13. Conditions de clôture du chantier

Le chantier de conception architecturale du MVP pourra être déclaré
terminé lorsque :

-   les livrables architecturaux prévus sont rédigés et validés ;
-   les frontières et responsabilités des parties du système sont
    définies ;
-   les principales interactions sont décrites ;
-   les exigences pertinentes du MVP disposent d'une couverture
    architecturale vérifiable ;
-   les préoccupations transversales sont traitées au niveau
    architectural ;
-   les décisions importantes sont documentées et validées ;
-   les points ouverts et sujets reportés sont recensés ;
-   aucune contradiction bloquante avec les documents de référence ne
    demeure ;
-   l'architecture fournit une base cohérente pour les spécifications
    spécialisées du MVP.

La clôture du chantier ne signifie pas que les technologies, les API, le
modèle de données, les protocoles, le matériel ou le déploiement sont
spécifiés. Ces travaux restent à réaliser dans leurs chantiers
respectifs.

## 14. Décisions de cadrage à valider

Les décisions suivantes sont proposées pour validation au lancement du
chantier :

  -----------------------------------------------------------------------
  Référence               Décision proposée       Statut
  ----------------------- ----------------------- -----------------------
  CAD-ARCH-01             Le chantier porte sur   À VALIDER
                          la conception de        
                          l'architecture du       
                          système logiciel RAHTI  
                          pour son MVP.           

  CAD-ARCH-02             Les documents 00 à 03   À VALIDER
                          validés constituent les 
                          références amont        
                          obligatoires.           

  CAD-ARCH-03             Le document 04, tant    À VALIDER
                          qu'il reste DRAFT, est  
                          une source de travail   
                          et non une référence    
                          définitivement validée. 

  CAD-ARCH-04             La conception couvre la À VALIDER
                          plateforme centrale,    
                          l'environnement         
                          informatique local des  
                          stations, les           
                          interfaces des acteurs  
                          et les interactions     
                          avec les équipements    
                          des capsules, dans la   
                          mesure nécessaire au    
                          MVP.                    

  CAD-ARCH-05             La borne locale n'est   À VALIDER
                          pas une interface       
                          utilisateur directement 
                          destinée au client.     

  CAD-ARCH-06             Les choix               À VALIDER
                          technologiques,         
                          matériels détaillés,    
                          protocoles, modèle de   
                          données et API sont     
                          exclus de ce chantier   
                          et reportés vers les    
                          spécifications          
                          appropriées.            

  CAD-ARCH-07             La conception est menée À VALIDER
                          par étapes, avec revue  
                          et validation           
                          explicites des          
                          livrables.              

  CAD-ARCH-08             Toute capacité hors MVP À VALIDER
                          est identifiée comme    
                          perspective d'évolution 
                          ou hors périmètre, sans 
                          modifier implicitement  
                          les exigences validées. 
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Historique des versions

  -----------------------------------------------------------------------
  Version           Date              Description       Statut
  ----------------- ----------------- ----------------- -----------------
  1.0               29/12/2026        Création du       DRAFT --- À
                                      cadrage du        VALIDER
                                      chantier de       
                                      conception de     
                                      l'architecture    
                                      logicielle RAHTI  
                                      pour le MVP.      

  -----------------------------------------------------------------------
