# Contribuer à uqat-genie-latex

Les corrections, suggestions, exemples et améliorations sont les bienvenus.

## Objectif du projet

Le but est de proposer des styles et des modèles LaTeX réutilisables qui restent conformes aux directives de l’École de génie de l’Université du Québec en Abitibi-Témiscamingue (UQAT).

Toute contribution doit préserver cet objectif. Les choix de mise en page, de structure, de numérotation et de présentation des références doivent être vérifiés par rapport aux directives applicables. Les préférences personnelles ne doivent pas remplacer les exigences de l’École.

Ce projet demeure une initiative indépendante : cet objectif de conformité ne constitue pas une approbation officielle de l’UQAT. Les exigences particulières d’un cours ou d’une personne enseignante doivent également être respectées.

## Organisation des branches

- `dev` est la branche de développement. Les modifications de code, de styles, de modèles et de documentation y sont intégrées.
- `main` accueille les versions retenues après vérification et sert de base aux releases.
- Les nouvelles contributions partent de `dev` et les pull requests visent `dev`.
- Une branche dédiée peut être créée depuis `dev` pour une modification, puis fusionnée dans `dev`.
- Le passage de `dev` vers `main` se fait par une pull request lorsque les changements sont prêts pour une nouvelle version.

À partir de la mise en place de ce fonctionnement, éviter les modifications directes sur `main`.

## Proposer une modification

1. Partir de la version à jour de `dev`.
2. Limiter la contribution à un objectif clair.
3. Modifier les fichiers concernés et mettre à jour les exemples ou la documentation associés.
4. Vérifier le résultat selon la nature du changement.
5. Ouvrir une pull request vers `dev` en décrivant le problème, la solution et les vérifications réalisées.

Pour un signalement, ouvrir une issue avec le comportement observé, le comportement attendu et, si possible, un exemple minimal permettant de reproduire le problème.

## Vérifier la conformité

Lorsqu’une modification touche une exigence de présentation ou de rédaction :

- Indiquer la directive utilisée, son titre, sa version ou sa date si disponible, ainsi que la page ou la section concernée.
- Ajouter un lien vers la source officielle lorsqu’il est disponible.
- Expliquer comment la modification répond à cette exigence.
- Signaler les points dont la conformité reste à vérifier, sans les présenter comme validés.

Si une directive est ambiguë ou si deux consignes semblent se contredire, documenter le point dans l’issue ou la pull request avant de retenir un comportement par défaut.

## Vérifier les changements

Pour une modification de style ou de modèle, compiler un document représentatif avec pdfLaTeX et les outils requis, puis examiner les pages concernées. Selon le changement, vérifier les titres, les marges, les en-têtes, la pagination, les listes, les figures, les tableaux, les citations et les annexes.

Pour une modification de documentation, vérifier les chemins, les liens et la cohérence des exemples. Si une commande ou un exemple est modifié, préciser s’il a été exécuté.

La pull request doit indiquer les vérifications effectuées et les limites restantes. Signaler toute modification susceptible de changer le rendu ou de nécessiter une adaptation des rapports existants.

## Conserver des styles réutilisables

Garder les informations propres à un rapport — noms, cours, titre, date et contenu — dans ses fichiers de configuration et de rédaction. Les styles communs doivent rester réutilisables.

Le guide [INSTRUCTIONS.md](INSTRUCTIONS.md) présente l’organisation et la compilation d’un rapport. Le [README](README.md) décrit les styles disponibles.
