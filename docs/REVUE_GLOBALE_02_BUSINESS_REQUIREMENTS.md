Rapport de revue globale — 02_BUSINESS_REQUIREMENTS.md
Élément	Valeur
Projet	RAHTI (راحتي)
Document examiné	02_BUSINESS_REQUIREMENTS.md
Version examinée	0.1
Version corrigée	0.2
Date de revue	20/12/2026
Résultat	REVUE EFFECTUÉE — VALIDATION FINALE DIFFÉRÉE
1. Conclusion exécutive
La revue globale confirme que le document couvre bien les 87 références DMB, de DMB-01 à DMB-87, sans identifiant manquant ni doublon. Les décisions sont regroupées dans un ordre thématique lisible et couvrent les parcours clients, les réservations, les paiements, l'accès, la maintenance, la supervision, la continuité de service, la sécurité, l'exploitation quotidienne et la gestion du personnel.

Le document est cohérent dans son ensemble après les corrections intégrées en version 0.2. Il ne doit toutefois pas encore être déclaré VALIDATED : un conflit documentaire réel avec 01_PROJECT_SCOPE_v1.0_VALIDATED.md doit être corrigé, et DMB-86 doit rester explicitement arbitrée ou retirée du périmètre des décisions validées.

Bilan de statut : 86 décisions sont considérées comme acceptées ou validées dans leur principe, avec certains paramètres encore ouverts. DMB-86 demeure une proposition non confirmée. DMB-01 à DMB-04 conservent une réserve limitée à la traçabilité de leur formulation détaillée initiale ; leurs orientations sont reprises du contexte de travail confirmé.
2. Contrôles réalisés
Contrôle	Résultat
Couverture DMB-01 à DMB-87	Conforme : 87 références présentes
Numérotation	Conforme : aucun numéro manquant
Doublons	Aucun doublon détecté
Organisation thématique	Conforme : 9 domaines métier
Statuts	Les décisions ouvertes et conditionnelles sont identifiées
Cohérence interne	Bonne après corrections ciblées
Cohérence avec le périmètre 01 validé	Un conflit substantiel identifié, décrit ci-dessous
Qualité de rédaction et traçabilité	Corrections intégrées ; réserves documentées
3. Corrections intégrées dans la version 0.2
3.1 Paiements — DMB-17
La distinction est clarifiée entre les moyens de paiement (carte, QR Code de paiement, espèces automatisées ou remises à l'opérateur) et le parcours assisté par un opérateur. Le QR Code de paiement est distingué du QR Code d'accès à la capsule.
3.2 Référence de réservation et moyen d'accès — DMB-27 et DMB-41
La référence opérationnelle permettant de retrouver l'espace temporaire du client est distinguée du moyen d'accès à la capsule. La référence ne constitue pas, à elle seule, une autorisation d'accès et ne dispense pas de la vérification nécessaire avant réémission d'un moyen d'accès.
3.3 Fonctionnement dégradé — DMB-43 à DMB-49
DMB-45 précise maintenant que la station déconnectée peut traiter localement les demandes faites sur place, dans le périmètre de ses propres capsules et selon les règles RAHTI déjà définies. Les paiements doivent être effectivement confirmés avant toute autorisation d'accès. La station reste indisponible pour les nouvelles réservations à distance. DMB-49 précise la transmission des événements accumulés, de l'état complet de la station et la réconciliation avec les réservations centrales antérieures.
3.4 Cycle des tâches — DMB-64
Le document conserve les sept états validés, mais signale pour la conception fonctionnelle que « en retard » peut être un état distinct ou un indicateur appliqué à une tâche qui demeure « en cours » ou « bloquée ». Cette précision évite une modélisation contradictoire sans modifier la décision métier.
3.5 Badges — DMB-83
La révocation sans délai du badge perdu ou compromis est explicitée, tout en conservant le stock local et l'activation centralisée du badge de remplacement.
4. Écart documentaire nécessitant une correction
4.1 Conflit entre DMB-45 et 01_PROJECT_SCOPE.md §7.5.2
La section 7.5.2 du document de périmètre 01_PROJECT_SCOPE_v1.0_VALIDATED.md affirme qu'en cas de perte d'Internet :
- aucune nouvelle réservation ne peut être confirmée ;
- aucune nouvelle location sans réservation préalable ne peut être validée ;
- aucun paiement nécessitant une vérification en ligne ne peut être confirmé ;
- aucune prolongation nécessitant une nouvelle autorisation centrale ne peut être accordée.
DMB-45 autorise désormais une nouvelle demande locale sur place pendant la déconnexion, avec attribution locale et paiement localement confirmable. DMB-47 continue en revanche d'interdire les nouvelles réservations à distance pour la station déconnectée.

Il existe donc une contradiction directe sur les nouvelles demandes locales. Elle ne peut pas être résolue par une simple reformulation de 02_BUSINESS_REQUIREMENTS.md : le document 01_PROJECT_SCOPE.md doit faire l'objet d'une révision contrôlée pour intégrer l'exception métier DMB-45 et la distinction entre demande locale sur place et réservation distante.
4.2 Clarification de 01_PROJECT_SCOPE.md §5.3
La formulation actuelle sur les informations nécessaires à « l'identification et au suivi des clients » doit être précisée pour éviter toute lecture imposant une identité civile. DMB-41 et DMB-42 retiennent une référence opérationnelle et la minimisation des données, sans compte client, téléphone ou courriel obligatoires.
5. Points ouverts qui ne justifient pas une nouvelle revue des décisions validées
Référence	Point restant	Traitement recommandé
DMB-01 à DMB-04	Le libellé source détaillé n'a pas été retrouvé dans un document autonome	Conserver la réserve de traçabilité ; ne pas rouvrir les orientations déjà exprimées
DMB-07 / DMB-19	Définition détaillée des cas de force majeure et justificatifs	Formaliser dans les règles fonctionnelles/commerciales
DMB-08	Durée et expiration de l'immobilisation d'un créneau non payé	Paramétrer dans les exigences fonctionnelles
DMB-28 / DMB-29	Seuils de tentatives et durée de temporisation	Définir dans les paramètres de sécurité
DMB-64	Représentation de l'état « en retard »	Préciser au niveau fonctionnel sans changer les états métier acceptés
DMB-86	Blocage après tentatives de pointage incorrectes	Obtenir une confirmation explicite ou retirer cette proposition de la base normative
DMB-87	Contrôle visuel aléatoire	Vérifier les formalités juridiques et la conformité avant déploiement ; ne pas remettre en discussion le principe métier accepté
Les autres paramètres techniques et opérationnels déjà recensés à la section 6 du document 02 restent à traiter dans les documents spécialisés. Ils ne nécessitent pas de reprendre les validations métier.
6. Décision de revue
La revue globale de 02_BUSINESS_REQUIREMENTS.md est effectuée. Les corrections identifiées ont été intégrées dans la version 0.2. Il n'est pas nécessaire de refaire une revue exhaustive des 86 décisions acceptées.

La validation formelle du document doit attendre :
1. la mise à jour contrôlée de 01_PROJECT_SCOPE.md pour lever le conflit entre sa section 7.5.2 et DMB-45, ainsi que la clarification de son §5.3 au regard de DMB-41/DMB-42 ;
2. l'arbitrage explicite de DMB-86, ou son retrait du corpus des décisions métier validées.
La conformité juridique de DMB-87 constitue une condition de déploiement, distincte de la cohérence métier du document.

Verdict : version 0.2 exploitable comme base métier de référence en revue ; pas encore VALIDATED.
