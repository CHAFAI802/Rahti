
03 — Exigences fonctionnelles du projet RAHTI
Élément	Valeur
Projet	RAHTI (راحتي)
Document	03_FUNCTIONAL_REQUIREMENTS.md
Version	1.0
Statut	VALIDATED
Date	27/12/2026
Document de vision	00_PROJECT_VISION.md — version 1.0 VALIDATED
Document de périmètre	01_PROJECT_SCOPE.md — version 1.1 VALIDATED
Référence métier	02_BUSINESS_REQUIREMENTS.md — version 1.0 VALIDATED
1. Objet du document

Le présent document définit les exigences fonctionnelles du système logiciel RAHTI. Il formalise, sous forme d'exigences fonctionnelles, les comportements attendus du système afin de répondre aux décisions et besoins métier validés dans `02_BUSINESS_REQUIREMENTS.md`.

Il précise les fonctionnalités que le système doit assurer, les opérations qu'il doit permettre aux différents acteurs, les contrôles qu'il doit appliquer, les événements qu'il doit enregistrer ainsi que les résultats attendus.

Il constitue une référence pour les étapes ultérieures de conception fonctionnelle détaillée, d'architecture du système, de spécification des interfaces et de préparation des tests.

Ce document ne constitue pas une architecture technique, un modèle de données, une spécification d'API, un contrat matériel ou un choix d'implémentation. Ces éléments feront l'objet de documents spécialisés élaborés à partir des exigences validées.
2. Références documentaires et hiérarchie
Le présent document s'appuie sur les trois documents de référence validés du projet RAHTI :
00_PROJECT_VISION.md, version 1.0 VALIDATED : définit la vision générale, les objectifs et les principes directeurs du projet.
01_PROJECT_SCOPE.md, version 1.1 VALIDATED : définit le périmètre du système logiciel, ses responsabilités, ses interactions et les limites de son intervention.
02_BUSINESS_REQUIREMENTS.md, version 1.0 VALIDATED : constitue la référence métier du projet et rassemble les décisions métier DMB-01 à DMB-87.

2.1 Relation entre les documents
Les quatre documents s'inscrivent dans une continuité documentaire :
Le document 00 définit la vision et les orientations fondamentales du projet.
Le document 01 traduit cette vision en périmètre logiciel et en responsabilités.
Le document 02 formalise les décisions et règles métier à respecter.
Le présent document 03 traduit ces décisions métier en exigences fonctionnelles observables et vérifiables.
Le document 03 doit rester conforme à la vision, au périmètre et aux décisions métier validés. Il ne constitue pas une autorisation de modifier ces références.

2.2 Gestion des contradictions
Toute contradiction détectée entre une exigence fonctionnelle proposée et l'un des documents de référence doit être explicitement signalée et examinée.
Aucune contradiction ne peut être résolue par une interprétation implicite ou par une modification unilatérale d'une décision validée.
Toute modification nécessaire d'une référence documentaire doit faire l'objet d'un examen et d'une validation formelle dans le document concerné.
3. Règles de lecture et statut des exigences
1. Les exigences fonctionnelles de la version 1.0 ont été examinées et validées dans le cadre de la revue section par section et de la vérification finale. Leur statut de validation est indiqué au niveau de chaque exigence.
2. Chaque exigence possède un identifiant stable `FR-...`, une formulation non ambiguë, un critère de vérification et une ou plusieurs références aux décisions métier qui la fondent.
3. Les paramètres métier encore ouverts dans `02_BUSINESS_REQUIREMENTS.md` restent ouverts. Le présent document ne fixe pas arbitrairement les seuils, durées, règles de preuve ou autres valeurs qui n'ont pas encore été décidés.
4. Lorsqu'une décision métier définit un comportement attendu sans en préciser le mécanisme de réalisation, l'exigence fonctionnelle décrit le résultat attendu sans imposer de solution technique. Le mécanisme sera traité dans les documents de conception spécialisés.
5. Les exigences dépendant d'une condition juridique, réglementaire ou d'une capacité matérielle doivent être explicitement identifiées comme conditionnelles. Leur mise en œuvre ne peut être considérée comme autorisée avant satisfaction des conditions correspondantes.
6. Chaque exigence fonctionnelle acceptée devra être reliée à un ou plusieurs cas d'utilisation ou scénarios opérationnels ainsi qu'aux critères et cas de test permettant de vérifier son respect.

3.1 Convention d'identification
Les identifiants utilisent le préfixe `FR` (Functional Requirement), suivi d'un code correspondant au domaine fonctionnel et d'un numéro séquentiel.
Les identifiants doivent rester stables et ne jamais être réutilisés, même lorsqu'une exigence est retirée. Lorsqu'une exigence est remplacée, son historique doit conserver une référence vers l'exigence qui lui succède.

3.2 Sens des formulations
- **Le système doit :** désigne un comportement obligatoire attendu.
- **Le système peut :** désigne une capacité facultative ou autorisée, qui ne constitue pas une obligation tant qu'elle n'a pas été explicitement acceptée dans le périmètre fonctionnel.
- **À spécifier :** désigne une information, un paramètre ou un mécanisme qui reste à définir dans une étape ou un document spécialisé. Aucune valeur ou solution ne doit être présumée.
4. Principes fonctionnels transversaux

Le système RAHTI doit respecter les principes fonctionnels suivants dans l'ensemble de ses domaines.

1. **Distinction des responsabilités centrales et locales**

   La plateforme centrale assure la gestion globale du réseau, l'administration des règles commerciales, des tarifs, des paramètres centraux et la supervision multi-stations.

   La borne locale assure la coordination technique et opérationnelle de sa station. Elle n'est pas une interface destinée directement au client et ne constitue pas un kiosque de libre-service. Elle ne dispose d'aucune autonomie pour définir les tarifs, les règles commerciales ou les exceptions.

   En fonctionnement dégradé, elle applique uniquement les processus locaux préalablement autorisés et les règles métier applicables.

2. **Respect des parcours client**

   Le client présent sur place dispose de deux possibilités : un parcours assisté par un opérateur ou un parcours autonome depuis son propre smartphone. La borne locale assure le traitement technique de la demande sans devenir l'interface utilisateur du client. Les modalités détaillées de communication restent à spécifier.

3. **Responsabilité du paiement**

   Le client demeure toujours le payeur, que sa demande soit effectuée de manière autonome ou avec l'assistance d'un opérateur. Les opérations réalisées par l'opérateur pour faciliter le parcours ne lui transfèrent pas la responsabilité du paiement.

4. **Séparation des étapes du service**

   La réservation, le paiement, l'autorisation d'accès et la session effective constituent des étapes et des éléments fonctionnels distincts. L'existence de l'un ne doit pas être interprétée automatiquement comme la réalisation ou la validation des autres.

5. **Condition préalable à l'autorisation d'accès**

   Aucune autorisation d'accès à une capsule ne peut être délivrée avant la confirmation effective du paiement intégral de la prestation concernée.

6. **Choix du moyen d'accès**

   Après confirmation du paiement, le client choisit un seul moyen d'identification pour accéder à sa capsule : un code personnel ou un QR Code. Ces deux moyens correspondent à une même autorisation et ne créent pas de droits d'accès indépendants.

7. **Anonymat et minimisation des données client**

   Aucun compte personnel, numéro de téléphone, adresse électronique ou donnée d'identification civile du client n'est exigé. Les données collectées sont limitées aux informations nécessaires à la réservation, au paiement, à l'autorisation d'accès et à l'exploitation du service, dans le respect des obligations réglementaires applicables.

8. **Distinction entre disponibilité technique et commerciale**

   La disponibilité technique d'une capsule ne signifie pas nécessairement qu'elle est commercialement disponible. La disponibilité commerciale tient notamment compte des réservations, des sessions en cours, des opérations de nettoyage, des maintenances et des incidents.

9. **Gestion des droits et des périmètres d'accès**

   Les fonctionnalités et informations accessibles à chaque utilisateur sont déterminées selon ses responsabilités, ses habilitations et son périmètre opérationnel. L'accès aux informations d'une station ne confère pas automatiquement un accès aux données des autres stations.

10. **Traçabilité des opérations**

    Les actions effectuées par les utilisateurs, les opérations sensibles et les changements d'état doivent être enregistrés et associés aux acteurs ou systèmes concernés. La consultation de ces informations reste limitée aux droits et périmètres d'accès attribués.

11. **Continuité de service et fonctionnement dégradé**

    En cas de perte de communication avec la plateforme centrale, la station peut poursuivre uniquement les opérations locales autorisées, conformément aux règles métier RAHTI et aux moyens effectivement disponibles.

    Les nouvelles réservations à distance vers une station injoignable sont suspendues. Les événements locaux sont enregistrés puis synchronisés avec la plateforme centrale à la reconnexion. La station ne redevient éligible aux nouvelles réservations centrales qu'après confirmation de la synchronisation et de la réconciliation de son état.

12. **Primauté de la sécurité des personnes**

    Le déclenchement d'une alerte d'urgence depuis une capsule ne doit pas dépendre de l'utilisation d'un smartphone, d'un code personnel ou d'un QR Code.

    La possibilité pour un occupant de quitter sa capsule en situation d'urgence doit rester indépendante de la validité de sa réservation, du paiement, de la disponibilité de la plateforme centrale et du fonctionnement du contrôle d'accès normal.

    Après une évacuation, une capsule reste indisponible jusqu'à la réalisation et à la validation des vérifications requises avant sa remise en service.

5. Acteurs et contextes d'utilisation

Le système RAHTI prend en compte plusieurs catégories d'acteurs humains, de systèmes et d'équipements participant à son fonctionnement.

Les responsabilités présentées ci-dessous décrivent leur intervention fonctionnelle dans le système. Elles ne constituent pas une matrice définitive des rôles et permissions. Les droits détaillés, les habilitations et les éventuelles délégations seront définis dans un document spécialisé.

Les fonctions présentées ne supposent pas nécessairement des postes organisationnels distincts. Un employé peut exercer plusieurs fonctions selon les responsabilités qui lui sont attribuées.

5.1 Acteurs humains

| Acteur | Responsabilité fonctionnelle |
|---|---|
| Client | Demande ou réserve une capsule, choisit son moyen d'accès, demeure responsable du paiement et utilise le service. Il peut suivre un parcours assisté ou effectuer sa demande directement depuis son propre smartphone. Aucun compte personnel ni identité civile obligatoire n'est requis. |
| Employé RAHTI | Exécute les missions qui lui sont attribuées, réalise les opérations correspondant à ses responsabilités et utilise les fonctions de gestion du personnel, notamment le pointage, selon ses habilitations. |
| Opérateur | Assure la modération et l'assistance du parcours client sur place. Il accompagne le client et réalise les manipulations opérationnelles autorisées sous sa propre identité utilisateur. Son intervention ne modifie ni l'identité du payeur ni les responsabilités du client. La fonction d'opérateur est définie par les tâches exercées et non par une affiliation organisationnelle. |
| Chef de station | Supervise l'exploitation quotidienne de sa station, la disponibilité des capsules, les incidents, les interventions, les tâches et le personnel local. Il consulte les informations financières de sa station et examine et valide les demandes de remboursement avant leur exécution. |
| Personnel chargé du nettoyage | Réalise les opérations de nettoyage qui lui sont attribuées, renseigne leur état d'exécution et fournit les justificatifs ou preuves requis. |
| Technicien habilité | Intervient sur les équipements dans les limites de ses habilitations, traite les incidents techniques, réalise les opérations de maintenance et renseigne les résultats de ses interventions. |
| Administrateur central | Assure l'administration générale du réseau, des règles et paramètres centraux, des tarifs, des habilitations et des fonctions de supervision relevant de ses responsabilités. |
| Responsable habilité chargé des contrôles de présence | Examine les résultats des contrôles visuels aléatoires de présence et traite les situations relevant de ses habilitations. Cette responsabilité peut être exercée au niveau central, conformément à DMB-87. |

Les responsabilités du chef de station et de l'administration centrale doivent respecter la séparation des compétences et des périmètres définie dans les décisions métier. Un responsable local ne dispose pas automatiquement de pouvoirs d'administration centrale.

5.2 Systèmes et équipements en interaction

Le système logiciel RAHTI repose sur plusieurs composants informatiques et interagit avec différents équipements physiques et systèmes externes nécessaires à son fonctionnement.

Ces éléments ne constituent pas des acteurs humains. Leur intervention est limitée à leurs fonctions respectives et à leurs capacités techniques.

5.2.1 Composants du système RAHTI

| Composant | Rôle fonctionnel |
|---|---|
| Plateforme centrale RAHTI | Assure la gestion globale de l'activité, l'administration des règles métier, des tarifs et des paramètres centraux, ainsi que la supervision de l'ensemble des stations. |
| Borne informatique locale RAHTI | Assure la coordination technique et opérationnelle de sa station, la communication avec les capsules, le traitement des demandes locales autorisées, la génération des moyens d'accès et la conservation des événements locaux en fonctionnement dégradé. |
| Services logiciels de gestion | Assurent les fonctions de réservation, paiement, contrôle des accès, exploitation, maintenance, gestion du personnel, pointage, supervision et reporting, selon leur répartition dans le système. |

5.2.2 Équipements physiques des capsules et de la station

| Équipement | Rôle fonctionnel |
|---|---|
| Contrôleurs électroniques des capsules | Exécutent les commandes reçues et transmettent les états et événements disponibles à la borne locale. |
| Interfaces de commande et de détection des capsules | Permettent les interactions entre le logiciel et les équipements physiques des capsules. Leurs fonctions et capacités précises restent à spécifier. |
| Interface physique de contrôle d'accès client | Permet au client de présenter son QR Code ou de saisir son code personnel pour accéder à la capsule. Son emplacement physique et son organisation matérielle restent à définir. |
| Dispositif physique de déclenchement d'urgence | Permet au client de déclencher directement une alerte depuis la capsule, sans utiliser son smartphone ni son moyen normal d'accès. Ses caractéristiques matérielles restent à spécifier. |
| Réseau local de la station | Assure la communication entre la borne locale et les équipements des capsules. |
| Connexion Internet | Assure la communication entre la borne locale et la plateforme centrale. |

La borne locale, les interfaces physiques de contrôle d'accès et les contrôleurs électroniques des capsules constituent des fonctions distinctes. Leur éventuelle intégration dans un même équipement physique ne doit pas entraîner de confusion entre leurs responsabilités fonctionnelles.

5.2.3 Équipements et systèmes externes

| Équipement / système | Rôle fonctionnel |
|---|---|
| Smartphone personnel du client | Permet au client d'effectuer de manière autonome une demande sur place et d'interagir avec les services RAHTI selon les modalités de communication définies. |
| Terminaux des employés et intervenants habilités | Permettent l'accès aux fonctions de gestion correspondant aux responsabilités et permissions attribuées. Ils peuvent notamment être utilisés pour les opérations de supervision, d'exploitation et de pointage. |
| Équipements automatisés d'encaissement | Permettent le traitement et la confirmation des paiements en espèces lorsque ce moyen est utilisé. |
| Prestataires ou systèmes externes de paiement | Participent au traitement des paiements électroniques et fournissent les informations de confirmation ou de résultat nécessaires à l'enregistrement des transactions, lorsqu'un prestataire externe intervient. |

Les modalités d'intégration, les capacités matérielles et les protocoles de communication de ces équipements et systèmes seront définis dans les documents spécialisés.

Leur présence dans le périmètre fonctionnel ne signifie pas que leur modèle, leur fabricant ou leur technologie sont déjà sélectionnés.
5.3 Contextes d'utilisation

Le système RAHTI doit prendre en charge les différents contextes d'utilisation correspondant aux activités commerciales, opérationnelles, administratives et techniques du projet.

Les contextes ci-dessous décrivent les principales situations dans lesquelles les acteurs humains et les systèmes interagissent avec RAHTI. Ils constituent un cadre général pour l'identification ultérieure des cas d'utilisation et des exigences fonctionnelles détaillées.

**a) Réservation préalable à distance**

Le client utilise les services RAHTI pour consulter les disponibilités des capsules, effectuer une demande de réservation, suivre son traitement, procéder au paiement et obtenir les informations nécessaires à l'utilisation du service.

**b) Demande directement sur place avec assistance**

Le client demande une capsule directement dans une station avec l'accompagnement d'un opérateur. Celui-ci assure la modération du parcours, aide le client dans les opérations nécessaires et réalise les manipulations autorisées sous sa propre identité utilisateur.

**c) Demande directement sur place en autonomie**

Le client effectue sa demande directement depuis son propre smartphone, sans intervention d'un opérateur. Le système prend en charge le traitement de la demande et communique avec les équipements locaux selon les modalités autorisées. La borne locale assure le traitement technique sans constituer une interface directement utilisée par le client.

**d) Gestion financière du service**

RAHTI assure le traitement et le suivi des opérations financières associées aux prestations : paiements, confirmation des transactions, paiements échoués ou incertains, remboursements, calcul des recettes et consultation des informations financières selon les responsabilités et permissions attribuées.

**e) Utilisation et cycle opérationnel des capsules**

Le système assure le suivi du cycle d'utilisation des capsules, depuis leur attribution jusqu'à la fin effective de l'occupation. Ce contexte comprend notamment les autorisations d'accès, les sessions actives, les sorties temporaires et retours, les demandes de prolongation, les transferts éventuels vers une autre capsule, ainsi que les opérations de nettoyage et de vérification nécessaires à leur remise en disponibilité.

**f) Exploitation quotidienne des stations**

RAHTI accompagne les responsables et les employés dans la gestion quotidienne des stations. Ce contexte comprend notamment les procédures d'ouverture et de clôture de la journée d'exploitation, le suivi de l'état des capsules, la gestion des incidents, le nettoyage, la maintenance, l'attribution et le suivi des tâches, ainsi que la transmission des informations entre équipes.

**g) Gestion du personnel et suivi des présences**

Le système prend en charge les opérations relatives au personnel : gestion administrative, affectations, habilitations, formations, pointage, suivi des horaires et des présences, traitement des anomalies ainsi que les contrôles complémentaires prévus par les décisions métier.

Les contrôles visuels aléatoires de présence prévus par DMB-87 constituent un contexte particulier dont le déploiement reste soumis aux conditions de conformité juridique et réglementaire définies dans cette décision.

**h) Administration centrale et supervision du réseau**

L'administration centrale utilise RAHTI pour gérer les règles métier, les tarifs, les paramètres centraux, les habilitations et les responsabilités relevant de son périmètre. Elle assure également la supervision de l'ensemble des stations, la consultation des informations consolidées, le suivi des alertes et les contrôles centralisés prévus par le projet.

**i) Fonctionnement dégradé et reprise après interruption**

Lorsqu'une station perd sa communication avec la plateforme centrale, RAHTI prend en charge les opérations locales autorisées, la conservation des événements et le suivi de l'état local. À la reconnexion, le système assure la synchronisation et la réconciliation des informations entre la station et la plateforme centrale. Le retour aux nouvelles réservations à distance intervient uniquement après confirmation de ces opérations.

**j) Gestion des urgences et évacuations**

Le système permet de signaler, transmettre et suivre les alertes d'urgence, de notifier le personnel habilité et d'assurer le suivi des interventions et des éventuelles évacuations.

La sécurité des occupants et leur possibilité de quitter physiquement une capsule restent indépendantes des mécanismes numériques et commerciaux. Toute capsule ayant fait l'objet d'une évacuation demeure indisponible jusqu'à la réalisation et à la validation des vérifications requises avant sa remise en service.
6. Périmètre fonctionnel et exclusions

La présente section définit les domaines fonctionnels couverts par les exigences du document 03, les limites de leur spécification et les activités explicitement exclues du périmètre logiciel RAHTI.

6.1 Périmètre fonctionnel couvert

Le présent document traduit les décisions métier DMB-01 à DMB-87, définies dans `02_BUSINESS_REQUIREMENTS.md`, en exigences fonctionnelles relatives au fonctionnement du système logiciel RAHTI.

La couverture fonctionnelle comprend notamment les domaines suivants :

- les parcours clients et les demandes de réservation, avec ou sans réservation préalable ;
- la gestion des disponibilités commerciales et techniques des capsules ;
- la tarification, les paiements, les transactions financières et les remboursements ;
- la gestion des moyens d'accès et des autorisations d'utilisation des capsules ;
- le suivi des sessions, des prolongations et des transferts entre capsules ;
- la gestion des opérations de nettoyage, des incidents et de la maintenance ;
- l'administration centrale et la supervision des stations ;
- la gestion des données clients, des notifications et de la traçabilité ;
- le fonctionnement dégradé des stations et la synchronisation après reconnexion ;
- la gestion des urgences, des alertes et du suivi des évacuations ;
- la gestion des tâches et l'organisation des opérations quotidiennes ;
- la gestion administrative du personnel, des affectations et des habilitations ;
- le pointage, le suivi des présences et le traitement des anomalies ;
- les contrôles complémentaires de présence prévus par les décisions métier.

La présence d'un domaine dans ce périmètre signifie qu'il doit être pris en compte dans l'analyse fonctionnelle. Elle ne signifie pas que tous ses paramètres sont déjà déterminés ni que toutes les fonctionnalités correspondantes sont immédiatement déployables.

Le premier déploiement de référence correspond à une installation pilote comprenant une station et quatre capsules. Le système devra toutefois être conçu pour permettre son évolution vers plusieurs stations et un parc de capsules plus important, conformément à la vision et au périmètre validés.

La définition des priorités de réalisation et des étapes de déploiement sera traitée dans la planification du projet.

6.2 Limites du présent document

Le document 03 définit les comportements fonctionnels attendus du logiciel. Il ne fixe pas les choix d'implémentation ni les caractéristiques techniques détaillées.

Les éléments suivants relèvent de documents spécialisés :

- le choix des technologies et des types d'interfaces destinées aux clients et aux utilisateurs ;
- les protocoles et contrats de communication entre la plateforme centrale, la borne locale, les capsules et les systèmes externes ;
- l'architecture logicielle et les modalités de répartition technique des traitements ;
- le modèle de données, les API, les mécanismes de transmission des messages et les solutions de stockage ;
- les caractéristiques matérielles, les systèmes d'exploitation, les capteurs et les interfaces électroniques des équipements ;
- les mécanismes techniques de sécurité, d'authentification et de protection des communications ;
- les valeurs numériques, seuils, temporisations et durées qui restent à définir dans les décisions métier ;
- les caractéristiques techniques et les modalités physiques des dispositifs de sécurité et d'évacuation.

Le traitement fonctionnel de ces sujets reste néanmoins dans le périmètre du projet lorsqu'il est nécessaire au respect des décisions métier validées.

6.3 Exclusions du périmètre logiciel

Le système RAHTI est un logiciel de gestion et de supervision. Il ne constitue pas un système de conception, de fabrication ou de construction des installations physiques.

Ne relèvent pas de son périmètre logiciel :

- la conception architecturale et mécanique des capsules ;
- la fabrication et l'assemblage des capsules ;
- la réalisation des installations électriques, de ventilation et de climatisation ;
- la construction des abris et des infrastructures physiques ;
- l'aménagement général des stations-service ;
- l'exécution matérielle des opérations de nettoyage ;
- la réalisation physique des interventions de maintenance ;
- la gestion contractuelle et commerciale de la relation entre RAHTI et l'exploitant de la station, en tant que processus indépendant du logiciel ;
- la réalisation physique des fonctions de protection incendie, de sécurité des installations et d'évacuation des personnes ;
- la gestion complète de la paie du personnel.

Ces exclusions ne signifient pas que le logiciel ne doit pas interagir avec les équipements ou assurer le suivi informatique des activités correspondantes.

Ainsi, RAHTI doit pouvoir enregistrer les opérations de nettoyage et de maintenance, suivre les incidents, recevoir les informations techniques disponibles, gérer les alertes d'urgence et assurer le suivi des évacuations, sans se substituer aux personnes chargées des interventions physiques ni aux dispositifs matériels de sécurité.

De même, le suivi des présences, des horaires et des anomalies de pointage demeure inclus dans le périmètre fonctionnel, indépendamment de l'exclusion de la gestion complète de la paie.
7. Exigences fonctionnelles

7.1 Parcours client, réservation et disponibilité

FR-CLI-001 — Prise en charge des parcours de demande
**Statut : VALIDÉE**
**Exigence :** Le système doit prendre en charge la réservation préalable à distance ainsi que la demande effectuée directement dans une station.  
**Critère de vérification :** Un scénario de réservation distante et un scénario de demande sur place peuvent être initiés et suivis séparément.  
**Traçabilité métier :** DMB-01

FR-CLI-002 — Distinction entre les origines de demande
**Statut : VALIDÉE**
**Exigence :** Le système doit identifier et conserver l’origine de chaque demande : réservation préalable à distance ou demande sur place. Pour une demande sur place, il doit distinguer le parcours assisté du parcours autonome réalisé depuis le smartphone du client.  
**Critère de vérification :** L’historique d’une demande restitue son canal et son mode de traitement sans ambiguïté.  
**Traçabilité métier :** DMB-01 à DMB-04

FR-CLI-003 — Assistance par un opérateur
**Statut : VALIDÉE**
**Exigence :** Le système doit permettre à un opérateur habilité d’accompagner un client dans les étapes prévues du parcours assisté, y compris les manipulations opérationnelles liées au paiement.  
**Critère de vérification :** Les actions réalisées par l’opérateur sont enregistrées sous son propre compte et rattachées à la demande du client.  
**Traçabilité métier :** DMB-02 ; DMB-03

FR-CLI-004 — Accord du client dans le parcours assisté
**Statut : VALIDÉE**
**Exigence :** Le système doit permettre de recueillir et de conserver la trace de l’accord du client avant l’exécution des opérations réalisées en son nom dans le parcours assisté. La modalité de recueil et de conservation reste à spécifier.  
**Critère de vérification :** Le dossier de la demande permet de retrouver la trace de l’accord requis ; une opération assistée ne transforme pas l’opérateur en demandeur ou en payeur.  
**Traçabilité métier :** DMB-04

FR-CLI-005 — Séparation du client payeur et de l’intervenant
**Statut : VALIDÉE**
**Exigence :** Le système doit distinguer le client associé à la demande en qualité de payeur de l’employé ayant éventuellement assisté le client ou enregistré une opération d’encaissement.  
**Critère de vérification :** Pour une demande assistée, le client demeure désigné comme payeur et les actions de l’employé restent attribuées à son propre compte.  
**Traçabilité métier :** DMB-03 ; DMB-05

FR-CLI-006 — Enregistrement d’une demande et de sa réservation
**Statut : VALIDÉE**
**Exigence :** Le système doit pouvoir enregistrer une réservation avant la confirmation du paiement, avec un état indiquant explicitement que le paiement est en attente ou non confirmé.  
**Critère de vérification :** Une réservation non payée existe dans le suivi mais ne génère aucune autorisation d’accès.  
**Traçabilité métier :** DMB-06 ; DMB-08

FR-CLI-007 — Recherche de disponibilité sur la période demandée
**Statut : VALIDÉE**
**Exigence :** Le système doit calculer la disponibilité commerciale des capsules pour la période exacte demandée, à partir des réservations, des sessions, des états techniques, des opérations de nettoyage, des maintenances et des incidents connus.  
**Critère de vérification :** Une capsule techniquement opérationnelle mais déjà réservée ou indisponible pour nettoyage, maintenance ou incident n’est pas proposée comme commercialement disponible.  
**Traçabilité métier :** DMB-09 ; DMB-10

FR-CLI-008 — Immobilisation temporaire d’un créneau non payé
**Statut : VALIDÉE**
**Exigence :** Le système doit pouvoir appliquer une immobilisation temporaire à un créneau faisant l’objet d’une demande non payée, conformément aux règles et paramètres configurés.  
**Critère de vérification :** Lorsqu’une immobilisation est appliquée, le créneau n’est pas attribué à une autre demande pendant la période définie ; cette immobilisation ne vaut ni paiement ni autorisation d’accès.  
**Traçabilité métier :** DMB-08

FR-CLI-009 — Expiration d’une immobilisation non payée
**Statut : VALIDÉE**
**Exigence :** À l’expiration d’une période d’immobilisation sans paiement confirmé, le système doit appliquer la règle de libération définie. Lorsqu’un créneau est libéré, il doit faire l’objet d’une nouvelle évaluation de disponibilité et de tarification avant toute nouvelle attribution.  
**Critère de vérification :** Le système applique la règle d’expiration configurée ; tout créneau libéré est réévalué selon l’état réel de la capsule et la tarification alors en vigueur.  
**Traçabilité métier :** DMB-08 ; DMB-14

FR-CLI-010 — Conservation du tarif pendant l’immobilisation
**Statut : VALIDÉE**
**Exigence :** Le système doit conserver le prix calculé pendant toute la période d’immobilisation temporaire d’une demande non payée.  
**Critère de vérification :** Le prix présenté ne varie pas pendant la période d’immobilisation ; après expiration et libération du créneau, une nouvelle demande peut être recalculée selon la tarification applicable.  
**Traçabilité métier :** DMB-14

FR-CLI-011 — Traitement d’une situation de force majeure
**Statut : VALIDÉE**
**Exigence :** Le système doit permettre d’enregistrer une demande liée à une situation de force majeure, de la distinguer d’un abandon volontaire et de suivre la décision correspondante. Lorsque la force majeure est reconnue, le choix du client entre report et remboursement intégral doit être conservé.  
**Critère de vérification :** Le dossier permet de retrouver le motif, les éléments examinés, la reconnaissance ou le rejet de la situation ainsi que le choix du client ; les cas admissibles et les justificatifs restent à spécifier.  
**Traçabilité métier :** DMB-07 ; DMB-19 ; DMB-20

FR-CLI-012 — Suivi de la réservation et de la session
**Statut : VALIDÉE**
**Exigence :** Le système doit distinguer les états de réservation, de paiement, d’autorisation d’accès et de session effective.  
**Critère de vérification :** Les changements d’état sont consultables séparément ; une réservation confirmée ne constitue pas, à elle seule, une session commencée.  
**Traçabilité métier :** DMB-06 ; DMB-25 ; DMB-26
7.2 Tarification, paiements et remboursements
FR-FIN-001 — Administration centrale des tarifs
Statut : VALIDÉE
**Exigence :** Le système doit permettre exclusivement à l'administration centrale de créer, consulter, configurer et désactiver les formules tarifaires. Toute modification d'une formule existante doit donner lieu à la création d'une nouvelle version, avec une date et une heure d'entrée en vigueur. Les versions antérieures doivent être conservées et rester consultables. Aucune station ne peut créer ou modifier une formule tarifaire.

**Critère de vérification :** Toute modification tarifaire autorisée génère une nouvelle version identifiable et traçable. Les versions antérieures restent consultables et inchangées. Toute tentative de création ou de modification locale d'un tarif est refusée.
**Traçabilité métier :** DMB-13 ; DMB-15 ; DMB-16 ; DMB-35
FR-FIN-002 — Prise en charge de plusieurs formules
Statut : VALIDÉE
**Exigence :** Le système doit permettre à l'administration centrale de définir et de gérer plusieurs modèles de tarification. Les modèles disponibles, leurs paramètres et leurs conditions d'application doivent être configurables. Des modèles tels que la tarification horaire, le forfait ou la tarification de longue durée peuvent être proposés, sans que cette liste soit exhaustive ni que leur activation soit obligatoire.

**Critère de vérification :** L'administration centrale peut configurer plusieurs modèles tarifaires distincts. Le système applique le modèle correspondant aux conditions définies, sans imposer l'activation de tous les modèles.

**Traçabilité métier :** DMB-13.
FR-FIN-003 — Tarification unifiée entre les stations
Statut : VALIDÉE
Exigence : Le système doit appliquer une même version de tarif à l’ensemble des stations pour une prestation et des conditions identiques.
Critère de vérification : Une même demande soumise aux mêmes conditions produit le même tarif quelle que soit la station ; aucun tarif propre à une station n’est appliqué.
Traçabilité métier : DMB-16
FR-FIN-004 — Versionnement et date d’effet des tarifs
Statut : VALIDÉE
Exigence : Le système doit conserver les versions successives des formules tarifaires, leurs dates et heures d’entrée en vigueur et leur historique.
Critère de vérification : Une version future peut être programmée ; les versions précédentes restent consultables et associées aux réservations qui les ont utilisées.
Traçabilité métier : DMB-15
FR-FIN-005 — Gel du tarif d’une réservation payée
Statut : VALIDÉE
Exigence : Après confirmation du paiement, le système doit conserver la version tarifaire et la référence de calcul applicables à la réservation. Les prolongations et transferts liés à cette réservation respectent cette référence.
Critère de vérification : Une évolution ultérieure des tarifs généraux ne modifie pas rétroactivement le tarif de la réservation payée.
Traçabilité métier : DMB-14 ; DMB-15 ; DMB-16
FR-FIN-006 — Prise en charge des moyens de paiement
Statut : VALIDÉE
Exigence : Le système doit prendre en charge les moyens de paiement prévus : carte bancaire, QR Code de paiement, espèces par équipement automatisé et espèces remises à un opérateur habilité.
Critère de vérification : Une opération peut être associée à l’un des moyens prévus ; le canal réellement utilisé est conservé dans la transaction.
Traçabilité métier : DMB-17
FR-FIN-007 — Distinction du QR Code de paiement et du QR Code d’accès
Statut : VALIDÉE
Exigence : Le système doit traiter le QR Code utilisé pour initier ou réaliser un paiement comme un élément distinct du QR Code d’accès à la capsule.
Critère de vérification : Les deux QR Codes ont des usages et des traitements identifiés séparément ; un QR Code de paiement ne peut pas être interprété comme un moyen d’accès.
Traçabilité métier : DMB-17 ; DMB-25
FR-FIN-008 — Enregistrement et états d’une transaction
Statut : VALIDÉE
**Exigence :**

Le système doit enregistrer chaque transaction financière avec un identifiant unique permettant de retrouver la station et la capsule concernées, ainsi que la prestation, le montant, le moyen de paiement utilisé, la date et l'heure et l'état de la transaction.

Il doit conserver l'historique des transactions confirmées, échouées ou annulées, ainsi que les opérations de remboursement total ou partiel et leurs références associées.

**Critère de vérification :**

Chaque transaction peut être retrouvée à partir de son identifiant. Sa consultation permet d'identifier la station et la capsule concernées, de vérifier ses caractéristiques et de retracer son évolution ainsi que les éventuels remboursements associés.

**Traçabilité métier :** DMB-17 ; DMB-19.
FR-FIN-009 — Confirmation selon le canal de paiement
Statut : VALIDÉE
Exigence : Le système doit reconnaître un paiement comme confirmé uniquement après réception d’une confirmation effective et vérifiable provenant du canal compétent. Pour les espèces remises directement, l’enregistrement est effectué par l’opérateur identifié.
Critère de vérification : Une simple initiation ou déclaration non confirmée ne fait pas passer la transaction à l’état payé ; une remise d’espèces par opérateur conserve l’identité de l’opérateur, la station, le montant et l’horodatage.
Traçabilité métier : DMB-05 ; DMB-23
FR-FIN-010 — Gestion des paiements en attente
Statut : VALIDÉE
Exigence : Le système doit conserver à l’état « en attente » toute transaction dont le résultat réel n’est pas encore connu.
Critère de vérification : Une transaction en attente ne génère pas d’autorisation d’accès ; le système vérifie le résultat avant de permettre une nouvelle tentative afin d’éviter un double paiement ou une double comptabilisation.
Traçabilité métier : DMB-24
FR-FIN-011 — Verrouillage de l’autorisation tant que le paiement intégral n’est pas confirmé
Statut : VALIDÉE
Exigence : Le système doit vérifier la confirmation du paiement intégral avant toute délivrance d’autorisation d’accès.
Critère de vérification : Un paiement partiel, en attente, échoué ou non vérifiable entraîne le refus de délivrance de l’autorisation.
Traçabilité métier : DMB-06 ; DMB-24 ; DMB-46
FR-FIN-012 — Gestion des demandes de remboursement
Statut : VALIDÉE
Exigence : Le système doit enregistrer une demande de remboursement, son motif, les justificatifs disponibles, son examen, la décision, l’identité du décideur et l’exécution éventuelle.
Critère de vérification : Une demande n’est pas exécutée avant validation préalable du chef de station ; les étapes de demande, décision et exécution sont distinguées et tracées.
Traçabilité métier : DMB-19 ; DMB-20
FR-FIN-013 — Application des règles d’éligibilité au remboursement
Statut : VALIDÉE
Exigence : Le système doit distinguer l’abandon volontaire du cas de force majeure reconnu. Il doit permettre le report ou le remboursement intégral lorsque la force majeure est reconnue, sans dépendre du moyen de paiement.
Critère de vérification : Un abandon volontaire ne déclenche pas un droit automatique au remboursement ; une force majeure reconnue donne accès au choix prévu ; la décision reste soumise à validation préalable.
Traçabilité métier : DMB-07 ; DMB-19 ; DMB-20
FR-FIN-014 — Calcul automatique des recettes
Statut : VALIDÉE
Exigence : Le système doit calculer automatiquement les recettes quotidiennes à partir des transactions confirmées et les ventiler selon les moyens de paiement et les dimensions de suivi prévues.
Critère de vérification : Le total est dérivé des transactions confirmées ; la ventilation par moyen, station et, lorsque pertinent, opérateur ou équipement est disponible ; le calcul ne requiert pas de visa humain systématique.
Traçabilité métier : DMB-21
FR-FIN-015 — Distinction entre recette comptabilisée et espèces physiques
Statut : VALIDÉE
**Exigence :**

Le système doit distinguer les recettes calculées à partir des transactions financières confirmées des montants en espèces physiquement comptabilisés.

Il doit permettre le rapprochement des montants théoriques et physiques pour les paiements en espèces, ainsi que l'identification et la traçabilité des éventuels écarts constatés.

**Critère de vérification :**

Les recettes issues des transactions confirmées et les montants d'espèces physiquement comptabilisés sont consultables séparément. Les éventuels écarts entre ces montants peuvent être identifiés et tracés.

**Traçabilité métier :** DMB-20 ; DMB-21.
FR-FIN-016 — Consultation financière limitée à la station
Statut : VALIDÉE
**Exigence :**

Le système doit permettre au responsable de chaque station de consulter les informations financières relatives à sa station, notamment les transactions, les recettes, les moyens de paiement, les remboursements et les éventuels écarts de comptabilisation.

L'accès doit être strictement limité au périmètre de sa station. Le responsable ne dispose pas, au titre de cette fonction, de droits de modification des transactions ni de configuration des tarifs.

**Critère de vérification :**

Le responsable peut consulter les informations financières de sa station, sans pouvoir accéder aux données des autres stations ni modifier les transactions ou les paramètres tarifaires.

**Traçabilité métier :** DMB-20 ; DMB-21.
7.3 Autorisations d’accès et utilisation des capsules
FR-ACC-001 — Choix du moyen d’accès
Statut : VALIDÉE
Exigence :
Après confirmation intégrale du paiement, le système doit permettre au client de choisir le moyen d'identification qu'il souhaite utiliser pour accéder à sa capsule : code personnel ou QR Code.
Pour une demande sur place, le moyen choisi peut être généré par la borne locale, conformément au processus d'attribution autorisé.
Critère de vérification :
- Le choix du moyen d'accès intervient uniquement après confirmation intégrale du paiement.
- Le moyen choisi est associé à l'autorisation d'accès correspondante.
- Le choix du moyen d'accès ne crée pas une autorisation supplémentaire.
- Le QR Code d'accès est distinct du QR Code de paiement.
Traçabilité métier : DMB-06 ; DMB-25.

FR-ACC-002 — Unicité de l’autorisation sous plusieurs moyens
Statut : VALIDÉE
Exigence : Le système doit garantir qu'une session dispose d'un seul moyen d'accès actif à la fois, correspondant au choix effectué par le client : code personnel ou QR Code.

Le remplacement du moyen d'accès est autorisé uniquement en cas de perte. Il nécessite la révocation préalable de l'ancien moyen avant la génération et l'activation du nouveau.

Critère de vérification :
- Une session ne peut disposer que d'un seul moyen d'accès actif.
- Le changement de moyen est exclusivement autorisé dans le cadre d'une procédure de récupération pour perte.
- L'ancien moyen est révoqué avant l'activation du nouveau.
- Toute tentative d'utilisation de l'ancien moyen après révocation est refusée.
- L'opération de remplacement est enregistrée dans l'historique RAHTI.
Traçabilité métier : DMB-25 ; DMB-26 ; DMB-27.

FR-ACC-003 — Réutilisation pendant la session
Statut : VALIDÉE
Exigence : Le système doit permettre au client de réutiliser son moyen d'accès pendant toute la période de validité de sa session, notamment après une sortie temporaire de la capsule.

Cette réutilisation ne nécessite ni une nouvelle autorisation ni une nouvelle génération du moyen d'accès.
2. Critère de vérification
- Le moyen d'accès reste valide pendant toute la durée autorisée de la session.
- Le client peut quitter temporairement sa capsule et y revenir avec le même moyen d'accès.
- Une sortie temporaire ne met pas fin à la session.
- Le retour dans la capsule ne déclenche pas la création d'une nouvelle autorisation.
- La réutilisation reste soumise à la validité de l'autorisation et aux conditions de fonctionnement du dispositif local.
Traçabilité métier : DMB-26 ; DMB-44.

FR-ACC-004 — Désactivation à la fin ou à la révocation
Statut : VALIDÉE
Exigence : Le système doit désactiver le moyen d’accès lorsque la session prend effectivement fin ou lorsque l’autorisation est révoquée.
Critère de vérification : Après fin effective ou révocation, une tentative avec l’ancien moyen est refusée et enregistrée.
Traçabilité métier : DMB-26
FR-ACC-005 — Récupération anonyme d’un moyen d’accès perdu
Statut : VALIDÉE
Exigences: Le système doit permettre au client de récupérer son accès sans exiger son identité civile ni un code de récupération indépendant. La procédure doit s'appuyer sur des informations opérationnelles relatives à la réservation, à la station et à la capsule concernée, ainsi que sur l'historique RAHTI.

Après vérification suffisamment concluante, le système doit révoquer l'ancien moyen d'accès avant d'activer le nouveau. Une session ne peut disposer que d'un seul moyen d'accès actif à la fois.

Critères de vérification :
1. La récupération ne nécessite pas l'identité civile du client.
2. La référence de réservation seule ne suffit pas à autoriser la récupération.
3. La vérification s'appuie sur plusieurs informations opérationnelles et sur l'historique RAHTI.
4. L'ancien moyen est révoqué avant l'activation du nouveau.
5. L'ancien moyen ne permet plus aucun accès après révocation.
6. Le nouveau moyen est associé à la même autorisation et à la même session.
7. L'intervention est intégralement tracée.
Traçabilité métier : DMB-27 ; DMB-41 ; DMB-42.

FR-ACC-006 — Journalisation des tentatives d’accès
Statut : VALIDÉE
Exigence : Le système doit enregistrer systématiquement toute tentative d'accès à une capsule, qu'elle soit acceptée ou rejetée. Avant d'autoriser l'accès, il doit vérifier que le moyen présenté correspond à une autorisation active et que cette autorisation concerne la capsule sollicitée. 

Critères de vérification :
- Toute tentative d'accès acceptée est enregistrée.
- Toute tentative d'accès rejetée est enregistrée.
- Le système vérifie l'existence et la validité de l'autorisation.
- Le système vérifie la correspondance entre l'autorisation et la capsule sollicitée.
- Le résultat de chaque tentative peut être retrouvé dans l'historique RAHTI.
- Les éléments détaillés de journalisation sont définis dans la spécification de sécurité.
Traçabilité métier : DMB-28.
FR-ACC-007 — Protection contre les tentatives d’accès répétées
Statut : VALIDÉE
Exigence : Le système doit comptabiliser les tentatives d'accès invalides successives et déclencher une mesure de protection temporaire ainsi qu'un signalement lorsque le seuil configuré est atteint.

La mesure de protection doit porter exclusivement sur le moyen d'accès concerné. Elle ne doit entraîner ni la révocation de l'autorisation légitime du client, ni le blocage de sa session, ni l'affectation des autres capsules. 

Critères de vérification :
1. Les tentatives invalides successives sont comptabilisées.
2. Le seuil de déclenchement est configurable.
3. Lorsque le seuil est atteint, le moyen d'accès concerné fait l'objet d'une protection temporaire.
4. Un signalement est généré.
5. La session légitime du client reste active.
6. Les autres capsules ne sont pas affectées.
7. La protection temporaire ne provoque pas automatiquement la révocation de l'autorisation.
Traçabilité métier : DMB-28 ; DMB-29.
7.4 Cycle opérationnel des capsules, incidents et maintenance
FR-OPS-001 — Mise en indisponibilité temporaire sur anomalie
Statut : VALIDÉE
Exigence : Le système doit permettre à un opérateur de signaler une anomalie et de déclencher la mise en indisponibilité temporaire d'une capsule, sans autorisation préalable du chef de station, lorsqu'il constate un problème susceptible d'affecter la sécurité, le fonctionnement ou l'utilisation normale de celle-ci. 

Critères de vérification :
1. L'opérateur peut signaler une anomalie.
2. L'opérateur peut déclencher la mise en indisponibilité temporaire sans autorisation préalable du chef de station.
3. Le signalement et la mise en indisponibilité sont enregistrés et traçables.
4. Le droit de mise en indisponibilité ne confère pas automatiquement le droit de remise en service.
Traçabilité métier : DMB-30.
FR-OPS-002 — Registre centralisé des incidents
Statut : VALIDÉE
Exigence :Le système doit créer et maintenir un registre centralisé des incidents. Chaque incident doit disposer d'un identifiant unique et comporter les informations relatives à la station et à la capsule ou à l'équipement concerné, la date et l'heure de détection, la nature et la gravité de l'anomalie, son origine, les interventions réalisées, le responsable du traitement, le résultat final ainsi que la date et l'heure de résolution.

Critères de vérification :
1. Chaque incident possède un identifiant unique.
2. L'incident est rattaché à une station et à une capsule ou à un équipement.
3. Son origine est identifiable : détection automatique ou signalement humain.
4. Les interventions et le responsable du traitement sont enregistrés.
5. Le résultat final et les informations de résolution sont conservés.
6. L'incident reste consultable dans l'historique après sa résolution.
7. Un incident peut être retrouvé par station ou équipement.
Traçabilité : DMB-32.

FR-OPS-003 — Rétablissement après incident simple
Statut : VALIDÉE
Exigence : Le système doit rétablir automatiquement la disponibilité d'une capsule affectée par une anomalie simple, uniquement lorsque les contrôles techniques requis ont été effectués et que leurs résultats satisfont les conditions de rétablissement définies.

Critères de vérification :
1. Le rétablissement automatique intervient uniquement pour les anomalies qualifiées de simples.
2. Les contrôles techniques requis doivent être satisfaits avant le rétablissement.
3. Une simple sélection manuelle par un opérateur ne peut pas déclencher à elle seule la remise en disponibilité.
4. Le rétablissement est enregistré dans l'historique de l'incident.
Traçabilité : DMB-31.
FR-OPS-004 — Rétablissement après panne nécessitant intervention
Statut : VALIDÉE
Exigence : Le système doit permettre le rétablissement de la disponibilité d'une capsule affectée par une panne nécessitant une réparation ou une intervention spécialisée, uniquement après l'enregistrement de l'intervention réalisée par un technicien habilité, la résolution de la panne et la vérification du bon fonctionnement de la capsule.

Critères de vérification :
1. L'intervention est réalisée par un technicien habilité.
2. L'intervention et les opérations effectuées sont enregistrées dans le système.
3. La résolution de la panne doit être constatée.
4. Le bon fonctionnement de la capsule doit être vérifié avant son rétablissement.
5. La clôture administrative de l'intervention ne déclenche pas automatiquement la remise en disponibilité commerciale de la capsule.
Traçabilité : DMB-31 et DMB-34.

FR-OPS-005 — Planification de la maintenance préventive
Statut : VALIDÉE
Exigence : Le système doit permettre à l'administration centrale de configurer les calendriers et les fréquences de maintenance préventive pour chaque capsule ou équipement, de calculer automatiquement les échéances correspondantes et de déclencher les alertes nécessaires à leur suivi.

Critères de vérification :
1. L'administration centrale peut configurer les calendriers et les fréquences de maintenance préventive par capsule ou équipement.
2. Le système calcule automatiquement les échéances à partir des paramètres configurés.
3. Les opérations de maintenance échues et à venir sont consultables.
4. Le système déclenche les alertes correspondant aux échéances de maintenance.
5. Les contrôles et interventions de maintenance préventive sont suivis et historisés.
6. Le système permet de programmer une période d'indisponibilité d'une capsule lorsque la maintenance prévue l'exige.
Traçabilité métier : DMB-33.
FR-OPS-006 — Enregistrement des interventions de maintenance
Statut : VALIDÉE
Exigence : Le système doit enregistrer et conserver, pour chaque intervention de maintenance préventive ou corrective, un identifiant unique, l'équipement concerné, le type et le motif de l'intervention, les dates et heures de début et de clôture, l'intervenant responsable, les opérations effectuées, les pièces remplacées le cas échéant ainsi que le résultat de l'intervention.

Critères de vérification :
1. Chaque intervention possède un identifiant unique.
2. L'équipement concerné, le type et le motif de l'intervention sont enregistrés.
3. Les dates et heures de début et de clôture sont conservées.
4. L'intervenant responsable est identifié.
5. Les opérations effectuées et les pièces remplacées, le cas échéant, sont enregistrées.
6. Le résultat de l'intervention est enregistré.
7. Un technicien habilité peut clôturer lui-même l'intervention qu'il a réalisée.
8. Les informations de l'intervention restent consultables dans l'historique après sa clôture.
9. La clôture de l'intervention ne déclenche pas automatiquement la remise en disponibilité commerciale de la capsule.
Traçabilité métier : DMB-34.
FR-OPS-007 — Déclenchement du nettoyage après occupation
Statut : VALIDÉE
Exigence : À la fin effective de l'occupation d'une capsule, le système doit déclencher le processus post-occupation comprenant les opérations de nettoyage et de vérification applicables.

Critères de vérification :
1. Le déclenchement du processus intervient après la fin effective de l'occupation.
2. L'expiration de la durée réservée ne déclenche pas, à elle seule, le processus post-occupation.
3. Le système enregistre le déclenchement du processus de nettoyage et de vérification.
4. Le processus est associé à la capsule concernée et à la session d'occupation correspondante.
Traçabilité métier : DMB-10.
FR-OPS-008 — Blocage de disponibilité jusqu’à la fin du nettoyage
Statut : VALIDÉE
Exigence : Le système doit maintenir une capsule en indisponibilité commerciale après la fin de son occupation, jusqu'à l'achèvement des opérations obligatoires de nettoyage et de vérification et à la confirmation de résultats conformes aux conditions requises.

Critères de vérification :
1. La capsule demeure indisponible commercialement pendant le processus de nettoyage et de vérification.
2. Un nettoyage incomplet empêche le rétablissement de la disponibilité commerciale.
3. Une vérification incomplète ou présentant un résultat non conforme empêche également ce rétablissement.
4. Le système ne rétablit la disponibilité commerciale qu'après confirmation de l'achèvement des opérations obligatoires et de la conformité des résultats.
Traçabilité métier : DMB-09 et DMB-10.
FR-OPS-009 — Traitement des demandes de prolongation
Statut : VALIDÉE
Exigence : Le système doit vérifier la disponibilité de la période supplémentaire avant de confirmer toute prolongation.
Critère de vérification : Aucune prolongation n’est confirmée sans contrôle de disponibilité pour la période demandée.
Traçabilité métier : DMB-11 ; DMB-12
FR-OPS-010 — Prolongation dans la capsule actuelle
Statut : VALIDÉE
Exigence : Lorsque la capsule actuelle est disponible pour toute la période supplémentaire demandée, le système doit permettre au client de prolonger son occupation dans cette même capsule, en appliquant les règles tarifaires et de paiement prévues pour la prolongation.

Critères de vérification :
1. Le système vérifie la disponibilité de la capsule actuelle pour toute la période supplémentaire demandée.
2. La prolongation est proposée au client uniquement lorsque cette disponibilité est confirmée.
3. Le calcul du montant respecte le tarif de référence de la réservation initiale payée, conformément à DMB-14.
4. La prolongation n'est confirmée qu'après acceptation du client et confirmation du paiement requis.
5. La prolongation confirmée maintient la continuité de l'occupation dans la même capsule.
6. Aucun processus de nettoyage intermédiaire n'est déclenché.
7. Le processus de nettoyage est déclenché à la fin effective de l'occupation.
Traçabilité métier : DMB-11, DMB-12 et DMB-14.
FR-OPS-011 — Proposition de transfert vers une autre capsule
Statut : VALIDÉE
Exigence : Lorsque la capsule actuellement occupée est réservée ou indisponible pour la période supplémentaire demandée, le système doit rechercher une autre capsule commercialement disponible pour cette période et permettre de proposer au client un transfert vers cette capsule.

Critères de vérification :
1. Le système identifie l'indisponibilité de la capsule actuelle pour la période supplémentaire demandée.
2. Il recherche une autre capsule commercialement disponible pour cette période.
3. La proposition de transfert est soumise à l'acceptation du client.
4. Le transfert n'est confirmé qu'après acceptation du client et confirmation du paiement requis.
5. Les règles tarifaires applicables à la réservation initiale payée sont conservées, conformément à DMB-14.
6. Le transfert est traité comme une opération distincte de la prolongation dans la capsule actuelle.
7. La première capsule suit le processus de nettoyage après sa libération effective.
Traçabilité métier : DMB-11, DMB-12 et DMB-14.
FR-OPS-012 — Traitement de l’expiration sans prolongation
Statut : VALIDÉE
Exigence : Le système doit détecter l’expiration de la durée autorisée lorsqu’aucune prolongation n’a été confirmée, déclencher la procédure de fin d’occupation prévue et notifier les acteurs concernés afin d’organiser la libération effective de la capsule.

Critères de vérification :
1. Le système détecte l’expiration de la durée autorisée en l’absence de prolongation confirmée.
2. Il déclenche la procédure de fin d’occupation prévue et notifie les acteurs concernés.
3. L’expiration ne vaut pas, à elle seule, libération effective de la capsule.
4. Aucune prolongation tacite ni facturation supplémentaire automatique n’est générée par la seule expiration.
5. Le processus de nettoyage et de vérification est déclenché après la libération effective de la capsule.
6. La capsule reste indisponible commercialement jusqu'à l'achèvement des opérations obligatoires de nettoyage et de vérification, conformément à FR-OPS-008.
Traçabilité métier : DMB-12 ; DMB-10 ; DMB-09.

7.5 Gouvernance, habilitations, audit et supervision
FR-GOV-001 — Gestion différenciée des responsabilités
Statut : VALIDÉE
Exigence : Le système doit appliquer la répartition des responsabilités entre l'administration centrale et le chef de station. L'administration centrale assure la supervision globale du réseau, la gestion globale des habilitations, l'accès aux données consolidées et la gestion exclusive des tarifs et des formules commerciales. Le chef de station assure la supervision de l'exploitation quotidienne de sa station, notamment le suivi de la disponibilité des capsules, des incidents, de la maintenance, du personnel opérationnel et la consultation des recettes locales.

Critères de vérification :
1. L'administration centrale dispose des fonctions de supervision et d'administration à l'échelle du réseau.
2. Le chef de station dispose des fonctions de supervision opérationnelle limitées à sa station.
3. Le chef de station peut consulter les recettes locales de sa station.
4. La création, la modification et la gestion des tarifs et des formules commerciales sont exclusivement réservées à l'administration centrale.
5. Le chef de station ne peut pas exécuter une opération réservée à l'administration centrale, sauf délégation explicitement prévue.
6. Le chef de station ne dispose pas automatiquement de pouvoirs d'administration technique globale.
Traçabilité métier : DMB-35.

FR-GOV-002 — Contrôle des accès selon les responsabilités
Statut : VALIDÉE
Exigence : Le système doit contrôler l'accès aux informations et aux fonctions selon les responsabilités attribuées à chaque utilisateur, ses habilitations et son périmètre opérationnel. Les droits d'accès ne doivent pas dépendre uniquement de l'intitulé de fonction, mais des responsabilités effectivement attribuées. L'accès aux données d'une station ne confère pas automatiquement l'accès aux données des autres stations.

Critères de vérification :
1. Un opérateur accède uniquement aux informations nécessaires aux demandes et opérations qu'il traite.
2. Un chef de station accède aux informations opérationnelles et financières de sa station.
3. Un technicien accède aux informations relatives aux équipements, incidents et interventions qui le concernent.
4. L'administrateur central accède aux informations et fonctions de supervision de l'ensemble du réseau, selon ses habilitations.
5. Le système vérifie les responsabilités et habilitations attribuées avant d'autoriser l'accès à une information ou une fonction.
6. L'accès aux données d'une station ne permet pas automatiquement de consulter celles d'une autre station.
7. Les opérations sensibles sont tracées.
Traçabilité métier : DMB-36 ; DMB-67 ; DMB-80.

FR-GOV-003 — Journal d’audit central et journaux par station
Statut : VALIDÉE
Exigence : Le système doit alimenter automatiquement un journal d’audit centralisé regroupant les événements de toutes les stations. Ce journal doit être organisé et consultable par station, dans le respect des responsabilités, des habilitations et des périmètres d'accès définis.

Les événements sensibles doivent être enregistrés automatiquement. Les utilisateurs ordinaires ne doivent pouvoir ni modifier ni supprimer les événements enregistrés.

Critères de vérification :
1. Le système regroupe dans un journal d'audit centralisé les événements enregistrés sur l'ensemble des stations.
2. Les événements peuvent être consultés et organisés par station.
3. Le chef de station peut consulter uniquement les journaux de sa station.
4. L'administrateur central peut consulter les journaux de toutes les stations.
5. Les opérateurs et techniciens accèdent uniquement aux événements relevant de leurs opérations et de leurs habilitations.
6. Les événements sensibles sont enregistrés automatiquement, sans dépendre d'une saisie manuelle par un utilisateur.
7. Un utilisateur ordinaire ne peut ni modifier ni supprimer un événement enregistré.
8. Les durées de conservation des journaux restent à définir selon les obligations applicables.
Traçabilité métier : DMB-36 ; DMB-37.
FR-GOV-004 — Tableaux de bord actualisés automatiquement
Statut : VALIDÉE
Exigence : Le système doit alimenter et actualiser automatiquement les tableaux de bord à partir des données opérationnelles et financières enregistrées dans RAHTI, sans nécessiter de saisie manuelle de rapports par les employés.

Le chef de station dispose d'un tableau de bord présentant les indicateurs de sa station. L'administration centrale dispose d'une vue consolidée présentant les indicateurs de l'ensemble du réseau.

Critères de vérification :
1. Les tableaux de bord sont alimentés automatiquement à partir des données enregistrées dans RAHTI.
2. Leur actualisation ne nécessite aucune saisie manuelle de rapports par les employés.
3. Le chef de station consulte uniquement les indicateurs relevant de sa station.
4. L'administration centrale consulte les indicateurs consolidés de l'ensemble du réseau.
5. Les données présentées respectent les périmètres d'accès définis dans les habilitations.
Traçabilité métier : DMB-38.
FR-GOV-005 — Gouvernance et supervision
Statut : VALIDÉE
Exigence : Le système doit permettre de consulter et de générer des rapports à partir des données enregistrées dans RAHTI, pour une période choisie.

Il doit prendre en charge les rapports périodiques quotidiens, hebdomadaires et mensuels, permettre leur diffusion périodique et proposer leur exportation aux formats PDF et Excel.

Le chef de station peut consulter et exporter les rapports relatifs à sa station. L'administration centrale peut consulter et exporter les rapports individuels de chaque station ainsi que les rapports consolidés de l'ensemble du réseau.

Critères de vérification :
1. Les rapports peuvent être consultés directement dans RAHTI.
2. L'utilisateur peut choisir la période couverte par un rapport.
3. Le système prend en charge les rapports quotidiens, hebdomadaires et mensuels.
4. Le système permet la diffusion périodique des rapports.
5. Les rapports peuvent être exportés aux formats PDF et Excel.
6. Le chef de station ne peut consulter et exporter que les rapports de sa station.
7. L'administration centrale peut consulter et exporter les rapports individuels de chaque station et les rapports consolidés du réseau.
8. Les droits d'accès et d'exportation respectent les périmètres définis dans les habilitations.
Traçabilité métier : DMB-38 ; DMB-39.

FR-GOV-006 — Génération automatique des notifications et alertes
Statut : VALIDÉE
Exigence : Le système doit générer automatiquement les notifications destinées aux clients, les alertes opérationnelles et les alertes de supervision centrale, en réponse aux événements métier enregistrés dans RAHTI.

Cette génération ne doit pas nécessiter de saisie manuelle obligatoire par les employés. Les canaux et modalités de transmission des notifications et alertes sont définis séparément.

Critères de vérification :
1. L'enregistrement d'un événement métier déclenche automatiquement les notifications ou alertes qui lui sont associées.
2. Le système distingue les notifications destinées aux clients, les alertes opérationnelles et les alertes de supervision centrale.
3. La génération ne nécessite aucune saisie manuelle obligatoire par un employé.
4. Les notifications et alertes sont produites conformément aux événements déclencheurs définis.
5. Les canaux et modalités de transmission peuvent être définis indépendamment de la logique de génération.
Traçabilité métier : DMB-40.
FR-GOV-007 — Espace temporaire anonyme du client
Statut : VALIDÉE
Exigence : Le système doit mettre à disposition du client un espace temporaire et anonyme permettant de consulter les informations relatives à sa réservation, au moyen d'une référence générée par RAHTI, sans imposer la création d'un compte personnel ni la fourniture de coordonnées personnelles.

Cet espace permet notamment de consulter les notifications relatives à la réservation.

Dans le parcours assisté, l'opérateur peut communiquer au client les informations et notifications disponibles dans cet espace.

La durée de validité de la référence et ses mécanismes de protection doivent être définis dans les spécifications techniques correspondantes.

Critères de vérification :
1. RAHTI génère une référence permettant au client d'accéder temporairement à son espace de réservation.
2. L'accès à cet espace ne nécessite pas de compte personnel.
3. Aucun numéro de téléphone ou courriel n'est obligatoire.
4. Le client peut consulter les informations relatives à sa réservation et les notifications disponibles.
5. Dans le parcours assisté, l'opérateur peut communiquer ces informations au client.
6. La référence d'accès à l'espace de réservation est distincte du moyen d'accès physique à la capsule.
7. La durée de validité et les mécanismes de protection de la référence sont définis dans les spécifications techniques.
Traçabilité métier : DMB-41 ; DMB-42.
FR-GOV-008 — Minimisation des données client
Statut : VALIDÉE
Exigence : Le système doit appliquer une politique de minimisation des données client. Il ne doit exiger aucune donnée d'identification civile du client, notamment son nom, son prénom, une pièce d'identité, un numéro de téléphone ou une adresse électronique, ni imposer la création d'un compte personnel.

RAHTI ne collecte et ne traite que les informations strictement nécessaires à la réservation, au paiement, à l'autorisation d'accès et à l'exploitation du service.

Les durées de conservation des données doivent être définies selon leur nature et les obligations opérationnelles, financières et réglementaires applicables.

Critères de vérification :
1. Le client peut utiliser le service sans fournir de nom, prénom, pièce d'identité, numéro de téléphone ou adresse électronique.
2. Aucun compte personnel n'est obligatoire pour réserver, payer ou accéder au service.
3. Les données collectées sont limitées à celles nécessaires à la réservation, au paiement, à l'autorisation d'accès et à l'exploitation.
4. Le système ne collecte pas de données d'identification civile du client à des fins non prévues par les exigences métier.
5. Les durées de conservation sont définies selon la nature des données et les obligations applicables.
6. Les accès aux données client respectent les responsabilités et périmètres d'habilitation définis dans les exigences de gouvernance.
Traçabilité métier : DMB-41 ; DMB-42 ; DOC-01 §5.3.

7.6 Fonctionnement dégradé, connectivité et synchronisation
FR-RES-001 — Détection et état de connectivité des stations
Statut : VALIDÉE
Exigence : Le système doit permettre à la plateforme centrale de surveiller automatiquement la connectivité de chaque station et de distinguer les états suivants :
- Connectée et opérationnelle.
- Déconnectée.
- Reconnectée avec synchronisation en cours.
- Reconnectée avec synchronisation terminée.
Toute perte de connexion et tout rétablissement doivent être enregistrés dans le journal d'audit central. Lorsqu'une station devient injoignable, le système doit générer une alerte destinée à l'administrateur central.

Critères de vérification :
1. La plateforme centrale surveille automatiquement la connectivité de chaque station.
2. Les quatre états de connectivité définis sont distingués.
3. Toute perte de connexion est enregistrée dans le journal d'audit central.
4. Tout rétablissement de connexion est également enregistré.
5. Une alerte est générée et transmise à l'administrateur central lorsqu'une station devient injoignable.
6. L'état de connectivité de chaque station est consultable par l'administration centrale.
Traçabilité métier : DMB-48.
FR-RES-002 — Suspension des réservations distantes pour une station injoignable
Statut : VALIDÉE
Exigence : Lorsqu'une station perd sa communication avec la plateforme centrale, le système doit la considérer comme temporairement injoignable et la retirer des disponibilités proposées pour les nouvelles réservations à distance.

Cette suspension ne doit pas entraîner la suppression de la station du réseau ni interrompre les opérations locales autorisées en mode dégradé.

Les réservations centrales confirmées avant la déconnexion doivent rester prises en compte par la station. La plateforme centrale ne doit attribuer aucune nouvelle réservation à distance à cette station tant qu'elle ne peut pas connaître son état réel.

Critères de vérification :
1. La perte de communication entraîne automatiquement le passage de la station à l'état temporairement injoignable.
2. La station est retirée des disponibilités proposées pour les nouvelles réservations à distance.
3. Aucune nouvelle réservation distante ne peut être attribuée à cette station pendant son indisponibilité de communication.
4. La station reste enregistrée et identifiable dans le réseau RAHTI.
5. Les opérations locales autorisées en mode dégradé peuvent se poursuivre.
6. Les réservations centrales confirmées avant la déconnexion restent prises en compte localement.
7. La suspension des réservations distantes est maintenue jusqu'à la synchronisation et à la réconciliation confirmées conformément aux exigences correspondantes.
Traçabilité métier : DMB-47 ; DMB-48 ; DMB-49.

FR-RES-003 — Continuité des autorisations existantes
Statut : VALIDÉE
Exigence : En cas de perte de communication centrale, la station doit permettre la poursuite d’une session existante lorsque le client dispose d’une réservation payée et d’une autorisation encore valide vérifiable localement.
Critère de vérification : Le client peut continuer sa session et effectuer une sortie temporaire suivie d’un retour tant que l’autorisation reste valide et que les équipements locaux fonctionnent.
Traçabilité métier : DMB-43 ; DMB-44
FR-RES-004 — Traitement local limité des nouvelles demandes
Statut : VALIDÉE

Exigence : En cas de perte de communication avec la plateforme centrale, le système doit permettre à la station de continuer à traiter localement les nouvelles demandes effectuées directement sur place, pour ses propres capsules et dans les limites des règles métier préconfigurées et des ressources locales effectivement disponibles.

Ce traitement doit permettre de consulter les disponibilités locales, d'enregistrer une nouvelle demande et d'affecter une capsule, sans nécessiter de décision centrale en temps réel.

Le système doit permettre le traitement local du paiement lorsque son résultat peut être effectivement confirmé par le canal utilisé. Il doit également permettre à la borne locale de générer le code personnel ou le QR Code choisi par le client, dans le cadre du traitement de cette demande.

Aucune autorisation d'accès ne peut être délivrée avant la confirmation effective du paiement intégral, conformément aux règles métier applicables.

Cette capacité de traitement local ne doit pas permettre de confirmer de nouvelles réservations à distance pour la station déconnectée.

Critères de vérification :
1. Une nouvelle demande effectuée directement sur place peut être traitée localement pendant une interruption de communication avec la plateforme centrale, dans les limites autorisées.
2. Le système permet de consulter les disponibilités locales avant toute affectation de capsule.
3. Le système permet d'enregistrer la demande locale et de l'affecter à une capsule appartenant à la station concernée.
4. Le traitement respecte les règles métier préconfigurées et les ressources locales effectivement disponibles.
5. Le système permet de traiter localement un paiement uniquement lorsque son résultat peut être effectivement confirmé par le canal utilisé.
6. La borne locale peut générer le code personnel ou le QR Code choisi dans le cadre du traitement de la demande.
7. Aucune autorisation d'accès n'est délivrée tant que le paiement intégral n'est pas effectivement confirmé.
8. Les demandes, affectations, opérations de paiement et événements associés sont conservés localement en vue de leur synchronisation après reconnexion.
9. Le traitement de nouvelles demandes locales ne rend pas la station éligible aux nouvelles réservations à distance pendant sa déconnexion.

Traçabilité métier : DMB-45 ; DMB-46 ; DMB-06 ; DMB-47.
FR-RES-005 — Conditions d’accès au parcours autonome local hors connexion
Statut : VALIDÉE
Exigence : Le système doit permettre le parcours autonome depuis le smartphone du client en mode dégradé uniquement lorsque la connectivité nécessaire entre le smartphone et les services locaux est effectivement disponible.
Critère de vérification : En l’absence de cette connectivité locale, le système ne présente pas le parcours autonome comme réalisable et applique les autres modalités locales autorisées.
Traçabilité métier : DMB-01 ; DMB-45
FR-RES-006 — Confirmation locale d’un paiement hors connexion
Statut : VALIDÉE

Exigence : En cas d'interruption de communication entre la station et la plateforme centrale, le système doit permettre de confirmer et d'enregistrer localement un paiement uniquement lorsque le canal utilisé fournit une confirmation effective et vérifiable du résultat du paiement.

Les paiements en espèces peuvent être confirmés et enregistrés localement lorsqu'ils sont effectivement reçus par un opérateur ou un équipement automatisé.

Un paiement électronique dont le résultat ne peut pas être vérifié localement ou demeure incertain doit rester en attente et ne peut être considéré comme confirmé.

Aucune autorisation d'accès ne peut être délivrée tant que le paiement intégral n'est pas effectivement confirmé, conformément à DMB-06.

Critères de vérification :
1. Le système vérifie que le canal de paiement utilisé fournit une confirmation effective et vérifiable localement.
2. Un paiement en espèces effectivement reçu par un opérateur peut être confirmé et enregistré localement.
3. Un paiement en espèces effectivement reçu par un équipement automatisé peut être confirmé et enregistré localement.
4. Un paiement électronique dont le résultat demeure incertain reste en attente et n'est pas considéré comme confirmé.
5. Un paiement non confirmé ne peut déclencher aucune autorisation d'accès.
6. Aucune autorisation d'accès n'est délivrée tant que le paiement intégral n'est pas effectivement confirmé.
7. Les confirmations et enregistrements locaux des paiements sont conservés pour leur synchronisation avec la plateforme centrale après rétablissement de la communication.

Traçabilité métier : DMB-46 ; DMB-06.
FR-RES-007 — Conservation locale des événements
Statut : VALIDÉE
Exigence : Pendant une interruption de communication avec la plateforme centrale, le système local doit enregistrer et conserver les opérations et événements générés au niveau de la station.

Ces événements comprennent notamment les demandes de réservation locales, les affectations de capsules, les paiements, les autorisations et tentatives d'accès, les sessions d'utilisation, les incidents et les changements d'état des équipements.

Chaque événement doit conserver les informations nécessaires à sa traçabilité, notamment son origine locale, son rattachement à la station concernée et sa date et heure d'enregistrement.

Les événements doivent être conservés localement jusqu'à leur transmission et leur intégration confirmée par la plateforme centrale.

Critères de vérification :
1. Les opérations et événements survenus pendant la déconnexion sont enregistrés localement.
2. Les catégories d'événements mentionnées dans l'exigence sont couvertes.
3. Chaque événement conserve son origine locale et son rattachement à la station concernée.
4. Chaque événement dispose d'une date et heure d'enregistrement.
5. Les événements restent disponibles localement jusqu'à confirmation de leur intégration centrale.
6. Une interruption de communication ne provoque pas la perte des événements déjà enregistrés.
Traçabilité métier : DMB-43 ; DMB-47 ; DMB-49.
FR-RES-008 — Synchronisation et réconciliation après reconnexion
Statut : VALIDÉE
Exigence : Lorsqu'une station rétablit sa communication avec la plateforme centrale, le système doit déclencher automatiquement la synchronisation des données.

La station doit transmettre à la plateforme centrale l'ensemble des événements enregistrés localement depuis la rupture de communication, ainsi que son état opérationnel actuel complet.

La plateforme centrale doit intégrer les événements reçus, actualiser l'état de la station et réconcilier les données locales avec les réservations centrales confirmées avant la déconnexion.

La plateforme centrale doit confirmer à la station la réception et l'intégration des données transmises. En cas de transmission interrompue ou répétée, le système doit garantir l'absence de perte d'événements et de doublons dans les données centrales.

La station ne doit redevenir éligible aux nouvelles réservations à distance qu'après confirmation de la synchronisation et de la réconciliation.

Critères de vérification :
1. Le rétablissement de la communication déclenche automatiquement le processus de synchronisation.
2. La station transmet tous les événements enregistrés localement depuis la rupture de communication.
3. La station transmet son état opérationnel actuel complet.
4. La plateforme centrale intègre les événements reçus et actualise l'état de la station.
5. Les réservations centrales confirmées avant la déconnexion sont prises en compte lors de la réconciliation.
6. Les incohérences éventuelles entre les données locales et centrales sont détectées et traitées avant la fin de la réconciliation.
7. La plateforme centrale confirme à la station la réception et l'intégration des données.
8. Les transmissions répétées ou interrompues ne provoquent ni perte d'événements ni création de doublons.
9. La station reste exclue des nouvelles réservations distantes tant que la synchronisation et la réconciliation ne sont pas confirmées.
10. Une fois ces opérations confirmées, la station peut redevenir éligible aux nouvelles réservations distantes, sous réserve des autres conditions de disponibilité.
Traçabilité métier : DMB-43 ; DMB-47 ; DMB-48 ; DMB-49.
FR-RES-009 — Perte de communication entre la borne locale et une capsule
Statut : VALIDÉE

Exigence : Lorsqu'une capsule perd sa communication avec la borne locale, le système doit suspendre toute nouvelle affectation à cette capsule et enregistrer l'incident correspondant.

Cette perte de communication ne doit pas entraîner automatiquement l'indisponibilité des autres capsules de la station, qui peuvent poursuivre leur exploitation selon leur propre état opérationnel.

Un client disposant déjà d'une autorisation d'accès valide peut continuer à utiliser sa capsule uniquement si le dispositif de contrôle d'accès de celle-ci est capable de vérifier localement et de manière autonome la validité de cette autorisation pendant la perte de communication avec la borne.

La reprise des nouvelles affectations à la capsule concernée n'est autorisée qu'après le rétablissement de la communication avec la borne locale et la vérification du bon fonctionnement.

Critères de vérification :
1. La perte de communication entre une capsule et la borne locale est détectée.
2. Toute nouvelle affectation à la capsule concernée est suspendue pendant cette perte de communication.
3. L'incident est enregistré dans le système.
4. Les autres capsules de la station ne deviennent pas automatiquement indisponibles du seul fait de cette perte de communication et poursuivent leur exploitation selon leur propre état.
5. Un client disposant déjà d'une autorisation d'accès valide peut poursuivre l'utilisation de sa capsule uniquement si le dispositif de contrôle d'accès peut vérifier cette autorisation localement et de manière autonome.
6. La reprise des nouvelles affectations à la capsule concernée est conditionnée au rétablissement de la communication avec la borne locale.
7. Le bon fonctionnement de la capsule et de sa communication avec la borne est vérifié avant la reprise des nouvelles affectations.

Traçabilité métier : DMB-50.
FR-RES-010 — Perte de communication avec le dispositif de contrôle d’accès
Statut : VALIDÉE
Exigence : Lorsqu'un dispositif de contrôle d'accès d'une capsule perd sa communication avec le système local, toute nouvelle autorisation d'accès à cette capsule doit être suspendue et l'incident doit être enregistré et signalé.

Si un client se trouve à l'intérieur de la capsule, le système doit préserver sa possibilité de sortir en toute sécurité, indépendamment du fonctionnement du dispositif normal de contrôle d'accès.

Après une sortie temporaire, le retour dans la capsule doit être suspendu tant que le dispositif ne peut pas vérifier la validité de l'autorisation d'accès.

Le rétablissement de la communication ne suffit pas, à lui seul, à remettre la capsule en service : le dispositif de contrôle d'accès doit faire l'objet d'une vérification préalable.

Critères de vérification :
1. La perte de communication avec le dispositif de contrôle d'accès est détectée.
2. Toute nouvelle autorisation d'accès à la capsule concernée est suspendue.
3. L'incident est enregistré et signalé aux acteurs concernés.
4. Un client déjà présent dans la capsule conserve la possibilité de sortir en toute sécurité.
5. La sortie de secours reste indépendante de la réservation, du paiement, de la plateforme centrale et du dispositif normal de contrôle d'accès.
6. Après une sortie temporaire, le retour est suspendu si le dispositif ne peut pas vérifier la validité de l'autorisation.
7. Le rétablissement de la communication déclenche une vérification du dispositif avant sa remise en service.
8. La capsule ne retrouve son fonctionnement normal qu'après vérification satisfaisante du dispositif.
Traçabilité métier : DMB-51 ; DMB-56.

7.7 Urgences, évacuation et sécurité des personnes
FR-SAF-001 — Enregistrement d’une alerte déclenchée depuis la capsule
Statut : VALIDÉE
Exigence : Le système doit prévoir, dans chaque capsule, un dispositif physique de déclenchement d'urgence disposant d'un fonctionnement local indépendant de la connexion à la plateforme centrale. Ce dispositif doit permettre à l'occupant de déclencher une alerte sans utiliser son smartphone, son code d'accès ou son QR Code.

L'alerte doit être prise en charge et enregistrée localement, puis transmise à la plateforme centrale lorsque la communication est disponible.

Le déclenchement doit provoquer une signalisation lumineuse visible depuis l'extérieur de la capsule, permettant au personnel présent de localiser rapidement la capsule concernée. Une signalisation sonore locale peut également être prévue de manière optionnelle, selon la configuration de la station.

Critère de vérification :
- Le dispositif reste opérationnel sans connexion à la plateforme centrale.
- L'événement est enregistré localement et transmis après rétablissement de la communication.
- La signalisation lumineuse extérieure est déclenchée et permet d'identifier la capsule concernée.
- La signalisation sonore est facultative.
Traçabilité : DMB-52 ; DMB-53.
FR-SAF-002 — Suivi obligatoire d’une alerte d’urgence
Statut : VALIDÉE
Exigence : Le système doit assurer le suivi obligatoire de toute alerte d'urgence jusqu'à sa vérification, son traitement et sa clôture par un membre du personnel habilité de la station concernée.

Toute alerte doit être enregistrée, signalée au personnel habilité et transmise à la plateforme centrale lorsque la communication est disponible. Elle ne peut être ignorée ni supprimée automatiquement, y compris lorsqu'elle résulte d'un déclenchement accidentel.

Le système doit conserver l'historique de l'alerte, les vérifications effectuées, les actions entreprises, les intervenants et les changements de statut.

Critère de vérification :
- Toute alerte reste suivie jusqu'à sa clôture.
- Le personnel habilité de la station concernée assure sa vérification et son traitement.
- Chaque intervention et changement de statut est tracé.
- L'historique reste consultable après la clôture.
- La transmission à la plateforme centrale intervient lorsque la communication est disponible.
Traçabilité métier : DMB-53 ; DMB-54 ; DMB-55.
FR-SAF-003 — Qualification et clôture d’un déclenchement accidentel
Statut : VALIDÉE
Exigence : Le système doit permettre à un membre du personnel habilité de qualifier une alerte comme résultant d’un déclenchement accidentel, uniquement après vérification de la situation.

La qualification doit obligatoirement être accompagnée :
- du motif justifiant le caractère accidentel du déclenchement ;
- de l'identification du membre du personnel ayant effectué la vérification ;
- de la date et de l'heure de la vérification.
La clôture de l'alerte ne peut être effectuée que par un membre du personnel habilité. Elle doit conserver intégralement l'événement initial, les informations de qualification et l'ensemble des actions réalisées.

Critère de vérification :
- La qualification accidentelle nécessite une vérification préalable.
- Seul un membre du personnel habilité peut effectuer cette qualification et clôturer l'alerte.
- Le motif et l'identité de l'intervenant sont obligatoirement enregistrés.
- La clôture ne supprime ni l'alerte initiale ni son historique.
- Toutes les opérations sont horodatées et traçables.
Traçabilité métier : DMB-54.
FR-SAF-004 — Escalade vers les services de secours
Statut : VALIDÉE
Exigence : Le système doit permettre au personnel habilité d’enregistrer l’escalade d’une situation vers les services publics de secours et d’en suivre les suites.
Critère de vérification : L’enregistrement de l’escalade ne doit pas imposer une validation informatique préalable qui retarderait l’appel aux secours ou une action immédiate de protection.
Traçabilité métier : DMB-55
FR-SAF-005 — Indépendance de la sortie d’urgence
Statut : VALIDÉE
Exigence : Le système doit garantir que la sortie d’une capsule en situation d’urgence reste possible indépendamment :
- de la validité ou de l’état de la réservation ;
- de la confirmation ou de l’état du paiement ;
- de la disponibilité de la plateforme centrale ;
- du fonctionnement normal du dispositif de contrôle d’accès ;
- de la disponibilité de la connexion réseau.
Une défaillance du système numérique ou du dispositif de contrôle d’accès ne doit en aucun cas empêcher un occupant de quitter la capsule en situation d’urgence.

Le système doit également permettre de signaler et de tracer les situations ayant nécessité le recours à une sortie d’urgence, afin qu’elles puissent faire l’objet d’un suivi approprié.
Critères de vérification
- La sortie d’urgence reste possible sans validation numérique.
- Une réservation expirée, annulée ou non payée ne peut pas empêcher la sortie.
- Une indisponibilité de la plateforme centrale ou une perte de connexion ne peut pas bloquer la sortie.
- Une panne du dispositif de contrôle d’accès ne peut pas empêcher l’ouverture nécessaire à la sortie.
- Les situations de sortie d’urgence peuvent être signalées et tracées dans RAHTI.
Traçabilité métier : DMB-56.
FR-SAF-006 — Mise en indisponibilité après évacuation
Statut : VALIDÉE
Exigence : Le système doit automatiquement mettre en indisponibilité toute capsule ayant fait l’objet d’une évacuation, quelle que soit la cause de celle-ci.

La capsule doit rester indisponible jusqu’à la réalisation et à la validation des vérifications requises avant sa remise en service.

La nature et l’étendue des vérifications doivent être adaptées à l’événement ayant provoqué l’évacuation. Lorsqu’une anomalie nécessitant une intervention technique est détectée, la capsule ne peut être remise en service qu’après réalisation de l’intervention et validation des contrôles requis.

Le système doit enregistrer les informations relatives à l’évacuation, les vérifications effectuées, leurs résultats, les éventuelles interventions techniques et la décision de remise en service.
Critères de vérification
- Toute capsule évacuée passe en indisponibilité.
- Cette indisponibilité est maintenue jusqu’à la validation des vérifications requises.
- Les vérifications sont adaptées à la nature de l’événement.
- Toute anomalie nécessitant une intervention technique empêche la remise en service avant résolution.
- La remise en service est enregistrée et traçable.
- L’historique de l’évacuation et des opérations associées est conservé.
Traçabilité métier : DMB-57.
7.8 Journée d’exploitation, équipes et tâches opérationnelles
FR-TASK-001 — Ouverture de la journée d’exploitation
Statut : VALIDÉE
Exigence : Le système doit assurer l’enregistrement et le suivi de l’ouverture de chaque journée d’exploitation d’une station, sous la responsabilité du chef de station.

La procédure d’ouverture doit notamment comprendre :
- l’enregistrement du début de la journée d’exploitation ;
- la vérification de l’état opérationnel des capsules ;
- la prise en compte des incidents et des opérations de maintenance en cours ;
- le recensement des réservations et des sessions clients actives.
Le système doit conserver le résultat de cette procédure et signaler au chef de station les anomalies ou situations nécessitant une intervention.
Critères de vérification
- L’ouverture de la journée est enregistrée et horodatée.
- L’état opérationnel des capsules est pris en compte.
- Les incidents et maintenances en cours sont recensés.
- Les réservations et sessions actives sont identifiées.
- Les anomalies constatées sont signalées au chef de station.
- L'historique des opérations d'ouverture est conservé.
Traçabilité métier : DMB-58 ; DMB-60.
FR-TASK-002 — Clôture de la journée d’exploitation
Statut : VALIDÉE
Exigence : Le système doit permettre la clôture formelle de la journée d’exploitation de chaque station, sous la responsabilité du chef de station.

La procédure de clôture doit comprendre :
- l’établissement du bilan quotidien de la station ;
- le calcul automatique des recettes de la journée ;
- le recensement des réservations encore actives ;
- le recensement des sessions clients encore en cours ;
- le recensement des incidents non résolus ;
- la conservation des événements et opérations enregistrés durant la journée.
La clôture doit être enregistrée et historisée. Elle ne doit en aucun cas interrompre une session client en cours, ni modifier artificiellement son état ou ses conditions d’utilisation.
Critères de vérification
- La clôture formelle relève de la responsabilité du chef de station.
- Le bilan quotidien est établi et les recettes sont calculées automatiquement.
- Les réservations et sessions encore actives sont identifiées dans le bilan.
- Les incidents non résolus sont recensés.
- Les événements et opérations de la journée sont conservés.
- La clôture ne provoque ni interruption ni modification automatique d'une session client en cours.
Traçabilité métier : DMB-58 ; DMB-59.
FR-TASK-003 — Configuration des horaires de journée
Statut : VALIDÉE
Exigence : Le système doit permettre à l’administration centrale de configurer, pour chaque station, l’heure de début et l’heure de clôture de sa journée opérationnelle.

Les opérations réalisées dans une station doivent être automatiquement rattachées à la journée opérationnelle correspondante, conformément aux horaires configurés.

Le changement de journée opérationnelle, y compris lorsqu’il intervient à minuit, ne doit pas interrompre une session client en cours. Cette session doit conserver son état et ses conditions d’utilisation jusqu’à sa fin effective.
Critères de vérification
- L’administration centrale peut configurer les horaires de chaque station.
- Chaque station applique ses propres horaires configurés.
- Les opérations sont rattachées à la journée opérationnelle correspondante.
- Le rattachement ne dépend pas uniquement du changement de date à minuit.
- Le changement de journée ne provoque aucune interruption d’une session client en cours.
- Les horaires configurés sont appliqués aux procédures d’ouverture et de clôture.
Traçabilité métier : DMB-59.
FR-TASK-004 — Déclenchement automatique et intervention manuelle
Statut : VALIDÉE
Exigence : Le système doit déclencher automatiquement les procédures d’ouverture et de clôture de la journée d’exploitation de chaque station, conformément aux horaires configurés par l’administration centrale.

Le chef de station doit être informé des résultats de chaque déclenchement ainsi que des éventuelles anomalies détectées.

Le système doit également permettre au chef de station d'intervenir manuellement lorsque la situation l'exige.

Toute intervention manuelle doit obligatoirement :
- être effectuée par un membre du personnel disposant des habilitations requises ;
- être accompagnée d'un motif justifiant l'intervention ;
- être horodatée et associée à l'identité de son auteur ;
- être conservée dans l'historique des opérations.
Une intervention manuelle ne doit jamais permettre de contourner les contrôles métier ou les exigences de sécurité.
Critères de vérification
- Les procédures d'ouverture et de clôture sont déclenchées automatiquement selon les horaires configurés.
- Le chef de station reçoit les résultats et les anomalies éventuelles.
- Les interventions manuelles sont réservées au personnel habilité.
- Chaque intervention manuelle comporte un motif, une identité et un horodatage.
- Les interventions sont historisées et traçables.
- Aucune intervention manuelle ne peut contourner les contrôles métier ou de sécurité.
Traçabilité métier : DMB-60.
FR-TASK-005 — Transmission entre équipes
Statut : VALIDÉE
Exigence : Le système doit intégrer une procédure obligatoire de transmission lors de chaque changement d’équipe dans une station.

Cette transmission doit permettre à l’équipe sortante de communiquer à l’équipe entrante les informations nécessaires à la continuité de l’exploitation, notamment :
- l’identification des membres du personnel sortant et entrant ;
- la date et l’heure de la transmission ;
- l’état des capsules occupées ou indisponibles ;
- les incidents non résolus ;
- les opérations de maintenance en cours ;
- les opérations non terminées ;
- les observations utiles à la continuité de l’exploitation.
Le système doit permettre à l’équipe entrante de consulter les informations transmises.

Chaque transmission doit être conservée dans l’historique, avec identification des intervenants et traçabilité des informations communiquées.
Critères de vérification
- Une transmission est obligatoire à chaque changement d’équipe.
- Les membres du personnel sortant et entrant sont identifiés.
- La transmission est horodatée.
- Les informations opérationnelles requises sont enregistrées.
- L’équipe entrante peut consulter les informations transmises.
- L’historique des transmissions est conservé et consultable.
- Les responsabilités des intervenants sont traçables.
Traçabilité métier : DMB-61.
FR-TASK-006 — Création et suivi des tâches opérationnelles
Statut : VALIDÉE
Exigence : Le système doit permettre de gérer les tâches opérationnelles récurrentes ou ponctuelles nécessaires au fonctionnement des stations RAHTI.

Ces tâches couvrent notamment les domaines suivants :
- exploitation des capsules ;
- nettoyage et entretien ;
- maintenance ;
- sécurité ;
- opérations financières ;
- autres activités nécessaires au fonctionnement quotidien de la station.
Le système doit permettre d'attribuer ces tâches au personnel disposant des habilitations requises et d'en suivre la réalisation.

Chaque tâche doit disposer d'une référence permettant son identification et son suivi tout au long de son cycle de vie.

Lorsqu'une tâche nécessite un contrôle automatique effectué par un équipement, une simple déclaration humaine ne peut pas remplacer le résultat technique exigé.
Critères de vérification
- Le système permet de créer des tâches récurrentes et ponctuelles.
- Les tâches sont identifiables individuellement.
- Chaque tâche peut être attribuée à un membre du personnel habilité.
- Le système permet de suivre l'avancement et la réalisation des tâches.
- Les tâches nécessitant un contrôle technique ne peuvent pas être validées sur la seule base d'une déclaration humaine.
- L'historique des tâches et de leurs réalisations est conservé.
Traçabilité métier : DMB-62 ; DMB-65.
FR-TASK-007 — Définition centrale et attribution locale des tâches
Statut : VALIDÉE
Exigence : Le système doit permettre à l'administration centrale de définir les tâches opérationnelles applicables aux stations RAHTI, notamment :
- les tâches communes à l'ensemble des stations ;
- les tâches obligatoires ;
- les fréquences et échéances de réalisation ;
- les compétences et habilitations requises pour leur exécution.
Le système doit permettre au chef de station de consulter les tâches applicables à sa station, de les attribuer au personnel disposant des compétences et habilitations requises et de créer des tâches ponctuelles relevant de son périmètre de responsabilité.

Le système doit empêcher la suppression ou le contournement local d'une tâche obligatoire définie par l'administration centrale.
Critères de vérification
- L'administration centrale peut définir et configurer les tâches applicables aux stations.
- Les tâches obligatoires et leurs fréquences ou échéances sont identifiables.
- Les compétences et habilitations nécessaires sont prises en compte lors de l'attribution.
- Le chef de station peut consulter les tâches applicables à sa station.
- Le chef de station peut attribuer les tâches au personnel habilité.
- Le chef de station peut créer des tâches ponctuelles relevant de son périmètre.
- Une tâche obligatoire définie centralement ne peut être ni supprimée ni contournée localement.
Traçabilité métier : DMB-63.
FR-TASK-008 — Gestion du cycle de vie des tâches
Statut : VALIDÉE
Exigence : Le système doit permettre de suivre chaque tâche opérationnelle au cours de son cycle de vie et d'identifier les états métier suivants : à attribuer, à effectuer, en cours, en attente, bloquée, terminée et en retard.

Toute modification de l'état d'une tâche doit être enregistrée dans son historique. Une tâche bloquée doit comporter un motif de blocage.

Lorsque l'échéance d'une tâche est dépassée sans que celle-ci soit terminée, le système doit la signaler comme étant en retard et déclencher l'alerte prévue. Le retard doit rester identifiable même lorsque la tâche conserve un état d'avancement tel que « en cours » ou « bloquée ». La représentation du retard comme état distinct ou comme indicateur associé à l'état d'avancement reste à préciser lors de la conception fonctionnelle détaillée, conformément à DMB-64.

Les transitions entre états peuvent être adaptées à la nature de la tâche. Une tâche soumise à une validation technique ne peut pas être clôturée sur une simple déclaration humaine.

Critères de vérification :
- Les états métier définis pour le cycle de vie des tâches sont identifiables.
- Chaque changement d'état est enregistré dans l'historique de la tâche.
- Une tâche bloquée comporte un motif enregistré.
- Le dépassement de l'échéance déclenche une alerte et permet d'identifier la tâche comme étant en retard.
- Le retard peut être identifié sans perdre l'information sur l'état d'avancement de la tâche.
- Les transitions applicables peuvent tenir compte de la nature de la tâche.
- Une tâche soumise à validation technique ne peut pas être clôturée sur une simple déclaration humaine.
Traçabilité métier : DMB-64.
FR-TASK-009 — Justificatifs obligatoires de réalisation
Statut : VALIDÉE
Exigence : Le système doit exiger, lors de la clôture d’une tâche, un justificatif adapté à sa nature, conformément aux règles définies par l’administration centrale.

Le justificatif attendu dépend de la catégorie de tâche. Il peut notamment s’agir :
- Nettoyage : résultats des détecteurs ou contrôles techniques requis.
- Maintenance : rapport d’intervention.
- Inspection technique : résultats des contrôles effectués.
- Vérification visuelle : compte rendu de vérification.
- Tâche administrative : confirmation ou document justificatif approprié.
Une tâche pour laquelle une preuve ou une validation technique est exigée ne peut pas être clôturée sur la seule déclaration humaine « terminée ».

Le justificatif doit être rattaché à la tâche concernée et conservé avec son historique.

Critères de vérification :
- Les justificatifs exigés sont définis selon la nature des tâches par l’administration centrale.
- Le système identifie le justificatif requis pour chaque tâche concernée.
- La clôture est refusée lorsque le justificatif obligatoire est absent.
- Les résultats techniques requis ne peuvent pas être remplacés par une déclaration humaine.
- Le justificatif est associé à la tâche et reste consultable dans son historique.
Traçabilité métier : DMB-65.
FR-TASK-010 — Détection des retards et tâches non réalisées
Statut : VALIDÉE
Exigence : Le système doit détecter automatiquement les tâches dont l’échéance de réalisation est dépassée.

Lorsqu’une tâche dépasse son échéance sans être terminée :
- elle doit être identifiée comme étant en retard ;
- le chef de station doit recevoir une alerte ;
- les tâches obligatoires non réalisées doivent être signalées à l’administration centrale.
Le système doit également permettre d'identifier les tâches bloquées et de consulter le motif de blocage enregistré.

La détection doit tenir compte de l’état réel de la tâche, sans considérer automatiquement qu’une tâche en retard est abandonnée ou annulée.

Critères de vérification :
- Le dépassement d’une échéance est détecté automatiquement.
- Le chef de station reçoit une alerte concernant les tâches en retard.
- Les tâches obligatoires non réalisées sont signalées à l’administration centrale.
- Les tâches en retard et bloquées sont clairement identifiables.
- Le motif de blocage est consultable.
- Une tâche en retard conserve son état d’avancement réel.
Traçabilité métier : DMB-64 ; DMB-66.
FR-TASK-011 — Réattribution des tâches
Statut : VALIDÉE
Exigence : Le système doit permettre au chef de station de réattribuer une tâche non réalisée à un autre membre du personnel disposant des habilitations nécessaires.

Chaque réattribution doit être enregistrée dans l’historique de la tâche, avec les informations suivantes :
- identification du membre du personnel initialement affecté ;
- identification du nouveau membre affecté ;
- date et heure de la réattribution ;
- identité de l'auteur de la réattribution ;
- motif de la réattribution, lorsqu'il est applicable.
L'historique doit conserver l'ensemble des attributions successives, sans effacer ni remplacer les affectations précédentes.

Critères de vérification :
- Le chef de station peut réattribuer une tâche non réalisée.
- La réattribution concerne un autre membre du personnel habilité.
- L'attribution initiale reste conservée.
- Chaque réattribution est historisée avec les identités et l'horodatage requis.
- Les motifs éventuels sont conservés.
- L'historique complet des affectations successives reste consultable.
Traçabilité métier : DMB-66 ; DMB-67.
FR-TASK-012 — Contrôle des habilitations à l’attribution
Statut : VALIDÉE
Exigence : Le système doit vérifier automatiquement, avant toute attribution ou réattribution d’une tâche, que le membre du personnel concerné possède les habilitations requises pour effectuer cette tâche.

Les habilitations requises pour chaque tâche sont définies et administrées par l’administration centrale.

Le contrôle doit notamment tenir compte :
- de la compatibilité entre les habilitations détenues par l’employé et celles exigées par la tâche ;
- de la validité des habilitations à la date de l’attribution ;
- de leur éventuelle expiration ;
- de leur éventuelle révocation.
Toute attribution ou réattribution incompatible doit être refusée.

Critères de vérification :
- Les habilitations requises pour chaque tâche sont définies centralement.
- Le système vérifie automatiquement la compatibilité des habilitations avant l’attribution.
- Une attribution incompatible est refusée.
- Une habilitation expirée ou révoquée ne permet pas l’attribution d’une tâche qui l’exige.
- Le contrôle s'applique également aux réattributions.
- Une tâche ne peut pas être attribuée à un employé dont la situation administrative interdit toute nouvelle attribution.
- Les habilitations et leur historique restent consultables.
Traçabilité métier : DMB-67 ; DMB-80.
FR-TASK-013 — Priorisation des tâches
Statut : VALIDÉE
Exigence : Le système doit permettre de définir et de gérer quatre niveaux de priorité pour les tâches opérationnelles :
- Critique
- Haute
- Normale
- Basse
Les priorités des tâches obligatoires peuvent être définies par l’administration centrale.

Le chef de station peut ajuster les priorités des tâches relevant de son périmètre, dans les limites autorisées par l’administration centrale.

Les tâches de priorité critique et haute doivent déclencher des alertes immédiates aux responsables concernés.

Toute modification de priorité doit être enregistrée dans l’historique de la tâche, avec l'identité de son auteur, la date, l'heure et la valeur précédente et nouvelle.

Un opérateur ne peut pas rétrograder librement une tâche de priorité critique.

Critères de vérification :
- Les quatre niveaux de priorité sont pris en charge.
- Les priorités centrales des tâches obligatoires sont appliquées.
- Le chef de station peut ajuster les priorités locales dans les limites autorisées.
- Les tâches critiques et hautes déclenchent les alertes prévues.
- Un opérateur ne peut pas rétrograder librement une tâche critique.
- Toute modification de priorité est historisée et horodatée.
Traçabilité métier : DMB-68.
7.9 Personnel, présence et gestion des habilitations
FR-HR-001 — Suivi du temps de présence
Statut : VALIDÉE
Exigence : Le système doit assurer le suivi effectif du temps de présence du personnel, notamment :
- L'enregistrement des prises et fins de service.
- La conservation des horaires réellement effectués, distinctement des horaires planifiés.
- Le suivi des retards et des départs anticipés.
- L'enregistrement des absences.
- Le suivi des changements et remplacements d'équipes.
- La conservation d'un historique individuel des présences et des affectations correspondantes.
Le chef de station doit pouvoir consulter la situation des présences de son équipe. L'administration centrale doit disposer d'une vision consolidée des présences à l'échelle du réseau.

Les informations doivent être conservées de manière à préserver l'historique des situations antérieures, même après un changement d'équipe ou d'affectation.

Cette fonctionnalité constitue un système de suivi opérationnel des présences et ne doit pas être assimilée à un système complet de gestion de la paie.

Critère de vérification :
- Le chef de station consulte les présences réelles de son équipe.
- L'administration centrale consulte les données consolidées des différentes stations.
- Les changements d'équipe et remplacements restent consultables dans l'historique individuel.
- Les horaires planifiés et réellement effectués peuvent être distingués.
Traçabilité métier : DMB-69
FR-HR-002 — Pointage par badge et code personnel
Statut : VALIDÉE
Exigence : Le système doit permettre aux employés d'effectuer leurs opérations de prise et de fin de service au moyen d'un badge personnel associé à un code personnel confidentiel.

Chaque opération de pointage doit permettre :
- D'identifier l'employé concerné.
- De vérifier l'association entre le badge et le code personnel.
- D'enregistrer la nature de l'opération (prise ou fin de service).
- D'enregistrer la date et l'heure effectives du pointage.
- D'associer l'événement à la station concernée.
- De conserver une trace exploitable de l'opération.
Le dispositif doit empêcher qu'un badge seul permette de valider un pointage.

Les événements doivent pouvoir être enregistrés localement lorsque la communication avec le système central est indisponible, puis synchronisés lors du rétablissement de la connexion.

Le mécanisme doit respecter les règles de confidentialité du code personnel et les procédures de protection contre les tentatives incorrectes.

Critère de vérification :
- Un employé peut pointer avec son badge et son code personnel.
- Un badge présenté sans code personnel valide ne permet pas de pointer.
- Chaque opération produit un événement horodaté et rattaché à l'employé et à la station.
- Les événements enregistrés hors connexion sont conservés puis synchronisés.
- Les opérations restent consultables dans l'historique individuel.
Traçabilité métier : DMB-70, DMB-86 et DMB-87.$
FR-HR-003 — Gestion des anomalies de pointage
Statut : VALIDÉE
Exigence : Le système doit détecter, signaler et permettre le traitement des anomalies affectant les opérations de pointage des employés.

Les anomalies prises en charge comprennent notamment :
- Une prise de service sans fin de service correspondante.
- Une fin de service sans prise de service préalable.
- Plusieurs prises de service successives sans clôture intermédiaire.
- Plusieurs fins de service incohérentes.
- Un pointage effectué en dehors des horaires planifiés.
- Un pointage manquant.
- Des incohérences entre les événements de pointage enregistrés.
- Des corrections ou interventions manuelles répétées.
Chaque anomalie doit être enregistrée et portée à la connaissance du chef de station concerné.

Le chef de station doit pouvoir examiner l'anomalie, recueillir les explications nécessaires et effectuer son traitement selon ses responsabilités et les habilitations qui lui sont attribuées.

Le système doit autoriser exceptionnellement la régularisation manuelle d'un pointage lorsque les circonstances le justifient.

Toute régularisation ou correction manuelle doit obligatoirement conserver :
- L'identité de l'employé concerné.
- Le motif de l'intervention.
- L'identité de la personne ayant effectué l'intervention.
- La date et l'heure de l'intervention.
- La nature de la modification.
- Les informations initiales et les informations corrigées.
Les événements initiaux ne doivent pas être effacés ou remplacés sans conservation de leur historique.

Une anomalie technique, une absence de communication ou un défaut de synchronisation ne doit pas être automatiquement interprété comme une absence réelle de l'employé.
3. Critères de vérification
- Une anomalie de pointage est automatiquement détectée ou signalée.
- Le chef de station peut consulter les anomalies concernant son équipe.
- Le traitement de chaque anomalie est traçable.
- Une régularisation manuelle exige un motif obligatoire.
- Les interventions manuelles sont identifiables dans le journal d'audit.
- L'historique initial reste consultable après correction.
- Une anomalie non résolue reste identifiable comme telle.
4. Traçabilité métier
DMB-71

Dépendances complémentaires :
- DMB-70 : pointage par badge et code personnel.
- DMB-86 : protection contre les tentatives incorrectes de pointage.
- DMB-87 : contrôles visuels aléatoires et inopinés.
FR-HR-004 — Configuration centrale des horaires
Statut : VALIDÉE
Exigence : Le système doit permettre à l'administration centrale de définir et de gérer les règles générales relatives aux horaires de travail applicables au personnel du réseau RAHTI.

Cette configuration doit notamment permettre :
- La définition des horaires de référence.
- La définition des différentes plages horaires de service.
- La configuration des heures de début et de fin de service.
- La définition des jours de travail et des jours de repos.
- La configuration des régimes de travail applicables aux différentes catégories de personnel.
- La définition des règles de tolérance relatives aux retards et aux départs anticipés.
- La définition des règles de traitement des horaires particuliers.
- La gestion des périodes d'application des configurations.
- La modification des configurations centrales avec conservation de leur historique.
Les configurations centrales doivent servir de référence pour l'établissement des plannings locaux par les responsables habilités.

Toute modification doit respecter les responsabilités respectives de l'administration centrale et des chefs de station.

Les changements de configuration ne doivent pas modifier rétroactivement les horaires planifiés ou les événements de présence déjà enregistrés.
2. Critères de vérification
- L'administration centrale peut définir et modifier les horaires de référence.
- Les configurations peuvent être adaptées aux différentes catégories de personnel.
- Les périodes d'application sont identifiables.
- Les chefs de station peuvent consulter les règles applicables à leur station.
- Les modifications centrales sont historisées.
- Les anciennes données de présence restent interprétables selon les règles applicables au moment concerné.
Traçabilité métier : DMB-72
FR-HR-005 — Suivi des pauses et de la disponibilité
Statut : VALIDÉE
Exigence : Le système doit permettre de prendre en compte et de suivre les pauses et périodes de repos du personnel selon la nature du poste et la charge réelle de travail, sans imposer un planning uniforme rigide.

Pour le personnel chargé du nettoyage, le suivi de la disponibilité doit tenir compte des besoins réels d'intervention sur les capsules. Des périodes de repos peuvent être organisées lorsqu'aucune capsule ne nécessite d'intervention. En cas de surcharge, le système doit permettre de signaler un besoin de renforcement des effectifs.

La disponibilité des techniciens de réparation et de maintenance doit être suivie en fonction des incidents à traiter et des travaux programmés. L'organisation des pauses du chef de station doit tenir compte de ses responsabilités de gestion et de la nécessité de pouvoir intervenir selon les circonstances, sans lui imposer un planning de pauses fixes comparable à celui des postes opérationnels.

L'organisation des pauses et périodes de repos doit rester compatible avec les règles légales applicables.

Critères de vérification :
- Le système permet de suivre les pauses et périodes de repos en tenant compte de la nature du poste et de la charge réelle de travail.
- Aucun planning uniforme rigide de pauses n'est imposé à l'ensemble du personnel.
- Pour le personnel de nettoyage, la disponibilité tient compte des besoins réels de nettoyage des capsules.
- Un besoin de renforcement des effectifs peut être signalé en cas de surcharge.
- La disponibilité des techniciens tient compte des incidents et des travaux programmés.
- L'organisation du chef de station tient compte de ses responsabilités et de ses interventions éventuelles.
- Les règles légales applicables aux temps de repos restent prises en compte.
Traçabilité métier : DMB-73.
FR-HR-006 — Détection et autorisation des heures supplémentaires
Statut : VALIDÉE
Exigence : Le système doit permettre de détecter les heures de travail effectuées au-delà des horaires planifiés et de gérer leur autorisation.

Il doit notamment permettre :
- La détection des dépassements des horaires de service prévus.
- L'identification des employés concernés et des durées supplémentaires effectuées.
- La distinction entre heures supplémentaires détectées et heures supplémentaires autorisées.
- L'enregistrement des autorisations accordées par le chef de station.
- La conservation de l'historique des heures supplémentaires et de leurs autorisations.
Les heures supplémentaires détectées ne doivent pas être automatiquement considérées comme autorisées.

Le système doit permettre à l'administration centrale de consulter les données consolidées à l'échelle du réseau.

Cette fonctionnalité concerne le suivi opérationnel des heures supplémentaires et ne constitue pas un mécanisme de calcul de rémunération.
Critères de vérification
- Les dépassements des horaires planifiés sont détectés.
- Les employés et les durées concernés sont identifiés.
- Les heures détectées et autorisées sont distinguées.
- Les autorisations sont historisées.
- Le chef de station peut consulter et gérer les heures supplémentaires de son équipe.
- L'administration centrale dispose d'une vue consolidée.
Traçabilité métier : DMB-74
FR-HR-007 — Enregistrement et autorisation des absences
Statut : VALIDÉE
Exigence : Le système doit permettre au chef de station d'enregistrer, d'examiner et de traiter les absences du personnel placé sous sa responsabilité.

Il doit notamment permettre :
- L'enregistrement des demandes d'absence.
- L'enregistrement des absences imprévues.
- L'autorisation ou le refus des demandes.
- La modification ou la prolongation des périodes d'absence.
- La conservation des motifs déclarés, lorsque nécessaire.
- L'historisation des décisions et des opérations effectuées.
Toute absence enregistrée doit être prise en compte dans le suivi des effectifs et la disponibilité opérationnelle de la station.

L'administration centrale doit pouvoir consulter les absences et les décisions correspondantes à l'échelle du réseau.
Critères de vérification
- Le chef de station peut enregistrer et traiter les demandes d'absence.
- Les absences autorisées, refusées et en attente sont distinguées.
- Les absences imprévues peuvent être enregistrées.
- Les décisions et modifications sont historisées.
- Les absences sont prises en compte dans la disponibilité des employés.
- L'administration centrale dispose d'une vue consolidée.
Traçabilité métier : DMB-75
FR-HR-008 — Organisation des remplacements
Statut : VALIDÉE
Exigence : Le système doit permettre au chef de station d'organiser les remplacements des employés absents ou temporairement indisponibles afin d'assurer la continuité des opérations de la station.

Il doit notamment permettre :
- L'identification des besoins de remplacement.
- La sélection d'un employé disponible et disposant des habilitations nécessaires.
- L'affectation temporaire d'un remplaçant.
- La définition de la période de remplacement.
- Le suivi des remplacements en cours et terminés.
- La conservation de l'historique des remplacements.
Tout remplacement doit respecter les fonctions et habilitations de l'employé concerné.

Les remplacements doivent être pris en compte dans l'organisation des équipes et dans l'attribution des tâches opérationnelles.

L'administration centrale doit pouvoir consulter les remplacements effectués à l'échelle du réseau.
Critères de vérification
- Le chef de station peut organiser les remplacements de son équipe.
- Le système vérifie la disponibilité et les habilitations du remplaçant.
- Les périodes de remplacement sont enregistrées.
- Les remplacements en cours et terminés sont consultables.
- L'historique des affectations temporaires est conservé.
- L'administration centrale dispose d'une vue consolidée.
Traçabilité métier : DMB-76
FR-HR-009 — Affectations administratives centralisées
Statut : VALIDÉE
Exigence : Le système doit permettre au chef de station de soumettre à l'administration centrale des propositions d'affectation, de mutation ou des demandes de renfort concernant le personnel.

L'administration centrale est seule habilitée à examiner et à décider de ces demandes, à déterminer leur date d'effet et à effectuer la mise à jour administrative correspondante.

Le système doit notamment :
- Permettre au chef de station de soumettre et consulter ses propositions.
- Permettre à l'administration centrale d'examiner et de traiter les demandes.
- Enregistrer les décisions prises et leurs dates d'effet.
- Mettre à jour les affectations administratives après décision centrale.
- Conserver l'historique des propositions et des décisions.
Aucune modification administrative d'affectation ne doit pouvoir être effectuée directement par un chef de station.
3. Critères de vérification
- Le chef de station peut soumettre une proposition d'affectation, de mutation ou de renfort.
- L'administration centrale peut accepter ou refuser une proposition.
- Seule l'administration centrale peut modifier administrativement une affectation.
- Toute décision et toute modification sont historisées.
- La date d'effet de chaque décision est conservée.
- Une tentative de modification administrative directe par un chef de station est refusée.
Traçabilité métier : DMB-77.
FR-HR-010 — Dossier administratif centralisé
Statut : VALIDÉE
Exigence : Le système doit conserver un dossier administratif centralisé pour chaque employé, regroupant les informations nécessaires à sa gestion et au suivi de son activité au sein du réseau RAHTI.

Ce dossier doit notamment comprendre :
- L'identifiant interne de l'employé.
- Ses informations d'identité.
- Son affectation administrative.
- Sa fonction et ses responsabilités.
- Ses habilitations.
- Son historique de pointage.
- Ses horaires de travail.
- Ses absences et congés.
- Ses tâches opérationnelles.
- Ses interventions.
- Sa situation administrative.
L'administration centrale doit disposer des droits nécessaires pour administrer et mettre à jour les données administratives des dossiers individuels.

Le chef de station doit pouvoir consulter les informations nécessaires à la gestion de son équipe, sans pouvoir modifier les données administratives relevant de l'administration centrale.

Les modifications apportées aux dossiers doivent être historisées et traçables.
Critères de vérification
- Chaque employé dispose d'un dossier administratif individuel.
- L'administration centrale peut administrer les dossiers.
- Le chef de station accède uniquement aux informations nécessaires à ses responsabilités.
- Le chef de station ne peut pas modifier les données administratives centrales.
- Les modifications et leur historique sont conservés.
Traçabilité métier : DMB-78.
FR-HR-011 — Suspension ou départ d’un employé
Statut : VALIDÉE
Exigence : Le système doit permettre à l'administration centrale d'enregistrer et de gérer la suspension temporaire ou le départ définitif d'un employé.

Cette gestion doit notamment permettre :
- L'enregistrement de la suspension ou du départ.
- La définition de la date d'effet.
- La désactivation des accès et des moyens d'identification à la date d'effet.
- La clôture des affectations administratives concernées.
- La réattribution des tâches opérationnelles en cours, selon la situation.
- La conservation de l'historique administratif de l'employé.
Le chef de station peut signaler une situation ou proposer une suspension ou un départ, mais ne dispose pas du pouvoir de prononcer ces décisions.

Seule l'administration centrale est habilitée à prendre et enregistrer la décision définitive.
Critères de vérification
- L'administration centrale peut enregistrer une suspension temporaire ou un départ définitif.
- Les accès et moyens d'identification sont désactivés à la date d'effet.
- Les affectations concernées sont clôturées.
- Les tâches en cours sont réattribuées selon les besoins opérationnels.
- Le chef de station ne peut pas prononcer directement une suspension ou un départ.
- L'historique administratif est conservé.
Traçabilité métier : DMB-79.
FR-HR-012 — Gestion des habilitations et de leurs échéances
Statut : VALIDÉE
Exigence : Le système doit permettre d’enregistrer et de suivre les habilitations des employés, leur attribution, leur période de validité, leurs renouvellements et leurs révocations.

Il doit déclencher des alertes préventives avant l’expiration des habilitations.

L’administration centrale est responsable des décisions de renouvellement et de révocation.

Toute habilitation expirée doit empêcher l’attribution d’une tâche nécessitant cette habilitation.

Critères de vérification :
- Les habilitations et leurs périodes de validité sont enregistrées.
- Les renouvellements et révocations sont historisés.
- Des alertes sont déclenchées avant expiration.
- Une habilitation expirée bloque l’attribution des tâches qui l’exigent.
- Seule l’administration centrale peut décider du renouvellement ou de la révocation.
Traçabilité métier : DMB-67 ; DMB-80
FR-HR-013 — Suivi des formations et qualifications
Statut : VALIDÉE
Exigence : Le système doit permettre de suivre les formations réalisées par chaque employé, les compétences et habilitations associées, ainsi que les justificatifs correspondants.

Il doit également identifier les formations obligatoires non réalisées et suivre les échéances de renouvellement des formations et qualifications.

L’administration centrale définit les formations obligatoires et les règles de qualification. Le chef de station peut consulter les besoins de formation de son équipe et proposer des formations, sans modifier les règles centrales.

Critères de vérification :
- Les formations réalisées et leurs justificatifs sont enregistrés par employé.
- Les compétences et habilitations associées sont suivies.
- Les formations obligatoires non réalisées sont identifiées.
- Les échéances de renouvellement sont suivies.
- L’administration centrale définit les règles ; le chef de station consulte les besoins et peut proposer des formations.
Traçabilité métier : DMB-81
FR-HR-014 — Planification des sessions de formation
Statut : VALIDÉE
Exigence : Le système doit gérer les sessions de formation de la planification à l’enregistrement des résultats, avec intitulé, objectifs, organisme, participants, dates, horaires, lieu, présences, résultats et justificatifs.
Critère de vérification : La session conserve toutes les informations prévues ; les rôles de planification centrale, proposition locale et suivi sont distincts et tracés.
Traçabilité métier : DMB-82
FR-HR-015 — Gestion du stock local de badges
Statut : VALIDÉE
Exigence : Le système doit permettre de gérer le stock local de badges de remplacement de chaque station. Chaque badge doit disposer d'un identifiant unique et être enregistré dans le stock de la station concernée.

Le système doit suivre les entrées, les sorties, les attributions et le niveau de stock des badges, ainsi que les besoins de réapprovisionnement. Le chef de station peut remettre un badge provenant du stock local à un employé dans le cadre de la procédure de remplacement et transmettre l'identifiant du badge à l'administration centrale.

Tout badge de remplacement doit rester inactif tant qu'il n'a pas été associé à l'employé concerné et activé par l'administration centrale. Le chef de station ne peut ni associer ni activer lui-même un badge.

Les mouvements de stock et les opérations relatives aux badges doivent être historisés et traçables.

Critères de vérification :
- Chaque station dispose d'un stock local identifiable de badges de remplacement.
- Chaque badge possède un identifiant unique et est rattaché au stock de sa station.
- Les entrées, sorties, attributions et niveaux de stock sont suivis.
- Le système permet d'identifier les besoins de réapprovisionnement.
- Le chef de station peut remettre un badge du stock local et transmettre son identifiant à l'administration centrale.
- Un badge de remplacement reste inactif jusqu'à son association à l'employé et son activation par l'administration centrale.
- Le chef de station ne peut pas effectuer l'association ni l'activation centralisée.
- Les mouvements et opérations sont historisés et traçables.
Traçabilité métier : DMB-83.
FR-HR-016 — Perte, révocation et remplacement d’un badge
Statut : VALIDÉE
Exigence : Le système doit permettre de signaler la perte ou la compromission d’un badge, d’enregistrer sa révocation sans délai conformément à la procédure définie par l’administration centrale et de préparer un badge de remplacement provenant du stock local.

L’ancien badge doit être rendu inutilisable. Le badge de remplacement ne peut devenir actif qu’après son association à l’employé et son activation par l’administration centrale.

En cas de déconnexion, l’activation du nouveau badge reste en attente. Toute exception éventuelle doit respecter DMB-71, avec enregistrement du motif et traçabilité de l'opération.

Critères de vérification :
- La perte ou la compromission d’un badge peut être signalée et enregistrée.
- L’ancien badge est révoqué et ne permet plus le pointage.
- Un badge de remplacement peut être préparé à partir du stock local.
- Le nouveau badge reste inactif jusqu’à son association et son activation centralisées.
- En cas de déconnexion, l’activation reste en attente.
- Toute exception respecte DMB-71 et fait l’objet d’une justification et d’une traçabilité.
Traçabilité métier : DMB-71 ; DMB-83
FR-HR-017 — Unicité et confidentialité du code personnel
Statut : VALIDÉE
Exigence : Le système doit garantir l’unicité du code personnel à l’échelle de l’ensemble du réseau RAHTI.

En cas de collision avec un code déjà attribué, le système doit refuser le nouveau code et demander à l’employé d’en choisir un autre, sans révéler l’identité du titulaire du code existant.

Le code personnel doit rester confidentiel et ne jamais être affiché en clair ni rendu consultable par les responsables.

Critères de vérification :
- L’unicité du code est contrôlée à l’échelle de RAHTI.
- Un code déjà attribué est refusé.
- Le refus ne révèle aucune information sur le titulaire du code existant.
- Aucun responsable ne peut consulter le code personnel en clair.
Traçabilité métier : DMB-84
FR-HR-018 — Récupération et réinitialisation du code
Statut : VALIDÉE
Exigence : Le système doit permettre la récupération ou la réinitialisation d’un code personnel uniquement après vérification concluante de l’identité de l’employé, conformément à la procédure définie.

Après validation de la demande, l’employé doit définir un nouveau code respectant les règles d’unicité à l’échelle de RAHTI.

L’ancien code ne doit jamais être révélé, y compris aux responsables.

Le système doit appliquer les limites de demandes définies par la configuration centrale et assurer la traçabilité de chaque opération.

Critères de vérification :
- Aucune récupération ou réinitialisation n’est autorisée sans vérification concluante de l’employé.
- L’ancien code n’est jamais affiché ni communiqué.
- Le nouveau code respecte la règle d’unicité.
- La demande, la vérification, la décision et la réinitialisation sont tracées.
- Les limites de demandes configurées par l’administration centrale sont appliquées.
Traçabilité métier : DMB-84 ; DMB-85
FR-HR-019 — Blocage temporaire du pointage après tentatives incorrectes
Statut : VALIDÉE
Exigence : Le système doit comptabiliser les tentatives incorrectes de saisie du code personnel de pointage.

Lorsque le nombre maximal de tentatives incorrectes, défini par l’administration centrale, est atteint, le système doit bloquer temporairement la fonction de pointage et déclencher une alerte au chef de station.

Le déblocage doit suivre une procédure contrôlée et tracée.

Le blocage concerne exclusivement la fonction de pointage et ne doit pas entraîner automatiquement la suspension du compte professionnel de l’employé.

Critères de vérification :
- Les tentatives incorrectes sont comptabilisées.
- Le seuil configuré par l’administration centrale déclenche le blocage temporaire.
- Une alerte est envoyée au chef de station.
- Le compte professionnel reste actif, sauf décision distincte.
- Le blocage, l’alerte et chaque étape du déblocage sont historisés.
- Le seuil et les modalités de déblocage sont configurables par l’administration centrale.
Traçabilité métier : DMB-86
FR-HR-020 — Contrôles visuels aléatoires de présence
Statut : VALIDÉE
Exigence : Le système doit permettre à l’administration centrale de déclencher des demandes aléatoires et inopinées de communication visuelle en direct avec les employés enregistrés comme présents.

La fréquence de ces contrôles doit être configurable par l’administration centrale. Chaque contrôle doit disposer d’un identifiant unique et d’un horodatage.

Les résultats doivent distinguer un contrôle réussi, une anomalie constatée, une absence de réponse et un problème technique.

Une absence de réponse ou une erreur technique ne doit pas entraîner automatiquement une conclusion d’absence ou une sanction à l’encontre de l’employé.

Critères de vérification :
- Seule l’administration centrale peut déclencher ces contrôles.
- Les contrôles concernent les employés enregistrés comme présents.
- Leur fréquence est configurable centralement.
- Chaque contrôle possède un identifiant et un horodatage.
- Les quatre catégories de résultats sont distinguées.
- Une absence de réponse ou un problème technique ne constitue pas automatiquement une preuve d’absence ou un motif de sanction.
Traçabilité métier : DMB-87
FR-HR-021 — Limites et conformité du contrôle visuel
Statut : VALIDÉE
Exigence : Le système ne doit pas mettre en place de vidéosurveillance continue, de reconnaissance faciale automatisée ni d’enregistrement systématique des communications dans le cadre des contrôles visuels aléatoires de présence.

La conception et le déploiement de cette fonctionnalité doivent être conditionnés à la vérification préalable du cadre juridique applicable, à l’information des employés et à l’accomplissement des formalités requises.

Critères de vérification :
- Aucune vidéosurveillance continue n’est mise en place pour ces contrôles.
- Aucune reconnaissance faciale automatisée n’est utilisée.
- Aucune communication n’est enregistrée systématiquement.
- Le cadre juridique applicable est vérifié avant activation.
- Les employés sont informés et les formalités requises sont accomplies avant le déploiement.
Traçabilité métier : DMB-87
8. Matrice de traçabilité DMB → exigences fonctionnelles

La matrice suivante présente les correspondances entre les décisions métier validées et les exigences fonctionnelles proposées.

Une même exigence fonctionnelle peut être associée à plusieurs décisions métier. Elle peut donc apparaître dans plusieurs lignes de la matrice lorsque son contenu couvre plusieurs décisions.

La matrice doit être actualisée à chaque modification des exigences fonctionnelles afin de maintenir la correspondance entre les décisions métier et leur traduction fonctionnelle.

| Décision métier | Exigences fonctionnelles proposées |
|---|---|
| DMB-01 à DMB-04 | FR-CLI-001 à FR-CLI-004 ; FR-RES-005 |
| DMB-05 à DMB-06 | FR-CLI-005 à FR-CLI-006 ; FR-CLI-012 ; FR-FIN-009 ; FR-FIN-011 ; FR-ACC-001 ; FR-RES-004 ; FR-RES-006 |
| DMB-07 à DMB-08 | FR-CLI-006 ; FR-CLI-008 à FR-CLI-009 ; FR-CLI-011 ; FR-FIN-013 |
| DMB-09 à DMB-10 | FR-CLI-007 ; FR-OPS-007 à FR-OPS-008 |
| DMB-11 à DMB-12 | FR-OPS-009 à FR-OPS-012 |
| DMB-13 à DMB-16 | FR-CLI-009 à FR-CLI-010 ; FR-FIN-001 à FR-FIN-005 |
| DMB-17 à DMB-18 | FR-FIN-006 à FR-FIN-008 |
| DMB-19 à DMB-20 | FR-CLI-011 ; FR-FIN-012 à FR-FIN-013 |
| DMB-21 à DMB-24 | FR-FIN-009 à FR-FIN-011 ; FR-FIN-014 à FR-FIN-016 |
| DMB-25 à DMB-29 | FR-CLI-012 ; FR-FIN-007 ; FR-ACC-001 à FR-ACC-007 |
| DMB-30 à DMB-34 | FR-OPS-001 à FR-OPS-006 |
| DMB-35 à DMB-40 | FR-FIN-001 ; FR-FIN-016 ; FR-GOV-001 à FR-GOV-006 |
| DMB-41 à DMB-42 | FR-GOV-007 à FR-GOV-008 ; FR-ACC-005 |
| DMB-43 à DMB-49 | FR-RES-001 à FR-RES-008 |
| DMB-50 à DMB-51 | FR-RES-009 à FR-RES-010 |
| DMB-52 à DMB-57 | FR-RES-010 ; FR-SAF-001 à FR-SAF-006 |
| DMB-58 à DMB-61 | FR-TASK-001 à FR-TASK-005 |
| DMB-62 à DMB-68 | FR-GOV-002 ; FR-HR-012 ; FR-TASK-006 à FR-TASK-013 |
| DMB-69 à DMB-76 | FR-HR-001 à FR-HR-008 ; FR-HR-016 |
| DMB-77 à DMB-82 | FR-GOV-002 ; FR-HR-009 à FR-HR-014 |
| DMB-83 à DMB-87 | FR-HR-002 ; FR-HR-015 à FR-HR-021 |

La correspondance de FR-HR-002 avec DMB-86 et DMB-87 est conservée conformément à sa traçabilité actuelle. FR-HR-003 conserve sa traçabilité directe avec DMB-71 et ses dépendances complémentaires avec DMB-70, DMB-86 et DMB-87.

La correspondance de FR-RES-010 avec DMB-56 est également prise en compte dans la matrice, en plus de sa relation avec DMB-51.

Les décisions DMB-01 à DMB-04 conservent dans le document métier leur réserve de traçabilité concernant leur formulation source détaillée. Cette réserve n'est pas supprimée par la présente matrice.

Cette matrice ne remplace pas l'examen du contenu des exigences ni la vérification individuelle de leurs critères de vérification.

9. Parcours opérationnels de référence à détailler

Les parcours ci-dessous regroupent les exigences fonctionnelles qui devront être examinées sous forme de séquences fonctionnelles détaillées et de scénarios nominaux et alternatifs.

Ils constituent des regroupements fonctionnels de référence. Ils ne constituent pas encore des diagrammes de flux validés.

| Référence | Parcours | Exigences concernées |
|---|---|---|
| WF-01 | Réservation à distance, paiement et autorisation d'accès | FR-CLI-006 à FR-CLI-010 ; FR-CLI-012 ; FR-FIN-005 à FR-FIN-011 ; FR-ACC-001 à FR-ACC-004 |
| WF-02 | Demande sur place assistée par un opérateur | FR-CLI-001 à FR-CLI-007 ; FR-FIN-006 à FR-FIN-011 ; FR-ACC-001 à FR-ACC-004 |
| WF-03 | Demande sur place autonome depuis le smartphone | FR-CLI-001 à FR-CLI-002 ; FR-CLI-007 ; FR-FIN-006 à FR-FIN-011 ; FR-ACC-001 à FR-ACC-004 ; FR-RES-004 à FR-RES-006 en mode dégradé |
| WF-04 | Perte ou récupération du moyen d'accès client | FR-ACC-005 à FR-ACC-007 |
| WF-05 | Fin de session, nettoyage et vérification | FR-CLI-012 ; FR-OPS-007 à FR-OPS-008 ; FR-OPS-012 ; FR-ACC-004 |
| WF-06 | Prolongation dans la même capsule ou transfert | FR-OPS-009 à FR-OPS-011 ; FR-FIN-005 ; FR-FIN-011 |
| WF-07 | Paiement incertain et résolution sans double paiement | FR-FIN-008 à FR-FIN-011 |
| WF-08 | Demande de remboursement et traitement d'une force majeure | FR-CLI-011 ; FR-FIN-012 à FR-FIN-013 |
| WF-09 | Déconnexion d'une station, exploitation locale et reconnexion | FR-RES-001 à FR-RES-010 |
| WF-10 | Alerte d'urgence, traitement et évacuation | FR-SAF-001 à FR-SAF-006 |
| WF-11 | Ouverture, clôture et transmission entre équipes | FR-TASK-001 à FR-TASK-005 |
| WF-12 | Création, attribution, réalisation, suivi et réattribution d'une tâche | FR-TASK-006 à FR-TASK-013 |
| WF-13 | Pointage normal, anomalie et pointage manuel exceptionnel | FR-HR-001 à FR-HR-004 ; FR-HR-016 ; FR-HR-019 |
| WF-14 | Gestion des pauses, heures supplémentaires, absences et remplacements | FR-HR-005 à FR-HR-008 |
| WF-15 | Administration du personnel, habilitations et formations | FR-HR-009 à FR-HR-014 |
| WF-16 | Gestion du stock, perte, révocation et remplacement des badges | FR-HR-015 à FR-HR-016 |
| WF-17 | Gestion des codes personnels et protection du pointage | FR-HR-017 à FR-HR-019 |
| WF-18 | Contrôle visuel aléatoire de présence | FR-HR-001 à FR-HR-002 ; FR-HR-020 à FR-HR-021 |

Les parcours de la section 9 seront détaillés ultérieurement sans modifier les règles métier déjà validées.

10. Dépendances, règles de contrôle et interactions majeures

Les relations suivantes doivent être respectées lors de la conception détaillée et de la réalisation du système RAHTI.

1. **Réservation → paiement → autorisation → session :** ces étapes demeurent distinctes. Seul un paiement intégral confirmé permet la délivrance de l'autorisation d'accès.

2. **Disponibilité technique → disponibilité commerciale :** l'état technique d'une capsule constitue une entrée de la décision de disponibilité commerciale, sans s'y substituer.

3. **Fin de session → nettoyage et vérification → disponibilité :** la fin d'une réservation ou son expiration théorique ne vaut pas libération physique de la capsule ni retour automatique à la disponibilité commerciale.

4. **Prolongation → disponibilité → paiement → confirmation :** aucune prolongation tacite ou non payée ne doit être créée. Un transfert vers une autre capsule nécessite l'accord du client et les contrôles associés.

5. **Incident → indisponibilité → intervention et vérification → remise en service :** le signalement ou la clôture administrative d'une intervention ne vaut pas autorisation automatique de remise en service.

6. **Coupure centrale → fonctionnement dégradé local → synchronisation et réconciliation :** la station peut exécuter localement les opérations autorisées selon les règles préconfigurées et les moyens effectivement disponibles. Elle reste exclue des nouvelles réservations à distance jusqu'à la confirmation de la synchronisation et de la réconciliation.

7. **Paiement local en fonctionnement dégradé → confirmation effective → autorisation :** une opération de paiement dont le résultat demeure incertain reste en attente. Aucune autorisation d'accès ne peut être délivrée tant que le paiement intégral n'est pas effectivement confirmé.

8. **Perte de communication entre borne et capsule → suspension des nouvelles affectations :** la capsule concernée ne reçoit plus de nouvelles affectations. Les autres capsules ne deviennent pas automatiquement indisponibles. La reprise des affectations nécessite le rétablissement de la communication et la vérification du bon fonctionnement.

9. **Perte de communication avec le dispositif de contrôle d'accès → suspension des nouvelles autorisations :** la possibilité de sortie d'un occupant doit rester préservée indépendamment du dispositif normal de contrôle d'accès. Le retour après une sortie temporaire est suspendu lorsque l'autorisation ne peut pas être vérifiée. La remise en service nécessite une vérification préalable du dispositif.

10. **Urgence → protection des personnes :** le déclenchement, le suivi et l'escalade informatiques ne doivent jamais retarder les secours ni conditionner la possibilité physique de sortie d'une capsule.

11. **Tâches → habilitations → justificatifs :** l'attribution d'une tâche doit vérifier les habilitations nécessaires. Sa clôture doit comporter les justificatifs requis par sa nature, notamment lorsqu'une validation technique est obligatoire.

12. **Pointage → identité professionnelle → journalisation :** les moyens de pointage et leurs exceptions sont liés à l'employé et à l'auteur de chaque action. Toute intervention manuelle doit être justifiée et tracée. Le blocage temporaire décidé selon DMB-86 concerne exclusivement la fonction de pointage et ne suspend pas automatiquement le compte professionnel.

13. **Contrôle visuel DMB-87 → conformité préalable :** aucune mise en production du dispositif de contrôle visuel ne doit intervenir avant vérification du cadre légal, information des employés et accomplissement des formalités requises.

11. Points restant à spécifier sans réouverture des décisions métier

Les sujets suivants restent volontairement ouverts parce que les décisions métier validées ne fixent pas encore tous les paramètres ou mécanismes détaillés.

Leur absence de spécification ne remet pas en cause les principes métier déjà acceptés.

11.1 Réservation et règles commerciales

- Définition détaillée des cas de force majeure, des justificatifs et des modalités de reconnaissance (DMB-07 et DMB-19).
- Durée d'immobilisation d'un créneau non payé et règles précises d'expiration (DMB-08).
- Durées minimales et maximales, unités de prolongation et formules tarifaires concrètes (DMB-11 à DMB-16).
- Modalités de report et conditions de traitement d'une prolongation en cas de force majeure.

11.2 Paiements et remboursements

- Prestataires, interfaces et mécanismes de confirmation des paiements électroniques.
- Caractéristiques et modalités d'intégration des équipements d'encaissement automatisé.
- Modalités de justification remises au client pour un encaissement en espèces par un opérateur.
- Traitement comptable détaillé, règles d'arrondi et formats de rapports.
- Modalités techniques permettant de vérifier le résultat réel d'un paiement lors d'une interruption de communication centrale.

11.3 Accès et données client

- Format et durée de validité de la référence d'accès temporaire à l'espace client.
- Modalités de protection et de vérification lors d'une récupération anonyme d'un moyen d'accès.
- Paramètres de sécurité des moyens d'accès et seuils de tentatives invalides.
- Durées de conservation des données opérationnelles, financières et journaux.

11.4 Connectivité et fonctionnement dégradé

- Mécanismes techniques d'application des règles préconfigurées autorisant les opérations locales.
- Caractéristiques des canaux et équipements permettant une confirmation effective et vérifiable des paiements.
- États et délais de détection de connectivité.
- Critères techniques permettant de considérer une synchronisation et une réconciliation comme achevées.
- Procédures de détection et de traitement des écarts entre les informations locales et centrales.
- Modalités de référence temporelle locale et de prévention des réutilisations en mode déconnecté.
- Comportements détaillés lorsque les interfaces locales, les communications borne-capsule ou les équipements d'accès sont défaillants.

11.5 Personnel, pointage et tâches

- Matrice détaillée des rôles, permissions, responsabilités et délégations.
- Paramètres et modalités pratiques d'organisation des pauses selon les postes et la charge de travail, dans le respect des principes de DMB-73.
- Paramètres opérationnels des horaires, catégories d'absence et règles applicables aux heures supplémentaires.
- Paramètres du code personnel, du badge, de la réinitialisation et du blocage DMB-86.
- Articulation du blocage DMB-86 avec les procédures de pointage manuel exceptionnel de DMB-71 et DMB-83, sans créer de contournement non autorisé.
- Représentation du retard dans le cycle de vie des tâches : état distinct ou indicateur associé à l'état d'avancement, conformément à DMB-64.
- Règles détaillées de preuve, délais, modèles de tâches et modalités de représentation des états opérationnels.

11.6 Sécurité et équipements

- Exigences matérielles et modalités de contrôle du déclencheur d'urgence.
- Fonctionnement physique de l'ouverture et de la sortie de secours.
- Capteurs disponibles et critères de vérification technique.
- Modalités physiques de nettoyage et de réouverture après incident ou évacuation.

Ces sujets feront l'objet de décisions ou de spécifications dédiées lorsque nécessaire.

Leur absence de la présente version ne vaut ni refus ni autorisation implicite d'une solution particulière.

12. Conclusions de la revue fonctionnelle finale

Les questions de contrôle définies pour la revue ont été examinées dans le cadre de la revue section par section et de la vérification finale. Les conclusions sont consignées ci-dessous.

1. Parcours client et rôle de la borne locale : CONFORME. Les parcours assisté et autonome sont distingués ; la borne locale demeure un équipement de traitement et de coordination, et non une interface client générale.
2. Distinction entre réservation, paiement, autorisation, session et disponibilité : CONFORME. Ces notions et leurs états restent distincts dans les exigences.
3. Confirmation des paiements et paiements incertains : CONFORME. Aucune autorisation d'accès n'est délivrée avant confirmation effective du paiement intégral.
4. Prolongations, transferts, expirations, nettoyage et remise en service : CONFORME. Les contrôles de disponibilité, l'acceptation du client, le paiement requis et les conditions de remise en disponibilité sont pris en compte.
5. Fonctionnement dégradé : CONFORME. Les sessions existantes, les demandes locales sur place et les nouvelles réservations à distance sont traitées distinctement.
6. Synchronisation et réconciliation : CONFORME. La transmission des événements locaux, la prise en compte des réservations centrales antérieures et la confirmation de réconciliation sont prévues.
7. Sécurité des personnes : CONFORME. Le déclenchement d'urgence et la possibilité physique de sortie ne dépendent pas des mécanismes numériques ou commerciaux.
8. Tâches, pointage, rôles et procédures exceptionnelles : CONFORME. Les règles d’attribution, les habilitations, les responsabilités et les procédures exceptionnelles sont prises en compte dans les exigences.
9. FR-HR-005 et DMB-73 : CORRECTION INTÉGRÉE. L'exigence traite désormais des pauses dynamiques et de la disponibilité du personnel selon la nature du poste et la charge réelle de travail.
10. FR-HR-015 et DMB-83 : CORRECTION INTÉGRÉE. L'exigence traite désormais du stock local de badges de remplacement et de l'activation réservée à l'administration centrale.
11. FR-TASK-008 et DMB-64 : CORRECTION INTÉGRÉE. Le cycle de vie, les états métier, le suivi du retard, les motifs de blocage et la traçabilité sont décrits ; la représentation du retard reste explicitement à préciser en conception.
12. Contrôles DMB-86 et DMB-87 : CONFORME. Le blocage prévu par DMB-86 reste limité à la fonction de pointage ; le déploiement des contrôles visuels DMB-87 demeure conditionné aux vérifications juridiques et formalités requises.
13. Clarté, vérifiabilité et traçabilité des exigences : CONFORME. Les exigences comportent des critères de vérification et des références métier ; les identifiants ont été contrôlés après correction du doublon FR-RES-009.

13. VALIDATION ET CLÔTURE DU DOCUMENT

13.1 Objet de la validation

La présente section formalise la clôture de la revue du document `03_FUNCTIONAL_REQUIREMENTS.md`.

Les exigences fonctionnelles ont été examinées section par section, selon une démarche de revue progressive. Chaque exigence a fait l’objet d’un examen visant à vérifier sa cohérence avec les décisions métier validées, sa clarté, sa pertinence et la possibilité de vérifier son application.

Les observations identifiées au cours de cette revue ont été traitées et les corrections nécessaires ont été intégrées au document.

13.2 Résultat de la revue

À l'issue de la revue :

- Les sections du document ont été examinées et validées individuellement.
- Les exigences fonctionnelles ont été corrigées lorsque cela était nécessaire.
- La cohérence avec le document de vision du projet et le document des exigences métier a été vérifiée.
- La traçabilité entre les exigences fonctionnelles et les décisions métier a été examinée.
- Les interactions et dépendances fonctionnelles ont été prises en compte.
- Les éléments qui relèvent encore de choix de conception, de paramètres ou de spécifications techniques ultérieures ont été distingués des décisions métier déjà validées.

Le statut de l’ensemble des exigences fonctionnelles a été mis à jour pour refléter leur validation effective.

13.3 Points restant à préciser dans les chantiers ultérieurs

La validation du présent document ne signifie pas que tous les choix de conception et tous les paramètres opérationnels sont déjà définis.

Certains éléments restent à préciser dans les documents et chantiers appropriés.

En particulier, la décision DMB-64 laisse ouverte la représentation du retard d'une tâche : état distinct ou indicateur associé à son état d'avancement. Ce choix relève de la conception détaillée du système et ne remet pas en cause la validation de l'exigence fonctionnelle correspondante.

Les autres paramètres et modalités techniques explicitement laissés à préciser dans le document restent également ouverts, sans remettre en cause les décisions fonctionnelles validées.

13.4 Portée de la validation

La validation porte sur le périmètre fonctionnel défini dans le présent document.

Elle confirme que les comportements attendus du système RAHTI ont été examinés et acceptés au niveau des exigences fonctionnelles.

Elle ne constitue pas une validation anticipée :

- de l'architecture logicielle et matérielle ;
- du modèle de données ;
- des interfaces et protocoles de communication ;
- des choix technologiques ;
- des paramètres de configuration détaillés ;
- des mécanismes techniques d'implémentation.

Ces éléments seront traités dans les chantiers de conception et de spécification correspondants, en respectant les exigences fonctionnelles validées.

13.5 Décision finale

**Statut du document : VALIDATED**

La revue du document `03_FUNCTIONAL_REQUIREMENTS.md` est officiellement clôturée.

Les exigences fonctionnelles qu'il contient constituent désormais la référence validée pour les étapes ultérieures de conception et de réalisation du système RAHTI.

Toute évolution ultérieure du périmètre fonctionnel devra être traitée comme une modification contrôlée du présent document, avec identification des exigences concernées et vérification de ses impacts sur les décisions métier et les autres documents du projet.

**Fin du document — `03_FUNCTIONAL_REQUIREMENTS.md`**