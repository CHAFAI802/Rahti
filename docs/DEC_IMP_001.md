# DEC-IMP-001 — Choix du style architectural de la plateforme centrale RAHTI

| Métadonnée | Valeur |
|---|---|
| Identifiant | DEC-IMP-001 |
| Version | 1.0 |
| Statut | **VALIDATED** |
| Date de décision | 29/12/2026 |
| Domaine | Architecture logicielle — plateforme centrale RAHTI |

## 1. Objet

La présente décision fixe le style architectural retenu pour construire et faire évoluer la plateforme logicielle centrale RAHTI.

Elle tranche le choix entre une application monolithique, une architecture distribuée en microservices dès le départ et une approche hybride. Elle fixe le principe d'organisation du cœur métier central, sans définir les technologies ni la conception détaillée de ses composants.

## 2. Décision validée

**RAHTI adopte une architecture hybride : le cœur métier de la plateforme centrale est construit sous la forme d'un monolithe modulaire, complété par des unités d'exécution séparées lorsque la nature d'un traitement le nécessite.**

Le choix implique les orientations suivantes :

1. Le cœur métier central constitue une application organisée en modules clairement délimités.
2. Les modules restent intégrés au même cœur applicatif tant qu'un besoin concret ne justifie pas leur séparation en composants autonomes.
3. Les traitements asynchrones, longs ou fortement consommateurs de ressources peuvent être exécutés dans des processus distincts du traitement des requêtes interactives.
4. L'architecture doit préserver la possibilité d'extraire ultérieurement un module en service indépendant, si l'évolution du système le justifie.
5. La création systématique d'un microservice par domaine fonctionnel n'est pas retenue pour le périmètre initial.

## 3. Définition de l'architecture hybride retenue

Dans le cadre de RAHTI, le terme « hybride » désigne la combinaison de deux modes d'organisation complémentaires :

- **Organisation modulaire du cœur métier :** les fonctions métier centrales sont regroupées dans une application unique, structurée en modules dont les responsabilités et les frontières sont explicites.
- **Séparation ciblée de l'exécution :** certains traitements peuvent être exécutés hors du processus principal, dans des unités d'exécution dédiées, sans imposer que chaque traitement ou domaine métier devienne un microservice.

L'extraction éventuelle d'un module en service autonome constitue une évolution architecturale ultérieure. Elle n'est ni automatique ni exigée par la présente décision.

## 4. Principes à respecter dans la construction

### 4.1 Délimitation des modules

Chaque module doit avoir une responsabilité définie et une frontière identifiable. Les échanges entre modules doivent passer par des interfaces internes explicites, et non par l'accès non contrôlé aux mécanismes internes d'un autre module.

### 4.2 Maîtrise des dépendances

Les dépendances entre modules doivent rester limitées et orientées. Les dépendances circulaires sont à proscrire. Le découpage doit éviter qu'un module dépende directement de l'organisation interne d'un autre.

### 4.3 Cohérence du cœur métier

Le regroupement des fonctions dans le monolithe modulaire doit permettre de préserver la cohérence des opérations métier qui doivent être traitées ensemble. Le découpage en modules ne doit pas introduire de mises à jour partielles ou de traitements concurrents incohérents.

### 4.4 Séparation ciblée des traitements

La séparation d'un traitement dans un processus distinct doit répondre à un besoin identifié. Elle doit préciser le traitement concerné, ses échanges avec le cœur métier, son comportement en cas d'échec et ses modalités de reprise.

Un processus distinct ne constitue pas, à lui seul, une garantie d'indépendance en matière de disponibilité ou de défaillance. Cette indépendance doit être conçue explicitement lorsqu'elle est nécessaire.

### 4.5 Évolution vers des services autonomes

L'extraction d'un module en service indépendant doit faire l'objet d'une décision spécifique. Elle devra être motivée par un besoin établi et traiter notamment les contrats d'interface, les échanges, la cohérence des données, la sécurité, les reprises sur erreur et les conditions d'exploitation.

## 5. Options examinées

| Option | Description | Décision |
|---|---|---|
| A — Monolithe simple | Application centrale sans séparation modulaire suffisamment explicite. | Non retenue |
| B — Microservices généralisés | Découpage initial des domaines fonctionnels en services indépendants. | Non retenue pour le périmètre initial |
| C — Architecture hybride | Cœur métier en monolithe modulaire, séparation ciblée de certains traitements et possibilité d'extractions ultérieures justifiées. | **Retenue et validée** |

## 6. Conséquences de la décision

### 6.1 Conséquences directes

- Le cœur métier central sera développé et organisé comme une application modulaire unique.
- La conception devra rendre visibles les responsabilités, les frontières et les dépendances entre modules.
- Les traitements qui nécessitent une exécution séparée seront identifiés et isolés de manière ciblée.
- La distribution en microservices ne sera envisagée que lorsqu'un besoin concret la justifiera.

### 6.2 Limites assumées

- Les modules du cœur métier partagent le même socle applicatif et peuvent partager un même domaine de défaillance.
- La séparation de certains traitements en processus distincts ne garantit pas automatiquement l'indépendance de l'ensemble de leurs dépendances.
- Le monolithe modulaire exige une discipline stricte de conception ; une simple séparation du code en dossiers ne suffit pas à établir de véritables frontières modulaires.

## 7. Hors périmètre de cette décision

DEC-IMP-001 ne choisit pas :

- le langage, le framework ou les bibliothèques ;
- le système de gestion de base de données ni son organisation ;
- la liste détaillée des modules métier et leur conception interne ;
- les mécanismes et technologies d'exécution des traitements asynchrones ;
- les protocoles, formats et contrats détaillés des interfaces ;
- la topologie d'hébergement, le nombre d'instances ou les mécanismes de déploiement ;
- les éventuels services autonomes qui pourraient être extraits ultérieurement.

Ces éléments relèvent de décisions d'implémentation distinctes. Ils ne doivent pas être considérés comme décidés par le seul choix du style architectural.

## 8. Enregistrement de la validation

Le porteur du projet RAHTI a choisi et validé l'option **C — Architecture hybride fondée sur un monolithe modulaire pour le cœur métier central**, le **29/12/2026**.

**Décision : VALIDATED — VERSION 1.0.**
