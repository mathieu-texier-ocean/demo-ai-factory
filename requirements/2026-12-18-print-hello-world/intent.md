# Intent : 2026-12-18-print-hello-world

<!--
  Gabarit du SDLC fondé sur l’IA, copié par `git sdlc new <slug>`.
  Rédigez-le avec Claude, dans vos propres mots : ce qui est voulu, pourquoi,
  et sous quelles contraintes. Poussez, puis `git sdlc ready 2026-12-18-print-hello-world intent` :
  le product owner relit la PR sur GitHub, demande des corrections ou la fusionne.

  N’ajoutez PAS de champ « Statut » : l’étape se déduit de git
  (`git sdlc status 2026-12-18-print-hello-world`) et des PR GitHub, elle ne peut donc pas diverger.
  Product-Owner et Parent sont lus par git-sdlc : gardez « Clé: valeur » en début de ligne.
-->

Author: Mathieu Texier
Product-Owner: Mathieu Texier <mathieu.texier@ocean.fr>
Created: 2026-12-18
Origin: idée
Parent: —
Ticket: —
Risk: standard

<!--
  Origin   idée | ticket | incident | scan-securite
  Parent   id du besoin d’origine quand l’intent naît d’un incident (boucle Maintain)
  Ticket   référence Jira / ServiceNow si un outil existant reste la source de vérité ;
           reportez-y en retour le SHA du commit qui accepte cet intent
  Risk     standard | élevé — « élevé » impose l’avis d’un tech lead avant le build
-->

## Problème

Le dépôt de démonstration ne contient aucun programme exécutable. Il n’y a donc rien de concret à faire passer dans le flux SDLC (intent, spec, build) pour le démontrer.

## Pour qui

Exprimé et validé par Mathieu Texier (auteur et product owner). Consommé par toute personne qui exécute la démo.

## Pourquoi

Sans ce besoin, la démo n’a pas de cas d’usage simple à dérouler de bout en bout. Le coût est faible : une démonstration moins parlante.

## Priorité

<!-- Décision du product owner, jamais déduite. Niveau : Haute | Moyenne | Basse.
     Justification en une phrase. Échéance seulement si elle est réelle, sinon « aucune ». -->

- Niveau : Basse
- Justification : à préciser par le PO (voir « Questions ouvertes »)
- Échéance : aucune

## Résultat attendu

Un script Python qui, une fois lancé, affiche `Hello, world!`.

## Utilisateurs et systèmes concernés

- Utilisateurs : toute personne qui lance le script en démonstration.
- Systèmes, API, dépôts : ce dépôt (`demo-ai-factory`), exécution locale de Python.

## Contraintes

Aucune contrainte de sécurité, de données personnelles, de conformité ou de performance n’a été exprimée.

## Hors périmètre

Rien n’a été exclu explicitement (voir « Questions ouvertes »).

## Critères de succès

Mesurables, pour que les tests et la revue puissent les vérifier.

- [ ] Lancer le script Python affiche exactement `Hello, world!` sur la sortie standard.

## Questions ouvertes

Elles doivent être tranchées ou reportées explicitement dans spec.md.

- Priorité : quelle est la justification du niveau « Basse » ?
- Nom et emplacement du fichier script dans le dépôt ?
- Version minimale de Python à supporter ?
- Le code de sortie doit-il être vérifié (0) ? La sortie doit-elle se terminer par un retour à la ligne ?
- Y a-t-il des éléments à exclure du périmètre (tests automatisés, packaging, CI) ?
