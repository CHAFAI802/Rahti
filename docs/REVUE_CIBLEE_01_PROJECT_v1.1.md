Revue ciblée — 01_PROJECT_SCOPE v1.1
Élément	Valeur
Projet	RAHTI (راحتي)
Document examiné	01_PROJECT_SCOPE_v1.1_DRAFT.md
Date	20/12/2026
Résultat	Revue ciblée effectuée — corrections intégrées
Statut du document	DRAFT — EN REVUE
1. Périmètre de la revue
La revue a porté sur les modifications de la version 1.1 et sur leur cohérence avec les exigences métier déjà validées, principalement DMB-05, DMB-41, DMB-42, DMB-45 à DMB-49.

Les parties du périmètre 1.0 qui n'étaient pas concernées n'ont pas été réexaminées.
2. Corrections intégrées
1. Responsabilités central/local : distinction explicite entre la définition centrale des règles métier et leur application locale strictement encadrée pendant une coupure. La borne ne dispose d'aucun pouvoir discrétionnaire et ne peut modifier les tarifs, les règles ou les exceptions.
2. Parcours client : rappel des deux parcours sur place, assistance par un opérateur ou utilisation autonome du smartphone du client. La borne locale n'est pas une interface client.
3. Paiement : confirmation locale admise uniquement lorsqu'elle est effective et vérifiable. Les espèces peuvent être confirmées par un opérateur habilité ou un équipement automatisé ; un paiement électronique au résultat incertain reste en attente. L'accès exige le paiement intégral confirmé. Le client demeure toujours le payeur, même lorsqu'un opérateur intervient.
4. Réservations et affectations : les réservations centrales confirmées avant la coupure restent prises en compte localement. Une nouvelle affectation locale doit vérifier l'état réel disponible et les opérations déjà enregistrées ; si cette vérification est impossible ou non fiable, elle est suspendue.
5. Prolongations : suppression d'une exception hors connexion qui n'était pas établie par les décisions métier examinées. Aucune prolongation nécessitant une nouvelle autorisation centrale n'est accordée pendant la coupure.
6. Reconnexion : transmission de tous les événements survenus pendant la coupure et de l'état local complet ; réconciliation avec les réservations et opérations centrales antérieures ; réouverture aux réservations à distance uniquement après confirmation de la synchronisation et de la réconciliation.
7. Anonymat : confirmation de l'absence de collecte de données d'identification civile et de l'absence de compte client obligatoire, avec suivi par références opérationnelles RAHTI.
3. Points qui restent à spécifier
Les éléments suivants relèvent des phases fonctionnelles, architecturales ou techniques et ne constituent pas des contradictions du périmètre : validité et renouvellement des règles locales, référence temporelle de la borne, moyens de paiement dont la confirmation est techniquement possible hors connexion, connectivité locale du smartphone, format des événements, mécanismes de synchronisation et résolution des conflits.
4. Conclusion
La contradiction antérieure entre le périmètre 1.0 et DMB-45 est traitée dans le projet de révision 1.1. La version corrigée est cohérente avec les décisions métier examinées dans le cadre de cette revue ciblée.

La version 1.0 demeure la version précédemment validée. La version 1.1 corrigée reste DRAFT — EN REVUE jusqu'à sa validation explicite.
