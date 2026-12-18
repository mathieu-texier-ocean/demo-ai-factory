# Recette : {{ID}}

<!--
  Gabarit copié par le skill plan-validation, puis rempli sur la branche need/{{ID}}/spec :
  le product owner accepte le plan de validation avec la spec, dans la même PR.
  Au build, le recetteur ajoute ses constats dans « Constats », sans réécrire le plan ; la
  recette se refait après toute modification de la branche, sur le nouveau commit, sauf
  pour un commit qui ne touche que validation.md et tldr.md du besoin.
  Pas de champ « Statut » : la case « Recette validée » de la PR build et sa fusion font foi.
-->

- Spec : [spec.md](spec.md) · Plan : [plan.md](plan.md)

## Préparation

<!-- Ce qu'il faut déployer et préparer avant la recette : dépôts et branches, environnement, données, droits ou jetons. Chaque élément cite sa source (A, C, L, contrainte de l'intent). -->

## Plan

<!-- Une ligne par critère A de la spec, dans son ordre. Plan orienté fonctionnel : ce que fait l'utilisateur et ce qu'il observe.
     Automatisé : la commande entre backquotes, puis « : » et les libellés de cas PASS attendus, chacun entre backquotes, séparés par « · »,
     ex. `bash x/tests/y/run.sh` : `cas un` · `cas deux` ; « libellés fixés au build » si les tests restent à écrire. Manuel ou Humain : les étapes de l'essai et le résultat observable attendu.
     Type absent ou inconnu dans la spec : « ? », et l'écart dans « Manques ». -->

| # | Critère | Type | Comment le prouver |
|---|---|---|---|

## Régressions à surveiller

<!-- Fonctionnalités existantes que le besoin peut casser, chacune avec ce qu'il faut revérifier et sa source (comportement de la spec, contrainte de l'intent, fichier nommé par la spec). -->

## Manques

<!-- Écarts entre l'intent et la spec : critère de succès sans critère A, critère A qui ne se prouve pas tel qu'écrit, type manquant, spec sans critère A.
     Chacun cite sa source et le décideur attendu ; la fiche ne le tranche pas. « Aucun » s'il n'y en a pas. -->

## Constats

<!-- Une sous-section par critère A, créée vide avec le plan. Le recetteur y ajoute une ligne par essai au build ; le plan ci-dessus ne change pas,
     sauf les libellés « fixés au build », que le développeur complète dans la PR build.

### A1 <critère>

| Date | Commit | Constat |
|---|---|---|
-->
