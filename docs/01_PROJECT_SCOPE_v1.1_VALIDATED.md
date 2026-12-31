01. Définition du périmètre du projet RAHTI
Élément	Valeur
Projet	RAHTI (راحتي)
Document	01_PROJECT_SCOPE.md
Version	1.1
Statut	VALIDATED
Date	21/12/2026
Document de référence	00_PROJECT_VISION.md
1. Objet du document
Le présent document définit le périmètre du projet logiciel RAHTI.

Il précise les responsabilités du système informatique, les fonctionnalités générales qu'il devra prendre en charge, les acteurs concernés, les équipements avec lesquels il devra interagir ainsi que les limites de son intervention.

Son objectif est d'établir un cadre de référence suffisamment précis pour orienter les phases ultérieures d'analyse des besoins, de conception architecturale et de développement.

Ce document constitue une référence de cadrage. Il ne remplace pas les spécifications fonctionnelles, les contrats techniques ou les documents d'architecture qui détailleront les différents composants du système.
2. Références et relation avec la vision du projet
Le document 00_PROJECT_VISION.md définit la vision générale, les objectifs et les principes directeurs du projet RAHTI.

Le présent document en précise le périmètre logiciel.

La distinction entre les deux documents est la suivante :
- Vision du projet : pourquoi RAHTI existe, quels objectifs il poursuit et quelle activité il doit soutenir.
- Périmètre du projet : ce que le système logiciel RAHTI doit prendre en charge, les limites de ses responsabilités et les éléments avec lesquels il doit interagir.
En cas de contradiction, toute modification devra être examinée au regard de la vision validée et faire l'objet d'une décision documentaire explicite.
3. Présentation générale du système
RAHTI est un système informatique destiné à gérer et superviser l'exploitation d'un ensemble de capsules individuelles de repos.

Il ne s'agit pas uniquement d'une application de réservation. Le système doit couvrir l'ensemble du cycle opérationnel d'utilisation des capsules, depuis la consultation de leur disponibilité jusqu'à la fin d'une session, en passant notamment par le paiement, l'autorisation d'accès et le suivi de leur état.

Le système est conçu autour de trois éléments principaux :
1. La plateforme centrale RAHTI : elle assure la gestion globale de l'activité, des clients, des stations, des capsules, des réservations, des paiements, des utilisateurs et des données d'exploitation.
2. La borne informatique locale RAHTI : elle constitue l'unité informatique locale de gestion et de communication installée dans une station. Elle assure l'intermédiation entre la plateforme centrale et les équipements électroniques des capsules de cette station.
3. Les capsules : ce sont les équipements physiques exploités par le système. Elles disposent de contrôleurs électroniques et d'interfaces matérielles permettant l'exécution des commandes prévues et la transmission des états et événements disponibles.
La borne locale n'est pas une interface destinée à être utilisée directement par le client. Elle n'est pas, par définition, une borne de paiement ou un kiosque de libre-service. Sa fonction principale est technique et opérationnelle. Lorsqu'un client demande une capsule directement sur place, son parcours se déroule soit avec l'assistance d'un opérateur, soit de manière autonome au moyen de son propre smartphone. La borne locale participe au traitement de la demande et peut générer le code personnel et le QR Code nécessaires à l'accès. En fonctionnement connecté, la plateforme centrale prend les décisions métier. En cas de coupure, la borne peut appliquer uniquement le processus local limité et préconfiguré par la plateforme centrale, dans les conditions décrites à la section 7.5.

Dans le déploiement pilote, le principe de référence est une borne locale pour une station équipée de quatre capsules. Elle devra pouvoir gérer les communications avec l'ensemble des capsules du site.

Cette organisation constitue le cadre conceptuel retenu. La répartition précise des traitements, des responsabilités et des mécanismes de communication sera définie dans les documents d'architecture et les spécifications techniques.
4. Objectifs du système logiciel
Le système RAHTI devra permettre :
- d'assurer la gestion centralisée des stations et des capsules ;
- de connaître la disponibilité et l'état opérationnel des capsules ;
- de gérer les réservations anticipées et les demandes de location sans réservation préalable ;
- de gérer les clients et leurs sessions d'utilisation ;
- d'appliquer les règles de tarification ;
- d'enregistrer et de suivre les paiements ;
- de contrôler les autorisations d'accès aux capsules ;
- de coordonner les échanges entre la plateforme centrale, la borne locale et les capsules ;
- d'organiser le suivi du nettoyage et de la maintenance ;
- de gérer les employés et les administrateurs ;
- de superviser l'exploitation locale et à distance ;
- de produire des statistiques et des rapports opérationnels et financiers.
Le système devra également être conçu pour accompagner l'évolution de l'activité, depuis une première installation pilote jusqu'à un réseau comprenant plusieurs stations.
5. Périmètre fonctionnel général
Les fonctionnalités du système sont regroupées en domaines fonctionnels.
5.1 Gestion des stations
Le système devra permettre de gérer les différents sites d'exploitation.

Chaque station devra disposer d'une identification propre et être rattachée à ses équipements, ses employés et ses données d'exploitation.

La gestion multi-stations devra permettre de distinguer les opérations locales tout en offrant une supervision centralisée.
5.2 Gestion des capsules
Le système devra permettre :
- d'enregistrer chaque capsule et de l'identifier de manière unique ;
- de l'associer à une station ;
- de connaître son état opérationnel ;
- de distinguer son état de disponibilité technique de sa disponibilité commerciale ;
- de suivre ses périodes d'utilisation ;
- d'enregistrer les indisponibilités déclarées par les utilisateurs autorisés, notamment en cas de nettoyage, de maintenance ou d'incident ;
- de consulter son historique d'exploitation.
La disponibilité technique décrit l'état réel de la capsule et de ses équipements, par exemple opérationnelle, en panne, en maintenance, en nettoyage ou déconnectée. La disponibilité commerciale décrit la possibilité de proposer la capsule à un client, compte tenu notamment des réservations, des sessions en cours et des indisponibilités déclarées.

La plateforme centrale détermine la disponibilité commerciale à partir des informations de réservation et de session, des états techniques transmis par la borne et des indisponibilités déclarées par les utilisateurs autorisés. La borne collecte et transmet les informations techniques disponibles.

La détection automatique de l'état des équipements dépendra des interfaces matérielles disponibles et sera précisée dans les spécifications spécialisées.
5.3 Gestion des clients
Le système devra gérer les seules informations opérationnelles nécessaires au suivi des demandes, des réservations, des paiements et des sessions d'utilisation.

Le système ne requiert ni ne collecte de données d'identification civile du client, notamment son nom, son prénom, une pièce d'identité, une adresse électronique ou un numéro de téléphone. Aucun compte client personnel n'est requis pour accéder au service. Le système doit pouvoir traiter une demande et suivre une session de manière anonyme, au moyen de références opérationnelles générées par RAHTI et permettant de rattacher entre elles les opérations nécessaires. Une référence de réservation peut notamment permettre au client de retrouver temporairement les informations relatives à sa demande, selon les modalités qui seront spécifiées.

Le système applique le principe de minimisation des données. Les données liées aux opérations, notamment les références et informations de transaction nécessaires au suivi financier, sont limitées à ce qui est nécessaire à leur finalité et traitées selon les obligations de conservation applicables. Les modalités détaillées de gestion des références, de protection et de conservation seront précisées dans les exigences fonctionnelles et de sécurité.
5.4 Gestion des réservations et des sessions
Le système devra prendre en charge deux principaux modes d'accès au service :
- Réservation préalable : le client réserve une capsule avant son arrivée sur le site.
- Accès sans réservation préalable : le client demande une capsule directement sur le site, selon les disponibilités.
Le système devra gérer les réservations, les périodes d'utilisation, le début et la fin des sessions ainsi que les situations d'annulation ou d'interruption.

Pour une demande effectuée directement sur place sans réservation préalable, le client suit l'un des deux parcours prévus : assistance par un opérateur ou démarche autonome au moyen de son propre smartphone. La borne locale assure le traitement informatique local nécessaire, mais ne constitue pas l'interface utilisateur du client.

Les règles détaillées de durée, de prolongation, de retard et de dépassement seront définies dans les spécifications fonctionnelles correspondantes.
5.5 Tarification et paiements
Le système devra permettre de gérer les règles tarifaires applicables aux services proposés.

Il devra également assurer le suivi des opérations financières liées aux réservations et aux sessions :
- montant attendu ;
- montant payé ;
- état du paiement ;
- référence de transaction, lorsqu'elle existe ;
- historique des opérations.
La plateforme centrale détermine les montants applicables, crée et suit les demandes de paiement, enregistre les résultats des transactions et assure le suivi des remboursements éventuels ainsi que le rapprochement des opérations financières.

Les paiements effectués directement sur place devront également être pris en compte et enregistrés dans le système. Un opérateur habilité peut assister le client ou effectuer les manipulations d'encaissement prévues ; cette intervention ne transfère pas à l'opérateur la qualité de payeur, qui demeure celle du client.

En fonctionnement dégradé, un paiement local ne peut être enregistré comme confirmé que si le moyen utilisé fournit une confirmation effective et vérifiable localement. Cela couvre notamment les espèces confirmées par l'opérateur habilité ou par un équipement automatisé. Un paiement électronique dont le résultat ne peut pas être établi de manière fiable reste en attente et ne permet pas de délivrer une autorisation d'accès. Dans tous les cas, l'accès reste conditionné à la confirmation effective du paiement intégral.

Les paiements électroniques, lorsqu'ils sont utilisés, pourront être traités par un prestataire externe. Les moyens de paiement, les prestataires éventuels et les mécanismes d'intégration seront déterminés dans la phase d'analyse des besoins et les documents spécialisés.
5.6 Gestion des accès
Le système devra assurer le contrôle logique des autorisations d'accès aux capsules.

Le principe d'accès client retenu repose sur l'utilisation d'un QR Code et d'un code personnel.

RAHTI devra pouvoir associer ces éléments à une autorisation d'accès correspondant à une réservation ou à une session valide.

En fonctionnement connecté, la plateforme centrale est responsable des décisions métier relatives aux réservations, aux paiements et aux droits d'utilisation.

La borne locale transmet les demandes et les autorisations d'accès entre la plateforme centrale et les équipements concernés de la capsule. Elle peut exécuter localement une autorisation préalablement reçue et encore valide lorsque la connexion Internet est interrompue, conformément aux règles du fonctionnement dégradé définies en section 7.5.

Lorsqu'un client demande une capsule directement sur place, sans réservation préalable, la borne locale peut générer le code personnel et le QR Code nécessaires au parcours d'accès dans le cadre du processus autorisé. En cas de coupure Internet, elle peut également produire une autorisation locale limitée pour cette demande, uniquement par application des règles et paramètres métier préalablement autorisés et encore valides, après vérification locale de la disponibilité et confirmation du paiement intégral.

La borne ne définit pas les règles commerciales, les tarifs ou les exceptions. En fonctionnement connecté, les décisions métier relèvent de la plateforme centrale. En fonctionnement dégradé, la borne applique strictement le processus local qui lui a été préalablement autorisé ; cette capacité encadrée ne lui confère aucun pouvoir discrétionnaire ni autonomie commerciale.

Les conditions précises d'autorisation d'une demande sur place, les données échangées avec la plateforme centrale et les modalités de génération et de vérification des éléments d'accès seront définies dans les spécifications fonctionnelles et dans le document consacré au contrôle des accès.
5.7 Gestion de la borne locale
La borne informatique locale RAHTI est un équipement informatique installé dans chaque station. Elle constitue le point de gestion et de communication local entre la plateforme centrale RAHTI et les capsules de cette station.

Elle n'est pas une interface destinée à être utilisée directement par le client et ne constitue pas une borne de paiement ou un kiosque de libre-service. Sa fonction principale est technique et opérationnelle. Pour une demande effectuée directement sur place, le client utilise soit le parcours assisté par un opérateur, soit son propre smartphone. La borne traite informatiquement la demande et peut générer le code personnel et le QR Code nécessaires à l'accès, sans devenir l'interface utilisateur du client.

Dans le déploiement pilote, le principe de référence est une borne locale pour une station équipée de quatre capsules. Elle devra pouvoir gérer les communications avec l'ensemble des capsules du site.

Ses responsabilités comprennent les fonctions suivantes.

a) Communication avec les capsules

La borne communique avec les contrôleurs électroniques des capsules par l'intermédiaire du réseau local de la station.

Elle reçoit les informations disponibles sur leur état opérationnel et transmet les commandes destinées à leur fonctionnement.

b) Communication avec la plateforme centrale

La borne assure la liaison entre les équipements locaux et la plateforme centrale RAHTI par Internet.

Elle transmet les états et événements collectés localement et reçoit les informations et commandes nécessaires à l'exploitation.

c) Coordination locale

La borne organise les échanges entre les capsules et la plateforme centrale. Elle assure le suivi technique de la disponibilité des équipements et signale les interruptions de communication ou les anomalies détectées.

d) Gestion des demandes et des autorisations d'accès

En fonctionnement connecté, la borne transmet les demandes et les autorisations d'accès entre la plateforme centrale et les équipements concernés de la capsule. La plateforme centrale conserve la responsabilité des décisions métier.

Lorsque la connexion Internet est interrompue, la borne peut exécuter les autorisations préalablement reçues et encore valides, dans les conditions définies en section 7.5.

La borne peut également traiter une nouvelle demande présentée sur la station sans réservation préalable, mais uniquement dans le cadre d'un processus local de fonctionnement dégradé préalablement défini et autorisé par la plateforme centrale. Les règles et paramètres nécessaires doivent avoir été mis à disposition de la borne avant la coupure et rester valides. La demande doit être introduite par le parcours assisté par un opérateur ou par le smartphone du client ; la borne ne constitue pas une interface client.

Le traitement local est limité à la vérification des ressources et disponibilités locales, en tenant compte des réservations centrales confirmées avant la coupure et toujours valides, à l'enregistrement de la demande, à l'affectation d'une capsule selon les règles préconfigurées et à la prise en compte d'un paiement dont la confirmation peut être établie localement. La borne ne peut produire l'autorisation locale et générer les éléments d'accès correspondants qu'après confirmation effective du paiement intégral. Si une condition ne peut pas être vérifiée localement, la demande ne peut pas donner lieu à une autorisation d'accès.

Cette capacité constitue l'application locale et strictement encadrée de règles préalablement autorisées. Elle ne permet pas à la borne de créer ou modifier des règles métier, des tarifs, des exceptions ou des autorisations discrétionnaires. Toute demande et toute opération effectuée en mode dégradé doivent être identifiées, horodatées et conservées pour synchronisation et rapprochement dès le rétablissement de la connexion.

e) Conservation et synchronisation des événements

La borne doit conserver temporairement tous les événements locaux qui n'ont pas encore été transmis à la plateforme centrale, ainsi qu'un état local complet et à jour de la station.

Dès le rétablissement de la connexion Internet, elle transmet automatiquement à la plateforme centrale l'ensemble des événements intervenus depuis la coupure et l'état actuel complet de la station. La plateforme centrale intègre les événements, actualise l'état de la station et le réconcilie avec les réservations et opérations centrales qui existaient avant la coupure. La station ne redevient éligible aux nouvelles réservations à distance qu'après confirmation de la synchronisation et de la réconciliation.

f) Gestion du fonctionnement dégradé

En cas de perte de connexion Internet, la borne continue de communiquer avec les capsules sur le réseau local et applique les règles du fonctionnement dégradé contrôlé.

Elle permet notamment :
- la continuité des sessions déjà commencées ;
- l'exécution des autorisations d'accès préalablement reçues et encore valides ;
- le traitement de demandes présentées sur la station sans réservation préalable, selon l'un des parcours prévus (assistance par un opérateur ou smartphone du client), lorsque le processus local préconfiguré le permet et que toutes ses conditions sont vérifiables localement, notamment la disponibilité de la capsule et la confirmation effective du paiement intégral.
Elle suspend les opérations qui ne relèvent pas de ce processus local strictement encadré et qui nécessitent une nouvelle décision ou une vérification indisponible de la plateforme centrale. Aucune réservation à distance ne peut être confirmée pour une station qui est considérée comme injoignable par la plateforme centrale.

g) Limites de responsabilité

La borne locale :
- ne remplace pas la plateforme centrale pour la gestion globale de l'activité ;
- ne définit ni ne modifie les règles métier, les tarifs, les limites du fonctionnement dégradé ou les exceptions commerciales ;
- ne prend pas de décisions commerciales discrétionnaires ; en mode dégradé, elle applique uniquement le processus local préalablement autorisé et ses paramètres encore valides ;
- ne définit pas les comptes clients et ne dispose pas d'une autonomie de gestion des paiements, même si elle peut enregistrer localement la confirmation vérifiable d'un paiement et les opérations correspondantes en mode dégradé ;
- ne constitue pas le contrôleur électronique des mécanismes physiques des capsules ;
- n'assure pas directement les fonctions de sécurité physique des installations ;
- ne constitue pas une interface client, une borne de paiement ou un kiosque de libre-service.
Sa configuration matérielle, son système d'exploitation, ses capacités locales et ses mécanismes de communication seront définis dans les documents techniques correspondants.
5.8 Gestion du nettoyage et de la maintenance
Le système devra permettre de suivre les opérations nécessaires au maintien des capsules en état d'exploitation.

Cela comprend notamment :
- le suivi des besoins de nettoyage ;
- l'enregistrement des interventions de nettoyage ;
- la gestion des indisponibilités correspondantes ;
- le suivi des incidents techniques ;
- l'enregistrement des interventions de maintenance ;
- la remise en disponibilité après intervention autorisée.
RAHTI assure le suivi informatique de ces opérations. Il ne réalise pas matériellement le nettoyage ni les interventions techniques.
5.9 Gestion des employés et des administrateurs
Le système devra permettre de gérer les personnes autorisées à intervenir sur l'exploitation.

Les utilisateurs devront être identifiés et authentifiés. Le système devra organiser leurs accès selon leurs responsabilités, leurs rôles et les permissions qui leur sont attribués. Les accès devront être limités aux stations et aux fonctions autorisées.

Les opérations réalisées par les utilisateurs devront être traçables et associées à l'utilisateur concerné.

Les catégories, rôles, permissions, règles de délégation et modalités d'authentification seront définis dans les exigences fonctionnelles et de sécurité.
5.10 Supervision et rapports
Le système devra fournir une visibilité sur l'activité et l'état des installations.

Il devra permettre notamment :
- la consultation de la disponibilité des capsules ;
- le suivi des sessions en cours ;
- la détection des situations nécessitant une intervention ;
- la consultation de l'activité par station ;
- le suivi des réservations et des paiements ;
- la production de statistiques d'utilisation ;
- la production de rapports opérationnels et financiers.
La définition des indicateurs et des formats de rapport sera traitée ultérieurement.
6. Périmètre matériel et informatique
Le système logiciel RAHTI devra interagir avec les éléments matériels nécessaires à son exploitation.

Le périmètre informatique comprend les éléments suivants :
Élément	Rôle dans le système	Statut
Plateforme centrale RAHTI	Gestion globale de l'activité et supervision multi-stations	Inclus
Borne informatique locale RAHTI	Gestion technique locale, communication avec les capsules et liaison avec la plateforme centrale	Inclus
Contrôleurs électroniques des capsules	Exécution des commandes et remontée des états et événements disponibles	Inclus dans le périmètre d'intégration
Interfaces de contrôle et de détection des capsules	Permettent au logiciel d'interagir avec les équipements physiques	À spécifier
Réseau local de la station	Communication entre la borne et les capsules	Inclus dans le principe architectural
Connexion Internet de la borne	Communication entre la borne locale et la plateforme centrale	Inclus dans le principe architectural
Interface client d'accès (lecture du QR Code et saisie du code personnel)	Permet au client de présenter ses éléments d'accès ; son emplacement physique et son organisation restent à définir	Emplacement et équipement à définir
Terminaux du personnel et des intervenants habilités	Accès aux fonctions de gestion selon leurs droits et assistance au client lorsque nécessaire	Inclus dans le périmètre fonctionnel
Interface client	Accès aux fonctions destinées au client, notamment depuis son propre smartphone pour le parcours autonome	Inclus dans le périmètre fonctionnel ; modalités à spécifier
Le principe retenu est que les capsules communiquent avec la borne locale par le réseau de la station. Elles ne nécessitent pas individuellement une connexion Internet directe pour communiquer avec la plateforme centrale.

La borne informatique locale, l'interface client d'accès et les contrôleurs électroniques des capsules constituent trois fonctions distinctes. Le présent document ne fixe pas leur organisation physique définitive : l'emplacement et l'équipement de l'interface client restent à définir.

La borne constitue le point de communication entre le réseau local des capsules et le système central. Elle n'est pas l'interface utilisateur du client : les parcours numériques destinés au client sont accessibles depuis son propre smartphone, tandis que le parcours assisté est réalisé avec un opérateur au moyen des outils qui lui sont destinés.

La borne est un équipement informatique local installé sur le site. Elle ne désigne pas nécessairement une machine de paiement ou un simple écran de consultation.

Sa configuration matérielle, son système d'exploitation et ses interfaces devront être définis lors de la conception technique.

Les équipements électroniques intégrés aux capsules devront être compatibles avec les fonctions de communication et de contrôle prévues par le système.

Les protocoles, les ports, les équipements réseau et les mécanismes de sécurité restent à définir dans les documents d'architecture et les spécifications techniques.
7. Architecture opérationnelle dans le périmètre
Le fonctionnement global du système repose sur trois niveaux complémentaires : central, local et équipements des capsules.
7.1 Niveau central : plateforme RAHTI
La plateforme centrale est responsable de la gestion globale de l'activité et demeure la référence centrale pour la définition des règles métier, des tarifs et des paramètres autorisant les traitements locaux en mode dégradé.

En fonctionnement connecté, elle assure notamment :
- la gestion des stations et des capsules ;
- la gestion des clients ;
- la gestion des réservations et des sessions ;
- la gestion des tarifs et des paiements ;
- la gestion des autorisations d'accès ;
- la détermination de la disponibilité commerciale des capsules à partir des informations disponibles ;
- la gestion des utilisateurs, de leurs rôles et de leurs permissions ;
- la détermination des montants, le suivi des paiements et le suivi des opérations financières ;
- la supervision générale des installations ;
- la centralisation des données opérationnelles et financières.
En cas de coupure, les traitements locaux autorisés restent limités à l'application de règles et paramètres préalablement diffusés par la plateforme centrale.
7.2 Niveau local : borne RAHTI
La borne locale assure la gestion technique des communications et des opérations locales nécessitant une interaction avec les capsules.

Elle communique avec les contrôleurs électroniques des capsules sur le réseau local de la station.

Elle communique avec la plateforme centrale par Internet.

Elle assure notamment :
- la transmission des commandes autorisées ;
- la collecte des états et événements techniques des capsules et leur remontée vers le système central ;
- la transmission des informations nécessaires à la détermination de la disponibilité commerciale par la plateforme centrale ;
- la génération du code personnel et du QR Code pour une demande de capsule directement sur place, dans le cadre du processus autorisé selon les règles métier de la plateforme centrale ;
- l'exécution locale des autorisations préalablement reçues et encore valides lorsque les conditions du fonctionnement dégradé sont réunies ;
- lorsque la connexion centrale est interrompue, le traitement limité des demandes sur place et la production d'une autorisation locale uniquement dans les conditions prévues à la section 7.5 ;
- la conservation temporaire des événements et de l'état local complet qui ne peuvent pas être transmis immédiatement.
Dans le pilote, le principe de référence est qu'une borne locale gère les quatre capsules de la station.

La borne ne définit ni ne modifie les règles métier. En fonctionnement connecté, les décisions métier relèvent de la plateforme centrale. En fonctionnement dégradé, la borne applique uniquement le processus local préautorisé et ses paramètres encore valides, sans pouvoir discrétionnaire ni autonomie commerciale.
7.3 Niveau des capsules : équipements physiques
Chaque capsule dispose de contrôleurs électroniques et d'interfaces matérielles permettant l'exécution des fonctions prévues par le système.

Ces équipements communiquent avec la borne locale.

Ils sont responsables de l'exécution physique des commandes reçues, dans les limites de leurs capacités matérielles, et de la transmission des états et événements disponibles.

Les équipements des capsules ne sont pas considérés comme des serveurs directement connectés à Internet dans l'architecture de référence.

Leurs interfaces de communication, leurs capacités de détection et leurs fonctions de commande seront définies avec les spécifications matérielles et techniques.
7.4 Répartition des responsabilités et circulation des informations
La répartition générale des responsabilités est la suivante :
Opération	Responsable principal
Définition des règles métier, tarifs et paramètres du mode dégradé	Plateforme centrale
Décision de réservation et d'attribution en fonctionnement connecté	Plateforme centrale
Traitement local d'une demande sur place pendant une coupure centrale	Borne et moyens locaux, dans les limites du processus préconfiguré et autorisé par la plateforme centrale
Détermination de la disponibilité commerciale en fonctionnement connecté	Plateforme centrale
Vérification locale des ressources et disponibilités pour une demande autorisée en mode dégradé	Borne locale, à partir de l'état local disponible
Collecte et transmission de l'état technique d'une capsule	Borne locale, à partir des informations des équipements
Détermination des tarifs et montants applicables	Plateforme centrale ; application des paramètres préconfigurés par la borne en mode dégradé
Traitement d'un paiement électronique	Prestataire de paiement éventuel
Confirmation et enregistrement local d'un paiement pendant une coupure	Moyen de paiement et équipement automatisé ou opérateur habilité fournissant une confirmation vérifiable ; enregistrement par les moyens locaux RAHTI
Suivi central des paiements et rapprochement financier	Plateforme centrale après réception des données locales
Détermination du droit d'accès en fonctionnement connecté	Plateforme centrale
Production d'une autorisation locale en mode dégradé	Borne locale, uniquement après vérification de toutes les conditions préconfigurées et confirmation du paiement intégral
Génération locale du code personnel et du QR Code pour une demande sur place	Borne locale, dans le cadre du processus autorisé par la plateforme centrale
Transmission d'une autorisation vers une capsule	Borne locale
Exécution physique d'une commande autorisée	Électronique de la capsule
Transmission de l'état d'une capsule	Électronique de la capsule vers la borne
Remontée des événements vers le système central	Borne locale
Supervision globale	Plateforme centrale
Conservation temporaire des événements non transmis	Borne locale
Synchronisation des événements après rétablissement de la connexion	Borne locale et plateforme centrale
La borne locale joue donc un rôle d'intermédiaire informatique et de coordination technique. En fonctionnement connecté, elle ne se substitue pas à la plateforme centrale pour les décisions métier. En fonctionnement dégradé, elle applique uniquement les règles et limites préalablement autorisées par la plateforme centrale, sans pouvoir discrétionnaire. Elle ne se substitue pas aux équipements électroniques pour l'exécution physique.
7.5 Fonctionnement dégradé en cas de coupure Internet
Le système RAHTI devra pouvoir maintenir une continuité opérationnelle limitée lorsque la connexion Internet entre la borne locale et la plateforme centrale est interrompue.

Le principe retenu est celui d'un fonctionnement dégradé contrôlé.

La borne locale ne devient pas un système de gestion autonome. Elle peut poursuivre les opérations locales déjà autorisées et traiter certaines nouvelles demandes effectuées sur place, mais uniquement par application des règles métier et paramètres préalablement définis et autorisés par la plateforme centrale, mis à disposition localement avant la coupure et encore valides. Cette capacité locale est limitée aux moyens réellement disponibles et aux conditions qui peuvent être vérifiées localement.
7.5.1 Opérations autorisées pendant la coupure
Pendant une interruption de la connexion Internet :
- les sessions déjà commencées continuent leur fonctionnement ;
- les fins de session peuvent être enregistrées localement ;
- les réservations centrales confirmées avant la coupure et encore valides restent prises en compte localement ;
- les autorisations d'accès préalablement reçues et encore valides peuvent être exécutées localement ;
- certaines demandes présentées sur la station, sans réservation préalable, peuvent être traitées selon le processus local préconfiguré, soit avec l'assistance d'un opérateur, soit au moyen du smartphone du client lorsque celui-ci peut communiquer avec les services locaux ; la disponibilité doit être vérifiée et le paiement intégral doit être effectivement confirmé localement avant toute autorisation d'accès ;
- la borne continue de communiquer avec les capsules sur le réseau local ;
- les états et événements disponibles continuent d'être collectés ;
- les événements non transmis sont conservés localement en attente de synchronisation.
7.5.2 Opérations suspendues pendant la coupure
En l'absence de connexion avec la plateforme centrale :
- aucune nouvelle réservation à distance ne peut être confirmée pour la station concernée ;
- aucune demande sur place ne peut être traitée si elle ne respecte pas intégralement le processus local préconfiguré ou si l'une de ses conditions ne peut pas être vérifiée localement ;
- aucun paiement dont la confirmation effective ne peut pas être vérifiée localement ne peut être considéré comme payé ; un paiement électronique dont le résultat demeure incertain reste en attente et ne déclenche aucune autorisation d'accès ;
- aucune prolongation nécessitant une nouvelle autorisation de la plateforme centrale ne peut être accordée pendant la coupure.
Une demande présentée sur la station, sans réservation préalable, n'est donc pas interdite par principe pendant la coupure. Elle ne peut être traitée que dans les limites du processus local autorisé décrit en section 7.5.1. La borne ne peut ni déroger à ces règles, ni étendre leur champ d'application, ni accorder une prolongation qui nécessiterait une nouvelle autorisation centrale.
7.5.3 Exécution des autorisations préalables
Une autorisation d'accès préalablement transmise à la borne peut être exécutée sans connexion Internet, sous réserve que :
- son origine et son intégrité puissent être vérifiées ;
- elle corresponde à la capsule concernée ;
- sa période de validité ne soit pas dépassée ;
- elle n'ait pas déjà été consommée ou invalidée selon les informations dont dispose la borne.
Pour une nouvelle demande locale, la vérification de disponibilité doit également tenir compte des réservations centrales confirmées avant la coupure et encore valides, ainsi que de toutes les affectations et sessions enregistrées localement. Si l'état nécessaire à cette vérification n'est pas disponible ou fiable, aucune nouvelle affectation ne peut être confirmée.

La borne exécute les autorisations valides préalablement transmises par la plateforme centrale. Elle peut également produire une autorisation locale limitée pour une nouvelle demande sur place admise par le processus dégradé préconfiguré. Cette autorisation résulte exclusivement de l'application des règles et paramètres préalablement autorisés et encore valides ; elle ne constitue pas une décision discrétionnaire de la borne. Elle est conditionnée à la vérification de la disponibilité de la capsule et à la confirmation effective du paiement intégral avant l'accès. Elle doit être identifiée comme une autorisation produite en mode dégradé, enregistrée avec ses événements associés et synchronisée dès le rétablissement de la connexion.

Chaque autorisation d'accès destinée à être exécutée localement doit comporter une période de validité vérifiable par la borne. La borne doit disposer d'une référence temporelle suffisamment fiable pour contrôler cette période et horodater les événements générés pendant la coupure. Les mécanismes permettant de garantir cette référence temporelle restent à définir.

Les mécanismes techniques de vérification, d'expiration et de prévention des utilisations multiples seront définis dans les spécifications spécialisées.
7.5.4 Conservation et synchronisation des événements
Pendant la coupure, la borne conserve tous les événements générés localement, notamment :
- les demandes, réservations et affectations locales ;
- les confirmations et opérations de paiement locales ;
- les autorisations d'accès produites et les accès accordés ;
- les débuts et fins de session ;
- les changements d'état des capsules ;
- les événements techniques et les anomalies détectées.
Elle conserve également un état local complet et à jour de la station. Pendant la coupure, la plateforme centrale conserve le dernier état connu de la station, la marque temporairement injoignable et la retire des disponibilités proposées aux réservations à distance. Dès le rétablissement de la connexion Internet, la borne transmet automatiquement à la plateforme centrale tous les événements intervenus depuis la coupure ainsi que cet état complet. La plateforme centrale intègre les événements, actualise l'état et le réconcilie avec les réservations et opérations centrales antérieures à la coupure. La station ne redevient éligible aux nouvelles réservations à distance qu'après confirmation de la synchronisation et de la réconciliation.

Le mécanisme de synchronisation devra préserver la traçabilité et l'origine des événements, traiter les transmissions répétées ou interrompues, signaler les données manquantes et éviter toute prise en compte en double.
7.5.5 Sécurité des personnes
Une interruption de la connexion Internet ou une défaillance de la plateforme centrale ne devra pas empêcher un occupant de sortir de sa capsule.

La possibilité de sortie doit être garantie par les dispositifs physiques appropriés, indépendamment de la disponibilité du système informatique RAHTI.

Les mécanismes matériels correspondants ne relèvent pas de la seule responsabilité du logiciel.
7.5.6 Limites du fonctionnement dégradé
Le fonctionnement dégradé ne constitue pas un mode d'exploitation autonome permanent.

Il permet de maintenir certaines opérations déjà autorisées et, dans les limites strictes décrites ci-dessus, de traiter certaines demandes présentées sur la station au moyen de règles préconfigurées et de vérifications réalisables localement. Les demandes locales suivent le parcours assisté par un opérateur ou le parcours autonome par smartphone ; la borne ne devient pas une interface client. Le mode dégradé ne permet pas à la borne de fonctionner comme une plateforme commerciale autonome. Toutes les opérations réalisées pendant la coupure ainsi que l'état local complet de la station doivent être conservés pour synchronisation et réconciliation avec la plateforme centrale. La station ne peut être réouverte aux réservations à distance qu'après confirmation de cette synchronisation et de cette réconciliation.

Les conditions de déclenchement, la durée maximale, les mécanismes de reprise et les procédures de traitement des incidents seront précisés dans les documents d'architecture et les spécifications techniques.
7.6 Défaillance de la borne locale et perte de communication locale
La coupure de la connexion Internet entre la borne et la plateforme centrale, la perte de communication entre la borne et une capsule et la défaillance de la borne locale constituent des situations distinctes. Elles devront être détectées, traitées et documentées séparément.

En cas de défaillance de la borne locale, aucune nouvelle opération nécessitant son intervention ne pourra être engagée tant que la borne n'est pas de nouveau disponible. L'indisponibilité de la borne devra pouvoir être constatée par la plateforme centrale lorsque l'absence de communication le permet. Le mécanisme de détection et de signalement sera défini dans les spécifications techniques. Si la borne redevient opérationnelle, elle devra transmettre les informations de reprise et les événements locaux encore disponibles selon la procédure de synchronisation prévue.

Le comportement des sessions déjà commencées lors d'une défaillance de la borne devra être défini dans les spécifications techniques. La sécurité des occupants et la possibilité de sortir d'une capsule devront rester indépendantes du fonctionnement de la borne et du logiciel RAHTI.

Une procédure de reprise après réparation ou remplacement de la borne devra être définie. Elle devra notamment traiter la préservation des données locales disponibles, leur synchronisation avec la plateforme centrale et la reprise contrôlée des opérations.

Les comportements détaillés en cas de perte de communication avec une capsule, de défaillance de la borne et de reprise après incident restent à spécifier.
8. Acteurs concernés
Le système devra prendre en compte plusieurs catégories d'acteurs.
Famille	Acteur	Rôle général
Client	Client	Consulte le service, réserve ou utilise une capsule et effectue son paiement
Exploitation locale	Employé de station	Participe aux opérations locales d'exploitation
Exploitation locale	Responsable de station	Supervise l'activité et les opérations de son site
Exploitation locale	Agent de nettoyage	Effectue les opérations de nettoyage et met à jour leur suivi
Exploitation locale	Technicien de maintenance	Intervient sur les équipements et renseigne les opérations de maintenance
Administration et supervision centrale	Administrateur central	Administre le système et supervise l'ensemble des stations
Administration et supervision centrale	Responsable d'exploitation	Suit les performances et l'activité du réseau
Système externe (hors familles d'utilisateurs)	Système de paiement externe	Participe au traitement des paiements lorsqu'un prestataire est utilisé
Les trois premières familles regroupent les utilisateurs du système. Le système de paiement externe est un acteur technique externe et ne constitue pas une catégorie d'utilisateur. Cette liste ne constitue pas encore un modèle définitif des rôles et permissions.

Les utilisateurs devront être identifiés et authentifiés. Leurs rôles et permissions devront limiter l'accès aux stations et aux fonctions correspondant à leurs responsabilités. Les opérations effectuées devront être traçables.

Le modèle détaillé des rôles, permissions et règles d'accès sera défini dans les exigences fonctionnelles et de sécurité.
9. Périmètre du déploiement initial et évolution
9.1 Installation pilote
Le premier déploiement de RAHTI est prévu sous forme d'une installation pilote comprenant quatre capsules individuelles de repos.

Le contexte d'implantation visé est une station-service Naftal située sur l'autoroute Est-Ouest, en Algérie.

L'installation physique envisagée est extérieure, sous un abri.

Le système logiciel devra être conçu pour gérer cette première installation dans des conditions réelles d'exploitation.

Le choix de quatre capsules définit le périmètre initial du pilote. Il ne constitue pas une limite architecturale du système.
9.2 Évolution multi-stations
Dès sa conception, RAHTI devra prendre en compte la possibilité de gérer plusieurs stations.

L'architecture ne devra donc pas être construite autour d'une seule installation fixe.

Le système devra permettre l'ajout progressif de nouvelles stations et de nouvelles capsules, sans nécessiter une refonte fondamentale de son organisation.
9.3 Évolution à l'échelle nationale
L'objectif à long terme est de permettre l'exploitation d'un réseau national de capsules.

Le présent document ne fixe ni le nombre final de stations, ni le calendrier d'expansion, ni les capacités quantitatives définitives.

Ces éléments seront précisés en fonction du développement de l'activité et des contraintes techniques et opérationnelles.
10. Éléments explicitement exclus du périmètre logiciel
RAHTI est un système de gestion et de supervision informatique. Il ne constitue pas un système de conception, de fabrication ou de construction des installations physiques.

Les éléments suivants ne relèvent donc pas directement du périmètre de développement logiciel :
- la conception architecturale et mécanique des capsules ;
- la fabrication et l'assemblage des capsules ;
- la conception des installations électriques ;
- la conception des systèmes de ventilation et de climatisation ;
- la construction de l'abri et des infrastructures physiques ;
- l'aménagement général de la station-service ;
- la réalisation matérielle des opérations de nettoyage ;
- l'exécution physique des interventions de maintenance ;
- la gestion commerciale de la relation avec l'exploitant de la station, en tant que processus contractuel indépendant du logiciel.
Cette exclusion ne signifie pas que RAHTI ne devra jamais échanger d'informations avec certains équipements physiques.

Le système pourra notamment recevoir des états ou événements provenant des équipements lorsque les interfaces nécessaires seront définies et validées.
10.1 Limite concernant la sécurité physique
RAHTI pourra participer au contrôle logique des autorisations d'accès et au suivi des événements associés.

La possibilité pour un occupant de sortir de sa capsule ne devra dépendre ni de la connexion Internet, ni de la plateforme centrale, ni de la borne locale, ni du fonctionnement du logiciel RAHTI. Cette exigence devra être satisfaite par les dispositifs physiques appropriés.

Il ne devra toutefois pas être considéré comme un substitut aux dispositifs matériels et systèmes certifiés de sécurité des personnes et des installations.

Les systèmes de sécurité physique, de protection incendie et de protection électrique relèvent de conceptions spécialisées distinctes.

Toute éventuelle intégration informatique avec ces systèmes devra faire l'objet d'une étude et d'une spécification dédiées.
11. Dépendances externes
Certaines fonctions de RAHTI dépendront de services ou d'infrastructures externes.

Les principales dépendances identifiées sont :
Dépendance	Utilité pour RAHTI	État
Connexion Internet	Communication entre les installations locales et la plateforme centrale	À préciser
Prestataire de paiement	Traitement des paiements électroniques, si retenu	À sélectionner
Infrastructure réseau locale	Communication entre la borne et les équipements des capsules	À spécifier
Fournisseur des équipements électroniques	Mise à disposition des interfaces nécessaires au pilotage des capsules	À déterminer
Services de notification	Transmission éventuelle de confirmations et d'informations aux clients	À étudier
Infrastructure d'hébergement	Hébergement de la plateforme centrale et des données	À définir
Le système devra être conçu en tenant compte de ces dépendances.

Leur disponibilité, leurs conditions d'utilisation et leurs mécanismes d'intégration devront être examinés dans les documents spécialisés.
12. Contraintes générales de conception
Le développement du système devra respecter les principes suivants :
1. Séparation des responsabilités : la plateforme centrale, la borne locale et les équipements des capsules devront avoir des responsabilités clairement définies.
2. Évolutivité : l'architecture devra permettre le passage du pilote à plusieurs stations.
3. Traçabilité : les réservations, paiements, autorisations d'accès et opérations d'exploitation devront être traçables.
4. Contrôle des accès : les fonctions administratives et opérationnelles devront être protégées par des droits adaptés.
5. Fiabilité opérationnelle : le système devra prendre en compte les interruptions de communication et les incidents affectant les équipements.
6. Sécurité des données : les informations des clients et les données opérationnelles devront être protégées.
7. Maintenabilité : les composants devront pouvoir évoluer et être maintenus sans remettre en cause inutilement l'ensemble du système.
8. Continuité opérationnelle contrôlée : une interruption de la connexion Internet ne devra pas interrompre brutalement les sessions déjà commencées ni empêcher l'exécution des autorisations préalablement reçues et encore valides, dans les limites du fonctionnement dégradé défini en section 7.5.
9. Distinction des disponibilités : la disponibilité technique d'une capsule devra rester distincte de sa disponibilité commerciale.
10. Résilience locale : les conséquences d'une coupure Internet, d'une perte de communication avec une capsule et d'une défaillance de la borne devront être traitées distinctement. La reprise devra préserver la traçabilité des événements.
11. Référence temporelle : les autorisations exécutables localement et les événements enregistrés pendant une coupure devront pouvoir être vérifiés et horodatés à partir d'une référence temporelle suffisamment fiable.
12. Gestion des identités et des permissions : les utilisateurs devront être identifiés et authentifiés ; leurs accès devront être limités à leurs responsabilités et leurs opérations devront être traçables.
Ces principes constituent des orientations de cadrage. Leurs exigences mesurables seront définies dans le document consacré aux exigences non fonctionnelles.
13. Hypothèses et points restant à préciser
Les sujets suivants ne sont pas définitivement arrêtés à ce stade.
Référence	Sujet	État
S01	Protocoles de communication entre la borne locale et les capsules	OUVERT
S02	Protocoles et mécanismes de communication entre la borne et la plateforme centrale	OUVERT
S03	Fonctionnement local en cas de perte de connexion Internet	PRINCIPE VALIDÉ — DÉTAILS TECHNIQUES À SPÉCIFIER
S04	Caractéristiques matérielles et système d'exploitation de la borne	OUVERT
S05	Interfaces électroniques disponibles dans les capsules	OUVERT
S06	Détail du fonctionnement du QR Code et du code personnel	À spécifier
S07	Moyens de paiement et prestataires éventuels	OUVERT
S08	Règles détaillées de tarification et de facturation	À spécifier
S09	Gestion des prolongations, retards et interruptions de sessions	À spécifier
S10	Gestion des références opérationnelles anonymes et des données nécessaires au suivi des demandes, réservations, paiements et sessions	Modalités détaillées à spécifier
S11	Modèle des rôles et permissions de l'ensemble des catégories d'utilisateurs	À spécifier
S12	Indicateurs opérationnels et financiers	À spécifier
S13	Politique de sauvegarde, de conservation et de restauration des données	À spécifier
S14	Processus d'autorisation d'une demande sur place et génération locale du code personnel et du QR Code	À spécifier
S15	Période de validité des autorisations et référence temporelle locale de la borne	À spécifier
S16	Défaillance de la borne locale, perte de communication avec une capsule et procédures de reprise	À spécifier
S17	Modalités d'authentification et règles de traçabilité des utilisateurs	À spécifier
Le principe du fonctionnement dégradé, y compris le traitement limité de demandes sur place selon des règles préalablement autorisées et un paiement intégral confirmé localement, est retenu. Les conditions techniques de son déclenchement, la validité et le renouvellement des paramètres locaux, les moyens de paiement effectivement confirmables, les durées de validité des autorisations, la référence temporelle locale, les mécanismes de synchronisation et les procédures de reprise restent à définir.

Les distinctions entre disponibilité technique et disponibilité commerciale, ainsi qu'entre coupure Internet, perte de communication locale et défaillance de la borne, sont retenues au niveau du cadrage. La procédure de synchronisation et de réconciliation avant le retour d'une station dans les disponibilités de réservation à distance devra être spécifiée.

Ces points seront traités dans les documents fonctionnels, architecturaux et techniques correspondants.

Leur présence dans le présent tableau ne constitue pas une validation implicite d'une solution particulière.
14. Principes de maîtrise du périmètre
Le périmètre défini dans ce document constitue la référence pour les phases ultérieures du projet.

Toute nouvelle fonctionnalité, modification importante ou extension devra être examinée afin de déterminer :
- son utilité pour les objectifs du projet ;
- son appartenance au périmètre logiciel ;
- ses conséquences sur l'architecture ;
- ses dépendances matérielles ou externes ;
- ses conséquences sur les autres documents de référence.
Une évolution du périmètre devra être documentée et validée avant son intégration dans les spécifications correspondantes.

La validation d'un document spécialisé ne devra pas être considérée comme une autorisation implicite de modifier les décisions de cadrage déjà validées.
15. Conditions de validation du document
Le document sera considéré comme validé lorsque les éléments suivants auront été examinés et acceptés :
- la définition générale du système RAHTI ;
- les domaines fonctionnels inclus dans le périmètre ;
- la distinction entre disponibilité technique et disponibilité commerciale des capsules ;
- les acteurs concernés, leurs familles fonctionnelles et le principe d'identification, d'authentification et de gestion des permissions ;
- les éléments matériels et informatiques avec lesquels le système doit interagir ;
- l'organisation générale entre plateforme centrale, borne locale et capsules ;
- le rôle et les responsabilités de la borne informatique locale, y compris sa participation au parcours des demandes sur place et à la génération des éléments d'accès ;
- la répartition des responsabilités relatives aux paiements et aux opérations financières ;
- le principe de fonctionnement dégradé en cas de coupure Internet ;
- les principes de traitement des défaillances de la borne et des communications locales ;
- l'indépendance de la sortie des occupants vis-à-vis du système informatique ;
- le périmètre du déploiement pilote ;
- les perspectives d'évolution multi-stations ;
- les exclusions du périmètre logiciel ;
- les dépendances externes et les points restant à spécifier.
La validation de ce document établira le périmètre de référence du projet. Elle ne signifiera pas que toutes les fonctionnalités et solutions techniques sont déjà spécifiées ou définitivement validées.
16. Historique des versions
Version	Date	Description	Statut
0.1	19/12/2026	Première rédaction du périmètre général du projet RAHTI, précisant le rôle de la borne locale et le principe de fonctionnement dégradé en cas de coupure Internet	DRAFT — EN REVUE
0.2	19/12/2026	Intégration des décisions issues de la revue globale : distinction des disponibilités, parcours des demandes sur place, génération locale des éléments d'accès, fonctionnement dégradé, défaillance de la borne, paiements, gestion des utilisateurs et clarification des responsabilités	DRAFT — EN REVUE
1.0	19/12/2026	Revue finale, clarification du traitement de l'indisponibilité de la borne locale et distinction entre le périmètre des rôles/permissions et les modalités d'authentification/traçabilité ; validation du périmètre	VALIDATED
1.1	21/12/2026	Révision ciblée et corrections de cohérence : encadrement du traitement local des demandes hors connexion, confirmation des paiements, réconciliation complète après reconnexion, clarification des parcours client et alignement de la gestion anonyme sur les règles métier validées ; validation de la version 1.1	VALIDATED
17. État de validation
Élément	Valeur
Version	1.1
Statut	VALIDATED
Revue globale	Revue ciblée effectuée ; corrections intégrées
Validation du périmètre	VALIDATED
Date de validation	21/12/2026
La version 1.1 du présent document est validée le 21/12/2026 et constitue désormais la référence officielle du périmètre du projet RAHTI. La version 1.0 demeure conservée comme version historique précédemment validée ; elle n'est plus la référence courante. La validation de la version 1.1 porte sur le cadrage et les responsabilités du système, sans signifier que les paramètres ou solutions techniques identifiés comme restant à préciser sont déjà spécifiés.
