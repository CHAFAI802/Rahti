
02 — Exigences métier du projet RAHTI
Élément	Valeur
Projet	RAHTI (راحتي)
Document	02_BUSINESS_REQUIREMENTS.md
Version	1.0
Statut	VALIDATED
Date de consolidation	21/12/2026
Document de référence	00_PROJECT_VISION.md — version 1.0 VALIDATED
Document de cadrage	01_PROJECT_SCOPE.md — version 1.1 VALIDATED
Base de consolidation	Décisions métier DMB-01 à DMB-87 discutées dans les échanges RAHTI
1. Objet du document

Le présent document consolide les décisions métier prises pour le projet RAHTI. Il décrit les règles commerciales, opérationnelles, financières, organisationnelles et de sécurité qui devront être respectées par le futur système logiciel.

Il constitue la référence métier entre le document de périmètre 01_PROJECT_SCOPE.md et les futurs documents d'exigences fonctionnelles, non fonctionnelles, d'architecture et de spécifications techniques.

Ce document ne définit pas les protocoles, les technologies, les modèles de données, les interfaces matérielles ni les algorithmes détaillés. Ces éléments seront spécifiés dans les documents appropriés, en cohérence avec les décisions métier ci-dessous.
2. Statut et règles de lecture

    Les décisions DMB-01 à DMB-87 sont toutes conservées dans ce document afin de maintenir une numérotation continue et la traçabilité des arbitrages.
    Les décisions explicitement acceptées sont marquées VALIDÉE ou VALIDÉE — PRINCIPE lorsque des paramètres restent à définir.
    DMB-86 est validée explicitement le 21/12/2026 : après dépassement du nombre maximal de tentatives incorrectes, le pointage est temporairement bloqué, une alerte est envoyée au chef de station et le déblocage suit une procédure contrôlée et tracée. Le seuil et les paramètres opérationnels restent à définir.
    Les formulations de DMB-01 à DMB-04 sont une consolidation des décisions relatives aux parcours et au rôle de l'opérateur. Les orientations sont reprises du contexte confirmé, mais le libellé détaillé initial n'a pas pu être recoupé dans un procès-verbal source autonome ; cette réserve de traçabilité est conservée sans rouvrir les choix métier déjà exprimés.
    Une décision validée dans son principe n'implique pas que tous ses paramètres soient déjà déterminés. Les paramètres ouverts sont listés à la section 6.
    La revue globale de la présente version vérifie la cohérence interne du document et son alignement avec les documents de référence ; elle ne réouvre pas les décisions déjà explicitement validées.

La présente version 1.0 reprend la consolidation 0.3 après vérification globale et croisée, l'intégration de l'arbitrage explicite de DMB-86 intervenu le 21/12/2026 et l'alignement avec 01_PROJECT_SCOPE.md version 1.1 VALIDATED. Le porteur du projet a formellement validé le présent document le 21/12/2026. La réserve de traçabilité limitée à la formulation source détaillée de DMB-01 à DMB-04 est conservée explicitement ; elle ne remet pas en discussion les orientations métier consolidées.
3. Principes métier transversaux
3.1 Rôles de la plateforme, de la borne locale et des équipements

La plateforme centrale porte les règles métier globales : politiques commerciales, réservation, tarification, décision d'autorisation, gestion des employés, habilitations et supervision du réseau. La borne locale assure les fonctions de coordination et de traitement local dans le périmètre autorisé. Les contrôleurs et dispositifs des capsules exécutent les fonctions physiques et remontent les états qu'ils savent détecter.

La borne locale n'est pas une interface générale destinée au client. Le client présent sur place utilise son propre smartphone dans le parcours autonome, ou reçoit l'assistance d'un opérateur. La borne peut néanmoins générer localement le code personnel ou le QR Code nécessaires lorsqu'une demande sur place est traitée dans les conditions métier autorisées.
3.2 Séparation des responsabilités

Les pouvoirs centraux de définition des règles et les responsabilités locales d'exploitation sont distincts. Le chef de station est un employé de RAHTI, et non un employé de Naftal. Naftal est le partenaire d'implantation ; les décisions opérationnelles RAHTI décrites ici relèvent du personnel RAHTI.
3.3 Client sans compte nominatif obligatoire

Le service client est conçu pour fonctionner sans exiger l'identité civile du client, ni la création obligatoire d'un compte personnel, d'un numéro de téléphone ou d'une adresse électronique. Les réservations et droits sont gérés au moyen de références opérationnelles générées par RAHTI. Cette règle ne supprime pas les données financières ou transactionnelles nécessaires à l'exécution du service et au respect des obligations applicables.
3.4 Traçabilité

Les opérations commerciales, financières, opérationnelles, administratives et de sécurité doivent être traçables. Les historiques ne doivent pas être effacés au seul motif qu'une réservation, une intervention ou un incident est clôturé. La durée de conservation de chaque catégorie de données sera définie dans les exigences de sécurité et de conformité, conformément aux obligations applicables.
3.5 Primauté de la sécurité des personnes

La sécurité physique et la possibilité d'évacuation prévalent sur les règles commerciales, les autorisations numériques et les mécanismes habituels de contrôle d'accès.
4. Décisions métier consolidées
4.1 Parcours clients, réservation et disponibilité
DMB-01 — Parcours de demande et d'accès au service

STATUT : VALIDÉE — FORMULATION CONSOLIDÉE, RÉSERVE DE TRAÇABILITÉ

RAHTI prend en charge la réservation préalable à distance et les demandes réalisées directement dans la station. Pour une demande sur place, deux parcours sont prévus : le parcours assisté par un opérateur et le parcours autonome réalisé par le client depuis son propre smartphone. Le système doit conserver la distinction entre une réservation préalable et une demande effectuée sur place.
DMB-02 — Définition fonctionnelle du rôle de l'opérateur

STATUT : VALIDÉE — FORMULATION CONSOLIDÉE, RÉSERVE DE TRAÇABILITÉ

Le rôle d'opérateur est défini par les tâches effectivement réalisées, et non par son rattachement à une organisation ou par une affiliation institutionnelle. Son intervention relève notamment de l'assistance et de la modération du parcours client lorsque celui-ci a besoin d'aide pour effectuer les opérations.
DMB-03 — Périmètre d'intervention de l'opérateur

STATUT : VALIDÉE — FORMULATION CONSOLIDÉE, RÉSERVE DE TRAÇABILITÉ

L'opérateur peut accompagner le client dans les étapes nécessaires à sa demande et effectuer les manipulations opérationnelles prévues pour le parcours assisté, y compris des manipulations liées au paiement. Cette assistance ne transfère pas à l'opérateur la qualité de client ni la responsabilité financière du paiement. Les actions effectuées par l'opérateur doivent être rattachées à son compte et rester traçables.
DMB-04 — Consentement du client dans le parcours assisté

STATUT : VALIDÉE — FORMULATION CONSOLIDÉE, RÉSERVE DE TRAÇABILITÉ

Le parcours assisté ne doit pas retirer au client la maîtrise de sa demande. Les opérations réalisées avec l'aide de l'opérateur sont effectuées pour le compte du client et avec son accord. L'assistance ne modifie ni les conditions commerciales applicables ni l'identité du payeur. Les modalités précises de recueil et de traçabilité du consentement seront détaillées dans les exigences fonctionnelles.
DMB-05 — Responsabilité du paiement

STATUT : VALIDÉE

Le client est toujours le payeur, que sa demande soit autonome ou assistée par un opérateur. Les manipulations effectuées par un opérateur pour faciliter le paiement ne font pas de cet opérateur le payeur. RAHTI doit distinguer l'identité du client payeur de l'identité de l'employé ayant éventuellement réalisé une opération d'assistance ou d'encaissement.
DMB-06 — Distinction entre réservation et autorisation d'accès

STATUT : VALIDÉE

Une réservation peut être enregistrée avant le paiement. Toutefois, l'existence d'une réservation ne constitue pas une autorisation d'accès. Aucune autorisation d'accès ne peut être délivrée tant que le paiement intégral n'est pas effectivement confirmé. Les conditions de maintien temporaire d'un créneau en attente de paiement relèvent de la règle d'immobilisation associée à DMB-08.
DMB-07 — Force majeure et impossibilité d'utiliser la réservation

STATUT : VALIDÉE — DÉFINITION DÉTAILLÉE À FORMALISER

Une situation de force majeure doit être distinguée d'un choix personnel du client. Lorsqu'une force majeure est reconnue et empêche le client d'atteindre ou d'utiliser la capsule dans les conditions prévues, le traitement commercial spécifique prévu par RAHTI s'applique. La décision métier ultérieure DMB-19 confirme que, dans ce cas, le client peut choisir entre un report et un remboursement intégral. La définition détaillée des cas admissibles, des justificatifs et des modalités de reconnaissance reste à formaliser.
DMB-08 — Immobilisation temporaire d'un créneau

STATUT : VALIDÉE — PARAMÈTRES À DÉFINIR

Une demande de réservation non encore payée peut entraîner une immobilisation temporaire du créneau afin de laisser au client la possibilité de réaliser le paiement. Cette immobilisation ne vaut ni paiement ni autorisation d'accès. La durée de cette période, son expiration et les règles précises de libération du créneau doivent être paramétrées et spécifiées. Lorsqu'une période d'immobilisation expire sans paiement, le créneau peut être libéré et une demande ultérieure est réévaluée selon les disponibilités et les tarifs alors applicables.
DMB-09 — Gestion de la disponibilité des capsules

STATUT : VALIDÉE

RAHTI doit gérer la disponibilité commerciale des capsules à partir de leur état opérationnel, des réservations, des sessions en cours, des indisponibilités de nettoyage, des maintenances et des incidents. Une capsule techniquement opérationnelle n'est pas nécessairement commercialement disponible. La disponibilité doit être vérifiée pour la période exacte demandée avant toute réservation, prolongation ou nouvelle affectation.
DMB-10 — Nettoyage et vérification après occupation

STATUT : VALIDÉE

À la fin effective de l'occupation d'une capsule, RAHTI déclenche le processus opérationnel de nettoyage et de vérification prévu. La capsule reste indisponible commercialement tant que les étapes obligatoires ne sont pas achevées et que les résultats requis ne permettent pas son retour à l'état disponible. La clôture d'une réservation ou l'expiration théorique d'une autorisation ne doit pas être confondue avec la libération physique effective de la capsule.
DMB-11 — Prolongation et transfert vers une autre capsule

STATUT : VALIDÉE

Toute demande de prolongation commence par une vérification de disponibilité pour la période supplémentaire. Si la capsule actuelle est disponible, le client peut prolonger dans cette même capsule ; aucun nettoyage intermédiaire n'est requis et le nettoyage intervient à la fin réelle de l'occupation. Si la capsule actuelle est réservée ou indisponible, RAHTI recherche une autre capsule disponible et peut proposer un transfert/réaffectation. Si le client accepte, une procédure distincte de transfert est exécutée. La première capsule est nettoyée après sa libération effective. Les règles de paiement applicables à la prolongation ou à la nouvelle affectation doivent être respectées avant confirmation.
DMB-12 — Expiration de la durée autorisée et dépassement

STATUT : VALIDÉE

À l'expiration de la durée autorisée, en l'absence de prolongation confirmée, RAHTI déclenche automatiquement une procédure de traitement et informe les acteurs concernés. Deux situations sont distinguées :

    Capsule réservée pour la période suivante : le client sortant peut solliciter une prolongation ; RAHTI recherche une autre capsule disponible et propose un transfert si possible. Si aucune solution n'est disponible, la capsule actuelle doit être libérée.
    Capsule libre pour la période suivante : le client peut demander une prolongation dans la même capsule, après vérification de disponibilité et confirmation du paiement.

Aucune prolongation tacite ou automatique n'est accordée. En l'absence de prolongation validée, la capsule doit être libérée puis suivre le processus de nettoyage et de vérification de DMB-10. L'expiration déclenche une procédure ; elle ne vaut pas, à elle seule, prolongation ni facturation supplémentaire automatique.
4.2 Tarification, paiements et remboursements
DMB-13 — Flexibilité des formules tarifaires

STATUT : VALIDÉE — AJUSTÉE PAR DMB-16

RAHTI doit permettre à l'administrateur central de configurer plusieurs formules commerciales, sans imposer un seul modèle de calcul. Les formules peuvent notamment inclure des tarifs horaires, des forfaits de plusieurs heures ou des formules adaptées aux longues durées. Cette flexibilité concerne les formules et non une différenciation géographique entre stations, exclue par DMB-16.
DMB-14 — Stabilité du tarif d'une réservation payée

STATUT : VALIDÉE

Lorsqu'une réservation est payée, le tarif de référence applicable à cette réservation est figé. Les prolongations successives sont calculées selon cette même référence tarifaire, même si les tarifs généraux évoluent entre-temps. La règle reste applicable lorsqu'un transfert vers une autre capsule est nécessaire dans le cadre de la prolongation. Pour une réservation non payée, le prix calculé reste garanti pendant la période d'immobilisation temporaire ; après expiration et libération du créneau, une nouvelle demande est recalculée selon la tarification alors applicable.
DMB-15 — Versionnement et programmation des tarifs

STATUT : VALIDÉE

L'administrateur central peut créer une nouvelle version d'une formule tarifaire, définir sa date et son heure d'entrée en vigueur et programmer son application à une date future. Les versions antérieures sont conservées et consultables. Une formule peut être désactivée sans suppression de son historique. RAHTI doit permettre de retrouver la version tarifaire associée à chaque réservation afin de justifier les montants appliqués.
DMB-16 — Politique de tarification unifiée

STATUT : VALIDÉE

RAHTI applique une tarification unifiée à toutes les stations : à prestation et conditions identiques, le même tarif s'applique partout. Aucune station ne peut définir ou appliquer une formule tarifaire locale. Les formules sont administrées centralement. Toute nouvelle version tarifaire s'applique globalement à toutes les stations à sa date d'effet, sans modifier rétroactivement les conditions tarifaires des réservations déjà payées conformément à DMB-14.
DMB-17 — Moyens et modalités de paiement

STATUT : VALIDÉE — COMPLÉTÉE

RAHTI prend en charge les moyens de paiement suivants :

    paiement électronique par carte bancaire ;
    paiement électronique par QR Code ;
    paiement en espèces au moyen d'un équipement automatisé ;
    remise directe d'espèces à un opérateur RAHTI habilité.

Le parcours de paiement peut être autonome ou assisté par un opérateur lorsque le client a besoin d'aide. L'assistance ne change pas le moyen de paiement utilisé et ne transfère pas la qualité de payeur à l'opérateur.

Le QR Code utilisé pour le paiement et le QR Code d'accès à la capsule correspondent à deux fonctions distinctes et ne doivent jamais être confondus. Le client reste toujours le payeur, conformément à DMB-05.
DMB-18 — Historique et traçabilité des transactions financières

STATUT : VALIDÉE

Chaque transaction financière doit être enregistrée et traçable. Les informations conservées comprennent notamment un identifiant de transaction, la réservation ou prestation concernée, le montant, le moyen de paiement, la date et l'heure, le statut et les références de remboursement éventuelles. L'historique couvre les paiements confirmés, les paiements échoués, les transactions annulées et les remboursements intégraux ou partiels. Les événements financiers ne doivent pas être supprimés au seul motif qu'une transaction a échoué ou a été annulée. La conservation respecte les durées légales et comptables applicables, précisées dans les exigences de conformité.
DMB-19 — Conditions d'éligibilité au remboursement

STATUT : VALIDÉE

Le droit au remboursement dépend du motif de la demande et non du moyen de paiement. Un départ volontaire ou l'abandon volontaire du service par le client ne donne pas droit à remboursement. En cas de force majeure reconnue conformément à DMB-07, le client conserve le choix entre un report et un remboursement intégral. Cette règle s'applique à tous les moyens de paiement, y compris les espèces. Tout remboursement doit être enregistré et tracé.
DMB-20 — Validation préalable des remboursements

STATUT : VALIDÉE

Toute demande de remboursement doit être enregistrée, examinée et validée par le chef de station avant son exécution, y compris lorsque la force majeure est reconnue. La procédure distingue la demande, l'examen, la décision et l'exécution. RAHTI conserve le motif, les justificatifs disponibles, la décision, l'identité du chef de station, la date et l'heure, ainsi que les informations relatives à l'exécution effective du remboursement.
DMB-21 — Calcul quotidien des recettes

STATUT : VALIDÉE — CORRIGÉE

RAHTI calcule automatiquement les recettes quotidiennes à partir des transactions confirmées et du moyen de paiement enregistré lors de chaque transaction. Les recettes peuvent être ventilées par moyen de paiement, station et, lorsque pertinent, opérateur ou équipement d'encaissement. Le choix du type de paiement suffit à classer automatiquement la transaction pour le calcul de la recette. Aucun visa humain systématique du rapport quotidien n'est requis. La recette comptabilisée à partir des transactions doit être distinguée de l'encaisse physique effectivement présente : l'une ne prouve pas automatiquement l'autre.
DMB-22 — Supervision financière locale

STATUT : VALIDÉE — CORRIGÉE

Le chef de station est un employé de RAHTI et dispose des habilitations nécessaires à la supervision financière locale. Il peut consulter les recettes et les transactions de sa station. Il n'est pas tenu de valider systématiquement les rapports calculés par le système. Cette règle ne modifie pas DMB-20 : le chef de station reste le responsable de la validation préalable des demandes de remboursement.
DMB-23 — Confirmation des paiements en espèces et paiements assistés

STATUT : VALIDÉE

Pour un paiement en espèces par équipement automatisé, la confirmation provient de l'équipement après détection effective des espèces reçues et transmission du résultat. Pour un paiement en espèces remis directement à l'opérateur, celui-ci enregistre l'encaissement depuis son compte RAHTI identifié. La trace inclut l'identité de l'opérateur, la station, la transaction, le montant, la date et l'heure. Pour les paiements électroniques, même assistés par un opérateur, la confirmation doit provenir du dispositif ou du prestataire de paiement compétent. Un paiement n'est confirmé qu'après réception de la confirmation correspondant au canal utilisé.
DMB-24 — Paiements en attente de confirmation

STATUT : VALIDÉE

Lorsqu'un paiement électronique est initié mais que son résultat n'est pas connu, la transaction reste en attente de confirmation. L'absence de confirmation ne vaut ni acceptation ni échec. Aucune autorisation d'accès n'est délivrée tant que le paiement n'est pas confirmé. RAHTI doit vérifier le résultat réel avant une nouvelle tentative, prévenir les doubles paiements et doubles comptabilisations, informer le client et tracer la résolution de l'incertitude.
4.3 Autorisations d'accès et sécurité d'accès
DMB-25 — Choix du moyen d'accès par le client

STATUT : VALIDÉE

Après confirmation du paiement, le client choisit le moyen d'identification qu'il souhaite utiliser pour accéder à sa capsule : code personnel ou QR Code. Les deux moyens correspondent à la même autorisation et ne créent pas deux droits d'accès indépendants. Pour une demande sur place, la borne locale peut générer le moyen choisi dans le cadre du processus d'attribution autorisé.
DMB-26 — Validité et réutilisation du moyen d'accès

STATUT : VALIDÉE

Le code personnel ou le QR Code choisi reste réutilisable pendant toute la période de validité de la session. Le client peut sortir temporairement de la capsule puis y revenir sans solliciter une nouvelle autorisation. Le moyen d'accès est désactivé lorsque la session prend effectivement fin ou lorsque l'autorisation est révoquée.
DMB-27 — Récupération anonyme du moyen d'accès

STATUT : VALIDÉE

En cas de perte du code ou du QR Code, RAHTI ne demande pas l'identité civile du client et ne prévoit pas de code de récupération indépendant. Le client fournit les informations opérationnelles permettant de retrouver sa réservation : station, date et heure, durée, capsule attribuée et autres éléments pertinents. L'opérateur recherche la réservation et compare les informations fournies avec les données enregistrées. Pour une demande assistée, l'historique RAHTI permet également de retrouver l'intervention de l'opérateur ; la vérification ne doit pas dépendre uniquement de sa mémoire. Après vérification suffisamment concluante, l'ancien moyen d'accès est désactivé, un nouveau moyen est généré et l'opération est tracée. La référence de réservation mentionnée en DMB-41 peut aider à retrouver l'opération et l'espace temporaire du client ; elle ne constitue pas, à elle seule, une autorisation d'accès à la capsule et ne remplace pas la vérification requise avant réémission d'un moyen d'accès. Les conditions de vérification doivent être suffisamment robustes pour éviter une réattribution sur la base d'informations trop générales.
DMB-28 — Traçabilité des tentatives d'accès

STATUT : VALIDÉE — PRINCIPE, PARAMÈTRES À DÉFINIR

Toute tentative d'accès, acceptée ou rejetée, est enregistrée. RAHTI vérifie que l'autorisation est active et correspond à la capsule sollicitée. Les tentatives invalides successives sont comptabilisées. À partir d'un seuil qui reste à définir, une mesure de protection et un signalement à la supervision sont déclenchés.
DMB-29 — Protection progressive contre les tentatives répétées

STATUT : VALIDÉE

Après un nombre configurable de tentatives invalides, RAHTI déclenche une temporisation avant une nouvelle tentative, signale l'incident à la supervision et peut informer l'opérateur pour intervention. Le seuil et la durée de temporisation sont configurables par l'administrateur système. Une tentative frauduleuse ne doit pas entraîner automatiquement l'annulation de l'autorisation légitime du client.
4.4 Incidents, maintenance et disponibilité technique
DMB-30 — Signalement d'anomalie et mise hors service temporaire

STATUT : VALIDÉE

Un opérateur peut signaler une anomalie et déclencher la mise en indisponibilité temporaire d'une capsule sans autorisation préalable du chef de station lorsqu'il constate un problème susceptible d'affecter la sécurité, le fonctionnement ou l'utilisation normale. Le signalement et la mise hors service sont enregistrés et traçables. Le droit de mettre une capsule hors service ne confère pas automatiquement le droit de la remettre en service.
DMB-31 — Rétablissement de la disponibilité après incident

STATUT : VALIDÉE — OPTION C

Le rétablissement dépend de la nature et de la gravité de l'incident. Pour une anomalie simple, RAHTI peut rétablir automatiquement la disponibilité lorsque les contrôles techniques requis sont satisfaits. Pour une panne nécessitant une réparation ou une intervention spécialisée, un technicien habilité intervient ; le rétablissement n'a lieu qu'après résolution et vérification du bon fonctionnement. Une simple sélection manuelle par l'opérateur ne suffit pas.
DMB-32 — Registre centralisé des incidents

STATUT : VALIDÉE

RAHTI maintient un registre centralisé des incidents comprenant un identifiant unique, la station, la capsule ou l'équipement concerné, la date et l'heure de détection, la nature et la gravité de l'anomalie, son origine (détection automatique ou signalement humain), les interventions réalisées, le responsable de traitement, le résultat final et la date et l'heure de résolution. L'historique reste conservé après résolution.
DMB-33 — Maintenance préventive configurable

STATUT : VALIDÉE

RAHTI intègre la gestion de la maintenance préventive au moyen de calendriers périodiques configurables par l'administrateur central. Le système permet de définir les calendriers et fréquences par capsule, calculer les échéances, déclencher des alertes, suivre les contrôles et interventions, conserver l'historique et programmer une indisponibilité lorsque la maintenance l'exige.
DMB-34 — Enregistrement et clôture des interventions de maintenance

STATUT : VALIDÉE

Toute intervention préventive ou corrective est enregistrée avec un identifiant unique, l'équipement concerné, le type et le motif, les dates et heures de début et de clôture, l'intervenant responsable, les opérations effectuées, les pièces remplacées le cas échéant et le résultat. Le technicien habilité peut clôturer lui-même l'intervention après les travaux. Cette clôture administrative ne remet pas automatiquement la capsule en service ; le rétablissement reste soumis aux contrôles de DMB-31.
4.5 Gouvernance, droits, journaux et rapports
DMB-35 — Répartition des responsabilités entre chef de station et administration centrale

STATUT : VALIDÉE

Le chef de station supervise l'exploitation quotidienne de sa station : disponibilité des capsules, suivi local des incidents et de la maintenance, supervision du personnel opérationnel et consultation des recettes locales. L'administrateur central supervise l'ensemble du réseau, gère globalement les habilitations, accède aux données consolidées et détient le pouvoir exclusif de gestion des tarifs et formules commerciales. Le chef de station ne dispose pas automatiquement de pouvoirs d'administration commerciale ou technique globale.
DMB-36 — Périmètres d'accès aux informations

STATUT : VALIDÉE

Les accès sont limités selon les responsabilités et les périmètres opérationnels :

    opérateur : informations nécessaires aux demandes et opérations qu'il traite ;
    chef de station : informations opérationnelles et financières de sa station ;
    technicien : informations relatives aux équipements, incidents et interventions qui le concernent ;
    administrateur central : informations et supervision de l'ensemble du réseau.

Les droits dépendent des responsabilités attribuées et pas uniquement de l'intitulé de fonction. Les opérations sensibles sont tracées. L'accès à une station ne donne pas automatiquement accès aux données d'une autre station.
DMB-37 — Journal d'audit centralisé et journaux par station

STATUT : VALIDÉE

RAHTI dispose d'un journal d'audit centralisé regroupant les événements de toutes les stations, organisé et consultable par station. Chaque chef de station peut consulter les journaux de sa station, sans accès aux journaux des autres stations. L'administrateur central consulte les journaux de l'ensemble du réseau. Les opérateurs et techniciens accèdent aux événements relevant de leurs opérations et habilitations. Les événements sensibles sont enregistrés automatiquement. Les utilisateurs ordinaires ne peuvent ni modifier ni supprimer les événements enregistrés. Les durées de conservation restent à définir selon les obligations applicables.
DMB-38 — Tableaux de bord et rapports de gestion

STATUT : VALIDÉE

Les tableaux de bord sont alimentés et actualisés automatiquement à partir des données enregistrées dans RAHTI, sans saisie manuelle de rapports par les employés. Le chef de station consulte les indicateurs de sa station ; l'administrateur central consulte les indicateurs consolidés de l'ensemble du réseau. Les rapports périodiques peuvent couvrir des périodes quotidiennes, hebdomadaires ou mensuelles et être consultés sur une période choisie.
DMB-39 — Exportation et diffusion des rapports

STATUT : VALIDÉE

Les rapports sont consultables dans RAHTI, générables sur une période choisie, diffusables périodiquement et exportables en PDF ou Excel. Le chef de station peut exporter les rapports de sa station. L'administrateur central peut exporter les rapports individuels de chaque station ainsi que les rapports consolidés du réseau. Les droits respectent les périmètres définis dans DMB-36 et DMB-37.
DMB-40 — Notifications et alertes automatiques

STATUT : VALIDÉE

Les notifications destinées aux clients, les alertes opérationnelles et les alertes de supervision centrale sont générées automatiquement à partir des événements métier enregistrés dans RAHTI. Elles ne nécessitent pas de saisie manuelle par les employés. Les canaux de communication (interface client, SMS, courriel, notifications internes ou autres) sont définis séparément.
DMB-41 — Communication anonyme avec le client

STATUT : VALIDÉE

La communication avec le client préserve l'anonymat : aucun compte personnel, numéro de téléphone ou courriel n'est obligatoire. Le client peut accéder temporairement à son espace de réservation au moyen d'une référence générée par RAHTI. Les notifications peuvent être consultées dans cet espace ; dans le parcours assisté, l'opérateur peut communiquer les informations au client. La durée de validité et les mécanismes de protection de la référence restent à préciser.
DMB-42 — Minimisation des données et confidentialité des clients

STATUT : VALIDÉE

RAHTI adopte une politique de minimisation des données. Aucune donnée d'identification civile du client (nom, prénom, pièce d'identité, téléphone, courriel ou compte personnel) n'est exigée. Seules les informations nécessaires à la réservation, au paiement, à l'autorisation d'accès et à l'exploitation sont collectées. Les accès respectent les périmètres définis dans DMB-36. Les durées de conservation sont déterminées selon la nature des données et les obligations opérationnelles, financières et réglementaires.
4.6 Continuité de service et fonctionnement dégradé
DMB-43 — Fonctionnement dégradé en cas de perte de communication avec la plateforme centrale

STATUT : VALIDÉE

En cas de perte de communication entre une station et la plateforme centrale, la station poursuit localement les opérations qui peuvent être exécutées sans risque et suspend celles qui nécessitent une confirmation centrale indisponible. Les événements sont enregistrés localement. À la reconnexion, ils sont synchronisés et intégrés dans les historiques local et central. Le fonctionnement dégradé doit préserver les informations d'origine et éviter les doubles enregistrements.
DMB-44 — Continuité des autorisations d'accès existantes

STATUT : VALIDÉE

Un client disposant d'une réservation payée et d'une autorisation d'accès valide peut continuer à utiliser sa capsule malgré une interruption de communication avec la plateforme centrale. Il peut sortir temporairement et revenir pendant la validité de l'autorisation, sans nouvelle autorisation, sous réserve du bon fonctionnement des équipements locaux et de la capacité de vérifier localement le droit d'accès. Les événements sont enregistrés localement puis synchronisés selon DMB-43.
DMB-45 — Nouvelles demandes locales pendant le fonctionnement dégradé

STATUT : VALIDÉE

Les demandes effectuées directement sur place peuvent continuer à être traitées pendant une interruption de communication avec la plateforme centrale. La station exerce alors, pour ses propres capsules, une capacité locale de traitement limitée aux règles métier RAHTI déjà définies et aux moyens effectivement disponibles. Elle peut consulter les disponibilités locales, enregistrer une nouvelle demande, affecter une capsule, traiter un paiement dont le résultat peut être confirmé localement et faire générer par la borne le code personnel ou le QR Code choisi. L'autorisation d'accès n'est délivrée qu'après confirmation effective du paiement intégral, conformément à DMB-06 et DMB-46.

Cette capacité locale ne rend pas la station disponible aux nouvelles réservations à distance : la plateforme centrale continue de la considérer comme temporairement injoignable, conformément à DMB-47. Le parcours autonome par smartphone reste soumis à la connectivité nécessaire entre le téléphone et les services locaux disponibles. Tous les événements sont enregistrés localement puis synchronisés à la reconnexion.
DMB-46 — Confirmation des paiements en fonctionnement dégradé

STATUT : VALIDÉE

Un paiement local peut être confirmé et enregistré pendant une interruption de communication centrale uniquement si le canal de paiement fournit une confirmation effective et vérifiable. Les paiements en espèces confirmés par l'opérateur ou par l'équipement automatisé peuvent être enregistrés localement. Un paiement électronique dont le résultat demeure incertain reste en attente et ne déclenche aucune autorisation d'accès. Toute autorisation reste soumise à la confirmation intégrale du paiement conformément à DMB-06.
DMB-47 — Gestion d'une station déconnectée et prévention des doubles réservations

STATUT : VALIDÉE

Lorsqu'une station perd sa communication avec la plateforme centrale, celle-ci la considère comme temporairement injoignable et la retire des disponibilités proposées aux réservations à distance. La station n'est pas supprimée du réseau : elle reste active localement et poursuit les opérations autorisées en mode dégradé. Les réservations centrales confirmées avant la déconnexion restent prises en compte localement. La station enregistre les nouvelles réservations, paiements, affectations et événements locaux. La centrale ne doit pas attribuer de nouvelles réservations à distance à cette station tant qu'elle ne peut pas connaître son état réel.
DMB-48 — Supervision de la connectivité des stations

STATUT : VALIDÉE

La plateforme centrale surveille automatiquement la connectivité de chaque station et distingue les états suivants : connectée et opérationnelle ; déconnectée ; reconnectée avec synchronisation en cours ; reconnectée avec synchronisation terminée. Les pertes de connexion et les rétablissements sont enregistrés dans le journal d'audit central. Une alerte est envoyée à l'administrateur central lorsqu'une station devient injoignable. La station ne redevient éligible aux nouvelles réservations centrales qu'après la synchronisation et la réconciliation prévues par DMB-47 et DMB-49.
DMB-49 — Synchronisation de l'état d'une station après reconnexion

STATUT : VALIDÉE

Lorsque la communication fonctionne, la station transmet régulièrement son état à la plateforme centrale. Lors d'une rupture, la centrale conserve le dernier état connu, marque la station temporairement injoignable et suspend les nouvelles réservations à distance. Pendant la déconnexion, la station reste la référence de son propre état opérationnel et enregistre localement tous les événements, y compris les réservations et affectations locales permises par DMB-45. À la reconnexion, elle transmet automatiquement tous les événements intervenus depuis la rupture ainsi que son état actuel complet. La centrale intègre les événements dans l'historique, actualise l'état et réconcilie cet état avec les réservations centrales qui existaient avant la coupure. Elle confirme la bonne réception et l'intégration. La station ne redevient éligible aux nouvelles réservations centrales qu'après confirmation de la synchronisation et de la réconciliation. Le mécanisme doit gérer les transmissions répétées, interruptions et données manquantes afin de préserver l'intégrité des données.
DMB-50 — Perte de communication entre la borne locale et une capsule

STATUT : VALIDÉE — OPTION B

Si une capsule perd sa communication avec la borne locale, les nouvelles affectations à cette capsule sont suspendues et l'incident est enregistré. Les autres capsules de la station poursuivent leur exploitation. Un client disposant déjà d'une autorisation valide peut continuer à utiliser sa capsule uniquement si le dispositif de contrôle d'accès de celle-ci peut vérifier localement et de manière autonome l'autorisation pendant la perte de communication. Le rétablissement des nouvelles affectations nécessite le retour de la communication et la vérification du bon fonctionnement.
DMB-51 — Perte de communication avec le dispositif de contrôle d'accès d'une capsule

STATUT : VALIDÉE

En cas de perte de communication entre une capsule et son dispositif de contrôle d'accès, toute nouvelle autorisation d'accès à cette capsule est suspendue. Si un client se trouve à l'intérieur, sa possibilité de sortir en toute sécurité doit être préservée. Si le dispositif ne peut plus vérifier une autorisation après une sortie temporaire, le retour est suspendu jusqu'au rétablissement du contrôle d'accès. L'incident est enregistré et signalé ; la remise en service nécessite une vérification du dispositif.
4.7 Urgences, évacuation et sécurité des clients
DMB-52 — Déclencheur d'urgence accessible dans la capsule

STATUT : VALIDÉE

Chaque capsule doit disposer d'un mécanisme permettant au client de déclencher directement une alerte d'urgence sans utiliser son smartphone, son code personnel ou son QR Code. Le déclencheur doit être accessible, mais son emplacement et sa conception doivent limiter les activations involontaires sans rendre son utilisation difficile en cas d'urgence. L'alerte est transmise au système local, puis à la plateforme centrale lorsque la communication est disponible. Le type de déclencheur, sa protection physique et son emplacement précis relèvent des spécifications techniques et de sécurité.
DMB-53 — Traitement et suivi de toute alerte d'urgence

STATUT : VALIDÉE

Toute alerte d'urgence déclenchée est immédiatement enregistrée, transmise au système local et signalée au personnel habilité. Elle est transmise à la plateforme centrale lorsque la communication est disponible. Elle doit faire l'objet d'une vérification et d'un traitement par le personnel. Elle ne peut être ignorée ni supprimée automatiquement, même si elle résulte d'un déclenchement accidentel. Sa clôture intervient après vérification et traitement, avec conservation de sa trace.
DMB-54 — Clôture d'une alerte accidentelle

STATUT : VALIDÉE

Lorsqu'une alerte est considérée comme accidentelle, un membre du personnel habilité vérifie la situation, qualifie l'événement comme déclenchement accidentel et enregistre le motif ainsi que son identité. Seul un personnel habilité peut clôturer l'alerte après vérification. La qualification accidentelle ne supprime jamais l'événement ni sa trace dans l'historique.
DMB-55 — Escalade des situations d'urgence vers les secours

STATUT : VALIDÉE

Lorsqu'une situation le nécessite, le personnel habilité de la station est responsable de déclencher l'escalade vers les services publics de secours compétents. RAHTI enregistre l'incident, informe les responsables concernés et assure le suivi des interventions. Aucune évaluation ou procédure interne ne doit retarder l'appel aux secours ni une action immédiate nécessaire à la protection des personnes.
DMB-56 — Sortie de secours indépendante des mécanismes numériques

STATUT : VALIDÉE

La possibilité pour un client de quitter sa capsule en situation d'urgence doit rester indépendante de la validité de la réservation, de la confirmation du paiement, de la disponibilité de la plateforme centrale et du fonctionnement du dispositif normal de contrôle d'accès. Une panne du contrôle d'accès ne doit pas empêcher la sortie de secours. RAHTI doit permettre de signaler et suivre les situations nécessitant une évacuation. Les modalités physiques d'évacuation sont définies dans les spécifications techniques et de sécurité.
DMB-57 — Vérification obligatoire avant réouverture après évacuation

STATUT : VALIDÉE

Toute capsule ayant fait l'objet d'une évacuation devient indisponible et doit obligatoirement subir une vérification avant sa remise en service, quelle que soit la cause de l'évacuation. La nature et l'étendue du contrôle sont adaptées à l'événement. Une intervention technique est requise si les contrôles révèlent une anomalie nécessitant une réparation. RAHTI enregistre les résultats ; la capsule ne redevient disponible qu'après satisfaction des contrôles requis.
4.8 Exploitation quotidienne, tâches et organisation du travail
DMB-58 — Ouverture et clôture de la journée d'exploitation RAHTI

STATUT : VALIDÉE

Chaque station dispose d'une procédure formelle d'ouverture et de clôture de sa journée d'exploitation RAHTI, sous la responsabilité du chef de station. L'ouverture comprend l'enregistrement du début de journée, la vérification de l'état opérationnel des capsules, la prise en compte des incidents et maintenances en cours ainsi que des réservations et sessions actives. La clôture comprend le bilan quotidien, le calcul automatique des recettes, le recensement des réservations et sessions encore actives, le recensement des incidents non résolus et la conservation des événements. La clôture de journée ne doit jamais interrompre une session client en cours.
DMB-59 — Définition configurable de la journée d'exploitation

STATUT : VALIDÉE

Chaque station dispose d'une journée opérationnelle définie par une heure de début et une heure de clôture configurables par l'administration centrale. Les opérations sont affectées à la journée opérationnelle correspondante. Le passage à minuit ou la clôture d'une journée n'interrompt pas une session client qui se poursuit.
DMB-60 — Déclenchement combiné des procédures d'ouverture et de clôture

STATUT : VALIDÉE

RAHTI déclenche automatiquement les procédures d'ouverture et de clôture selon les horaires configurés. Le chef de station est informé des résultats et des anomalies et peut intervenir lorsque la situation l'exige. Les interventions manuelles et leurs motifs sont tracés. Elles ne permettent pas de contourner les contrôles métier ou de sécurité.
DMB-61 — Transmission obligatoire entre équipes

STATUT : VALIDÉE

RAHTI intègre une procédure obligatoire de transmission lors des changements d'équipe. Elle conserve notamment l'identification du personnel sortant et entrant, la date et l'heure de transmission, les capsules occupées ou indisponibles, les incidents non résolus, les maintenances en cours, les opérations non terminées et les observations utiles. L'équipe entrante peut consulter les informations transmises. Les responsabilités et l'historique des transmissions sont traçables.
DMB-62 — Gestion des tâches opérationnelles quotidiennes

STATUT : VALIDÉE

RAHTI gère les tâches opérationnelles récurrentes ou ponctuelles, les attribue au personnel habilité et suit leur réalisation. Les domaines incluent notamment les capsules, le nettoyage, la maintenance, l'exploitation, la sécurité et les opérations financières. Lorsqu'une tâche exige un contrôle automatique par un équipement, une déclaration humaine ne peut pas remplacer le résultat technique requis.
DMB-63 — Définition centrale et attribution locale des tâches

STATUT : VALIDÉE

L'administration centrale définit les tâches communes, les tâches obligatoires, les fréquences, échéances, compétences et habilitations requises. Le chef de station consulte les tâches applicables, les attribue au personnel habilité, crée des tâches ponctuelles relevant de son périmètre et suit leur avancement. Une tâche obligatoire définie centralement ne peut être supprimée ou contournée localement.
DMB-64 — Cycle de vie des tâches opérationnelles

STATUT : VALIDÉE

Le cycle de vie métier retient les états suivants : à attribuer, à effectuer, en cours, en attente, bloquée, terminée et en retard. Toute modification d'état est enregistrée. Une tâche bloquée comporte un motif. Le dépassement de l'échéance déclenche une alerte et fait apparaître la tâche comme en retard. Lors de la conception fonctionnelle, il faudra préciser si « en retard » est modélisé comme un état distinct ou comme un indicateur associé à l'état d'avancement, puisqu'une tâche peut, par exemple, être simultanément en cours et en retard. Les tâches terminées conservent leur historique. Les transitions peuvent être adaptées à la nature de chaque tâche. Une tâche soumise à une validation technique ne peut pas être clôturée sur une simple déclaration humaine.
DMB-65 — Justification de l'exécution des tâches

STATUT : VALIDÉE

La clôture d'une tâche doit être accompagnée d'un justificatif adapté à sa nature, selon les règles définies centralement. Exemples : résultats des détecteurs pour le nettoyage, rapport d'intervention pour la maintenance, résultats des contrôles pour une inspection technique, compte rendu pour une vérification visuelle et confirmation ou document justificatif pour une tâche administrative. Une simple déclaration « terminée » ne suffit pas lorsque la tâche exige une preuve ou une validation technique.
DMB-66 — Gestion des tâches non réalisées, retards et réattributions

STATUT : VALIDÉE

RAHTI détecte automatiquement les tâches dont l'échéance est dépassée et alerte le chef de station. Les tâches bloquées comportent un motif ; les tâches obligatoires non réalisées sont signalées à l'administration centrale. Le chef de station peut réattribuer une tâche non réalisée à un autre membre du personnel habilité. L'historique conserve l'attribution initiale, les réattributions, leurs dates, leurs auteurs et les motifs éventuels.
DMB-67 — Respect des habilitations dans l'attribution des tâches

STATUT : VALIDÉE

Les habilitations sont définies et administrées centralement. Le chef de station attribue les tâches dans son périmètre uniquement à des personnes disposant des habilitations nécessaires. RAHTI vérifie automatiquement la compatibilité entre la tâche et les habilitations de l'employé. Toute attribution incompatible est refusée.
DMB-68 — Priorisation des tâches opérationnelles

STATUT : VALIDÉE

Les tâches utilisent quatre niveaux de priorité : critique, haute, normale et basse. Les tâches critiques et hautes déclenchent des alertes immédiates aux responsables concernés. Les priorités des tâches obligatoires peuvent être définies centralement. Le chef de station peut ajuster les priorités locales dans les limites autorisées. Toute modification est tracée. Un opérateur ne peut pas rétrograder librement une tâche critique.
4.9 Gestion du personnel, pointage et compétences
DMB-69 — Véritable système de pointage du personnel

STATUT : VALIDÉE

RAHTI intègre un véritable système de pointage du personnel : prises et fins de service, horaires réels de présence, retards, départs anticipés, absences, changements d'équipe et historique individuel. Le chef de station consulte les présences de son équipe ; l'administration centrale dispose d'une vision consolidée. Le suivi de présence est distinct de la gestion complète de la paie, qui n'est pas incluse par cette décision.
DMB-70 — Identification du personnel par badge et code personnel

STATUT : VALIDÉE

Le pointage normal utilise la combinaison d'un badge personnel et d'un code personnel confidentiel. Le badge identifie l'employé ; le code personnel confirme le pointage. Les prises et fins de service sont enregistrées avec l'identité de l'employé, la station, la date, l'heure et le terminal. En cas de déconnexion, les événements sont conservés localement et synchronisés ultérieurement. Le pointage biométrique par empreinte digitale a été écarté.
DMB-71 — Traitement des anomalies de pointage

STATUT : VALIDÉE

Toute anomalie de pointage est signalée au chef de station, qui examine la situation. Il peut autoriser exceptionnellement un pointage manuel avec un motif justificatif. RAHTI enregistre la nature de l'anomalie, le motif, l'identité du chef de station, la date et l'heure. L'intervention est intégrée au journal d'audit. La vidéosurveillance est exclue de cette procédure.
DMB-72 — Définition des horaires de travail

STATUT : VALIDÉE

L'administration centrale RAHTI est seule responsable de la définition et de la modification des horaires de travail applicables au personnel. Le chef de station veille à leur application et suit localement les présences à partir des pointages. RAHTI compare automatiquement les horaires définis avec les pointages réels.
DMB-73 — Gestion dynamique des pauses et de la disponibilité du personnel

STATUT : VALIDÉE

Les pauses et périodes de repos sont gérées selon la nature du poste et la charge réelle de travail, sans planning uniforme rigide. Le personnel de nettoyage dispose de périodes de repos lorsqu'aucune capsule ne nécessite son intervention ; en cas de surcharge, un renforcement des effectifs peut être demandé. Les techniciens de réparation et de maintenance interviennent selon les incidents et travaux programmés. Le chef de station, en tant que gestionnaire, organise et intervient selon les circonstances sans planning de pauses fixes comparable aux postes opérationnels. Les règles légales relatives aux temps de repos restent applicables.
DMB-74 — Gestion et autorisation des heures supplémentaires

STATUT : VALIDÉE

RAHTI compare les horaires définis par l'administration centrale avec les pointages réels et détecte les dépassements. Les heures supplémentaires potentielles sont enregistrées sans être automatiquement approuvées. Le chef de station peut soumettre une demande motivée à l'administration centrale, notamment en cas de surcharge ou d'incident opérationnel. L'administration centrale autorise les heures supplémentaires selon les règles applicables. Les heures réalisées et les décisions sont tracées.
DMB-75 — Gestion des absences du personnel

STATUT : VALIDÉE

L'administration centrale définit les règles générales, les catégories d'absences et les règles d'autorisation. Elle autorise les congés et absences planifiées. Le chef de station enregistre et signale les absences constatées, notamment imprévues, organise les mesures locales de continuité et transmet les situations nécessitant une décision centrale.
DMB-76 — Gestion des remplacements du personnel absent

STATUT : VALIDÉE

Lorsqu'un employé est absent, le chef de station constate et enregistre l'absence, évalue son impact opérationnel et peut réorganiser les tâches et affectations du personnel présent dans le respect des habilitations de DMB-67. Les changements sont historisés. Si les effectifs disponibles sont insuffisants, le chef de station demande un renforcement à l'administration centrale, qui conserve la décision relative aux effectifs supplémentaires.
DMB-77 — Affectation administrative du personnel aux stations

STATUT : VALIDÉE

L'affectation administrative du personnel est centralisée. Le chef de station peut proposer une affectation, une mutation ou un renfort en justifiant le besoin opérationnel. L'administration centrale examine la proposition et prend la décision finale, définit la date d'effet et met à jour l'affectation ainsi que les habilitations applicables. Le chef de station ne modifie pas directement l'affectation administrative d'un employé. Les propositions et décisions sont historisées.
DMB-78 — Dossier administratif centralisé du personnel

STATUT : VALIDÉE

Chaque employé dispose d'un dossier administratif centralisé comprenant l'identifiant interne, le nom et le prénom, l'affectation, la fonction, les responsabilités, les habilitations, l'historique des pointages, les horaires applicables, les absences, les tâches et interventions réalisées ainsi que la situation administrative (actif, suspendu ou départ définitif). L'administration centrale gère et modifie les dossiers. Le chef de station consulte les informations nécessaires à la gestion de son équipe sans modifier les données administratives centrales.
DMB-79 — Suspension et départ d'un employé

STATUT : VALIDÉE

L'administration centrale est seule habilitée à prononcer et enregistrer une suspension temporaire ou un départ définitif. Le chef de station peut proposer une suspension ou signaler un départ. En cas de suspension, les accès RAHTI, le badge et le code de pointage sont désactivés selon la date d'effet et aucune nouvelle tâche ne peut être attribuée ; l'historique est conservé. En cas de départ définitif, le compte est désactivé, les moyens d'identification sont révoqués, les affectations sont clôturées et les tâches en cours sont réattribuées. L'historique est conservé selon les règles applicables.
DMB-80 — Gestion et validité des habilitations

STATUT : VALIDÉE

Chaque habilitation possède une date d'attribution et, lorsqu'une durée de validité s'applique, une date d'expiration. RAHTI surveille automatiquement les échéances et déclenche des alertes préventives au chef de station. Une habilitation expirée bloque l'attribution des tâches qui l'exigent. L'administration centrale est responsable du renouvellement et de la révocation. L'historique des habilitations est conservé.
DMB-81 — Gestion des formations et qualifications du personnel

STATUT : VALIDÉE

RAHTI suit les formations réalisées par chaque employé, leur lien avec les compétences et habilitations, les dates, les justificatifs, les formations obligatoires non réalisées et les alertes de renouvellement. L'administration centrale définit les formations obligatoires, leurs exigences et les règles de qualification. Le chef de station suit les besoins de son équipe et peut proposer des formations supplémentaires.
DMB-82 — Planification et suivi des sessions de formation

STATUT : VALIDÉE

RAHTI gère les sessions de formation depuis leur planification jusqu'à l'enregistrement de leurs résultats. Les informations incluent l'intitulé et les objectifs, l'organisme formateur, les participants, les dates et horaires, le lieu, la présence effective, les résultats et les attestations ou justificatifs. L'administration centrale organise et valide les programmes ; le chef de station propose les participants et suit leur participation ; RAHTI assure la planification, les notifications, le suivi et l'historisation.
DMB-83 — Gestion des badges du personnel : stock local et activation centralisée

STATUT : VALIDÉE

Chaque station dispose d'un stock local de badges de remplacement. Chaque badge possède un identifiant unique et reste inactif jusqu'à son association à un employé et son activation par l'administration centrale. En cas de perte ou de détérioration, l'employé signale l'incident ; le chef de station l'enregistre. En cas de perte ou de compromission, l'ancien badge doit être signalé et révoqué sans délai selon la procédure d'administration centralisée. Le chef de station remet un badge du stock local et transmet son identifiant à la centrale. Seule l'administration centrale peut associer et activer le nouveau badge. RAHTI suit les stocks, mouvements, attributions, activations, révocations et besoins de réapprovisionnement. Si la station est déconnectée, l'activation centrale reste en attente et un pointage manuel exceptionnel peut être effectué selon DMB-71, avec motif et traçabilité.
DMB-84 — Gestion et unicité des codes personnels du personnel

STATUT : VALIDÉE

Chaque employé définit lui-même son code personnel lors de sa première activation. Le code doit être unique dans RAHTI. Si le code choisi est déjà utilisé, le système demande à l'employé d'en choisir un autre sans révéler l'identité du titulaire du code existant. Le même contrôle s'applique lors d'une réinitialisation. Le code reste confidentiel, n'est jamais affiché en clair aux responsables et doit être conservé de manière sécurisée. Les paramètres de longueur, complexité et stockage seront définis dans les spécifications de sécurité.
DMB-85 — Récupération et réinitialisation des codes personnels

STATUT : VALIDÉE

La récupération ou réinitialisation d'un code personnel est autorisée après vérification concluante de l'employé. L'employé définit un nouveau code soumis au contrôle d'unicité de DMB-84 ; l'ancien code n'est jamais révélé en clair. L'administration centrale configure les limites de réinitialisation : nombre maximal sur une période, délai éventuel entre deux demandes et conditions de déblocage après dépassement. Chaque demande, vérification, décision et réinitialisation est tracée.
DMB-86 — Protection contre les tentatives incorrectes de pointage

STATUT : VALIDÉE — PARAMÈTRES À DÉFINIR

RAHTI comptabilise les tentatives incorrectes de saisie du code personnel de pointage. L'administration centrale définit le nombre maximal de tentatives autorisées. Lorsque ce seuil est dépassé, la fonction de pointage est temporairement bloquée et une alerte est envoyée au chef de station. Le déblocage s'effectue selon une procédure contrôlée et entièrement tracée. Le blocage du pointage ne suspend pas automatiquement le compte professionnel de l'employé. Le seuil, la durée ou les conditions du blocage, les modalités de notification et les habilitations requises pour le déblocage seront précisés dans les exigences de sécurité et les procédures opérationnelles.
DMB-87 — Vérification visuelle aléatoire de la présence du personnel

STATUT : VALIDÉE — DÉPLOIEMENT SOUS RÉSERVE DE CONFORMITÉ

RAHTI déclenche des demandes aléatoires et inopinées de communication visuelle en direct avec des employés enregistrés comme présents, afin de réduire le risque de pointage par procuration. Les contrôles sont déclenchés centralement ; leur fréquence est configurable par l'administration centrale ; chaque demande est identifiée et horodatée. La vérification est examinée par un responsable habilité, qui peut être situé au niveau central. Un défi ponctuel doit limiter l'utilisation de vidéos préenregistrées. Les résultats possibles comprennent notamment : contrôle réussi, anomalie, absence de réponse ou problème technique. Une absence de réponse ou un problème technique ne constitue pas automatiquement une preuve d'absence ni une sanction ; une procédure de vérification ou de nouvelle tentative est nécessaire.

Le dispositif ne prévoit ni vidéosurveillance continue, ni reconnaissance faciale automatisée, ni enregistrement systématique des communications. Les métadonnées et résultats nécessaires à la traçabilité sont conservés. La mise en œuvre est conditionnée à la vérification du cadre légal applicable, à l'information des employés et à l'accomplissement des formalités requises auprès de l'autorité compétente.
5. Synthèse des statuts

Les statuts détaillés figurent sous chaque décision DMB. Les réserves et paramètres ouverts suivants ne remettent pas en cause l'acceptation des décisions concernées.
Référence(s)	Statut	Réserve ou paramètre restant
DMB-01 à DMB-04	VALIDÉES — FORMULATION CONSOLIDÉE	Les orientations sont reprises du contexte confirmé ; la formulation initiale détaillée n'a pas été retrouvée dans un procès-verbal autonome. Cette réserve de traçabilité est maintenue sans rouvrir les orientations.
DMB-07	VALIDÉE — DÉFINITION DÉTAILLÉE À FORMALISER	Les cas précis de force majeure, les justificatifs et l'autorité de reconnaissance restent à formaliser.
DMB-08	VALIDÉE — PARAMÈTRES À DÉFINIR	Durée d'immobilisation et conditions d'expiration du créneau non payé.
DMB-28	VALIDÉE — PRINCIPE, PARAMÈTRES À DÉFINIR	Seuils de tentatives et durée de temporisation.
DMB-86	VALIDÉE — PARAMÈTRES À DÉFINIR	Seuil de tentatives incorrectes, durée ou conditions du blocage temporaire, notification et procédure habilitée de déblocage.
DMB-87	VALIDÉE — DÉPLOIEMENT SOUS RÉSERVE DE CONFORMITÉ	Vérification du cadre légal, information des employés et formalités requises avant la mise en œuvre.

Toutes les autres décisions DMB sont validées selon le statut indiqué dans leur section respective, y compris les décisions dont la formulation a été complétée, corrigée ou ajustée par une décision ultérieure.
6. Points restant à préciser dans les documents ultérieurs

Les points suivants ne remettent pas en cause les décisions métier déjà acceptées. Ils nécessitent une spécification, une analyse complémentaire ou un arbitrage explicite.
6.1 Règles commerciales et réservations

    Définition détaillée des cas de force majeure, des justificatifs et de l'autorité de reconnaissance (DMB-07, DMB-19).
    Durée d'immobilisation temporaire d'un créneau non payé et conditions exactes d'expiration (DMB-08).
    Règles détaillées de durée minimale, durée maximale et unités de prolongation.
    Tarifs concrets, forfaits proposés et règles de calcul du supplément, sans différenciation entre stations (DMB-13 à DMB-16).
    Conditions et délais de traitement des paiements électroniques, remboursements et éventuels reports.

6.2 Paiements et comptabilité

    Prestataires de paiement, intégrations et confirmations techniques pour carte et QR Code (DMB-17, DMB-23, DMB-24, DMB-46).
    Équipements d'encaissement automatisé et modalités de remontée des montants effectivement reçus.
    Organisation de l'encaissement en espèces par les opérateurs et modalités de justificatif client.
    Modalités éventuelles de comptage physique et de rapprochement avec la recette calculée, sans ajouter une validation humaine systématique du rapport automatique (DMB-21, DMB-22).
    Durées légales et comptables de conservation des écritures et justificatifs (DMB-18, DMB-37, DMB-42).

6.3 Contrôle d'accès et sécurité

    Format, génération, stockage, vérification, révocation et protection des codes et QR Codes clients.
    Conditions concrètes de vérification anonyme lors d'une récupération d'accès (DMB-27).
    Seuils de tentatives invalides et durée de temporisation (DMB-28, DMB-29).
    Capacités techniques autonomes des dispositifs de contrôle d'accès lors d'une perte de communication (DMB-44, DMB-50, DMB-51).
    Procédures physiques de sortie de secours et d'évacuation, indépendantes du logiciel (DMB-52 à DMB-57).
    Définition des habilitations autorisées à traiter, qualifier et clôturer les alertes d'urgence.

6.4 Continuité de service et synchronisation

    Définition des états de connectivité, des délais de détection et des critères de reconnexion.
    Mécanismes d'enregistrement local, d'identification unique des événements, de reprise après interruption et de confirmation d'intégration centrale (DMB-43 à DMB-49).
    Gestion des réservations centrales déjà confirmées au moment de la déconnexion.
    Règles précises autorisant chaque type de demande locale hors connexion et les canaux de paiement pouvant être confirmés localement (DMB-45, DMB-46).
    Comportement en cas de perte d'un lien spécifique entre borne, capsule et dispositif d'accès (DMB-50, DMB-51).

6.5 Personnel et exploitation

    Matrice détaillée des rôles, permissions et périmètres de consultation.
    Horaires de travail, pauses légales, règles de retard, absence et heures supplémentaires.
    Seuils et règles de pointage, longueur et complexité des codes personnels, gestion des badges et stocks.
    Procédures de contrôle d'identité professionnelle lors d'une récupération de code ou d'un pointage manuel.
    Règles de conservation du dossier administratif, des pointages, formations, incidents et journaux.
    Paramètres d’application de DMB-86 : nombre maximal de tentatives incorrectes, durée ou conditions du blocage temporaire, contenu et destinataire de l’alerte, habilitations et étapes de la procédure de déblocage tracée.
    Articulation entre le blocage DMB-86 et les procédures de pointage manuel exceptionnel prévues par DMB-71 et DMB-83, afin de préciser qu’elles ne créent pas de contournement non autorisé du blocage.
    Paramètres de fréquence, modalités de défi, modalités de vérification, information et formalités juridiques pour DMB-87.

6.6 Nettoyage, maintenance et tâches

    Capteurs et preuves techniques réellement disponibles pour confirmer le nettoyage.
    Fréquences de maintenance préventive et contrôles requis par famille d'équipements.
    Catégories d'incidents, critères de gravité et habilitations de remise en service.
    Modèles de tâches, délais, preuves obligatoires et règles de réattribution.

7. Cohérence avec les documents de référence

Le présent document doit être lu en cohérence avec :

    00_PROJECT_VISION.md version 1.0 VALIDATED ;
    01_PROJECT_SCOPE.md version 1.1 VALIDATED.

Les exigences détaillées qui découleront de ces décisions devront notamment conserver les principes suivants :

    Le système central porte les décisions commerciales globales et la gouvernance du réseau.
    La borne locale assure la coordination technique locale, sans devenir une interface client générale ni se substituer aux règles centrales.
    La station peut poursuivre des opérations locales autorisées en mode dégradé et conserve la référence de son état local pendant la déconnexion.
    La confirmation effective du paiement intégral est nécessaire avant la délivrance d'une autorisation d'accès.
    Les droits d'accès des clients sont temporaires, liés à une réservation/session et distincts de l'identité civile.
    Les droits des employés sont liés à leurs responsabilités, affectations et habilitations.
    La sécurité physique et l'évacuation priment sur les mécanismes numériques et commerciaux.
    La traçabilité est transversale, avec des périmètres d'accès séparés par rôle et par station.

En cas de contradiction détectée entre une exigence détaillée ultérieure et une décision métier validée ici, la contradiction devra être signalée et arbitrée explicitement. Elle ne doit pas être résolue silencieusement par une modification de l'exigence.

La revue croisée avec 01_PROJECT_SCOPE.md version 1.1 VALIDATED ne fait apparaître aucun conflit sur les points précédemment signalés. Sa section 7.5 autorise le traitement local limité des demandes présentées sur la station pendant une coupure, selon un processus préconfiguré, avec vérification locale de la disponibilité et confirmation intégrale du paiement avant accès ; elle maintient la suspension des nouvelles réservations à distance et prévoit la synchronisation ainsi que la réconciliation avant le retour de la station dans les disponibilités à distance. Ces dispositions sont cohérentes avec DMB-43 à DMB-49.

La section 5.3 de 01_PROJECT_SCOPE.md version 1.1 confirme le traitement des seules données opérationnelles nécessaires, sans identité civile ni compte client obligatoire, conformément à DMB-27 et DMB-41/DMB-42. La cohérence documentaire est donc rétablie sur ces sujets.
8. Historique des versions
Version	Date	Description	Statut
0.1	20/12/2026	Première consolidation des décisions métier DMB-01 à DMB-87	DRAFT — EN REVUE
0.2	20/12/2026	Revue globale : clarification des parcours de paiement, du lien entre référence de réservation et moyen d'accès, du fonctionnement local hors connexion, de la synchronisation et du cycle des tâches	DRAFT — EN REVUE
0.3	21/12/2026	Vérification globale finale : alignement avec 01_PROJECT_SCOPE.md version 1.1 VALIDATED, intégration de la validation explicite de DMB-86, actualisation des statuts et des paramètres restant à préciser	DRAFT — EN REVUE
1.0	21/12/2026	Validation formelle du document métier par le porteur du projet après vérification globale et croisée ; établissement de la première référence métier validée	VALIDATED
9. Validation du document
Élément	Valeur
Version examinée	1.0
Statut	VALIDATED
Décisions recensées	87 références DMB (DMB-01 à DMB-87), sans identifiant manquant ni doublon
Décisions métier validées	87, avec réserves de traçabilité ou paramètres restant à préciser pour certaines décisions
DMB-86	VALIDÉE le 21/12/2026 ; paramètres opérationnels à définir
DMB-01 à DMB-04	Orientations consolidées et validées ; réserve de traçabilité sur la formulation source détaillée
Document de cadrage de référence	01_PROJECT_SCOPE.md version 1.1 VALIDATED
Revue globale et croisée	Effectuée ; aucun conflit bloquant identifié avec les documents de référence
Validation formelle de 02_BUSINESS_REQUIREMENTS.md	VALIDATED par le porteur du projet le 21/12/2026

La vérification globale et croisée de la version 0.3 est terminée et le porteur du projet a validé le présent document en version 1.0 le 21/12/2026. Les 87 références DMB sont présentes dans une séquence continue, sans doublon. La validation explicite de DMB-86 est intégrée. Les points restant à préciser à la section 6 concernent les paramètres, procédures ou détails de mise en œuvre ; ils ne remettent pas en cause les décisions métier validées. La réserve de traçabilité de DMB-01 à DMB-04 demeure visible et circonscrite à la formulation initiale détaillée. La mise en œuvre de DMB-87 reste conditionnée à la vérification du cadre légal et à l'accomplissement des formalités requises.

État documentaire : 02_BUSINESS_REQUIREMENTS.md version 1.0 — VALIDATED le 21/12/2026 par le porteur du projet. Le document constitue désormais la référence métier officielle du projet RAHTI. Les paramètres et détails signalés à la section 6 restent à spécifier dans les documents spécialisés, sans remettre en cause la validation des décisions métier. La mise en œuvre de DMB-87 demeure conditionnée à la conformité juridique et aux formalités requises.


