# LaTeX pour le génie à l’UQAT

Styles et modèles LaTeX réutilisables pour faciliter la rédaction de documents en génie à l’Université du Québec en Abitibi-Témiscamingue (UQAT).

## Objectif

Ce dépôt vise à regrouper les fichiers de style communs à plusieurs documents afin de simplifier leur utilisation, leur entretien et leur mise à jour.

Il s’adresse aux étudiants et étudiantes en génie qui souhaitent disposer d’une base commune pour leurs rapports et autres travaux rédigés avec LaTeX.

## État du projet

La version `v0.1.0` constitue une première version de référence des styles communs. Elle sert de point de départ pour les prochaines améliorations. Les modèles et les exemples seront ajoutés progressivement.

Les versions publiées et leurs archives sont disponibles dans les [releases du projet](https://github.com/shocktubeM81/uqat-genie-latex/releases).

### Contenu de la version v0.1.0

Les fichiers de style sont regroupés dans `styles/` :

| Fichier | Fonction |
| --- | --- |
| `uqat.sty` | Mise en forme générale des documents. |
| `annexes.sty` | Gestion des annexes. |
| `code.sty` | Présentation du code et ajout de fichiers MATLAB en pièces jointes au PDF. |
| `csvtables.sty` | Création de tableaux à partir de fichiers CSV. |

Le présent README décrit leur utilisation et sera enrichi au fil des améliorations.

## Principes

- Proposer des styles génériques et réutilisables.
- Séparer la mise en forme du contenu des documents.
- Fournir des exemples simples pour démarrer.
- Permettre à chacun d’adapter les modèles à ses besoins.

Les consignes propres à un cours, à un enseignant ou à un programme doivent toujours être vérifiées avant de remettre un document.

## Créer un rapport

Le guide [INSTRUCTIONS.md](INSTRUCTIONS.md) explique comment préparer un nouveau rapport : installation des outils, récupération des styles, organisation des fichiers, configuration, page titre, bibliographie, annexes et compilation.

Il contient les exemples à recopier dans les fichiers du rapport et reprend une organisation séparant le contenu des styles communs.

## Joindre des fichiers MATLAB au PDF

Le style de code fournit la commande `\matlabfile[options]{chemin}`. Elle joint le fichier au PDF et affiche uniquement son nom (sans les dossiers) en police machine à écrire (style `\texttt`), sans boîte ni icône. Le texte est cliquable grâce à `\textattachfile`. Les noms contenant des tirets bas sont affichés tels quels.

```latex
\usepackage{uqat-genie-latex/styles/code}

% Dans le document :
\matlabfile{analyses/Cinematique_double_effet.m}
\matlabfile{analyses/Cinetostatique_double_effet.m}

% Options facultatives transmises a attachfile2 :
\matlabfile[description={Fonction de calcul des reactions}]{analyses/d1rc.m}
```

Les chemins sont relatifs au document principal ; aucun dossier n’est imposé. Par exemple, `\matlabfile{analyses/fonctions/Tpoint.m}` affiche seulement `Tpoint.m`, tout en joignant le fichier situé au chemin complet. Les noms contenant des tirets bas sont pris en charge. La commande utilise `attachfile2`, chargé par le style : il n’est pas nécessaire de charger `attachfile` en plus.

Cette commande joint le fichier sans afficher son contenu. Pour afficher aussi le code dans le document, utiliser séparément `\lstinputlisting[style=matlabstyle]{chemin}`. Joindre les fonctions nécessaires en plus du script principal pour permettre sa réutilisation. L’extraction des pièces jointes nécessite un lecteur PDF compatible, par exemple Adobe Acrobat Reader.

## Choisir la numérotation dans chaque document

Le style `styles/uqat.sty` laisse la numérotation des figures, des tableaux et des équations continue par défaut : 1, 2, 3, etc.

Pour une numérotation par section (par exemple 3.1, 3.2), ajouter les lignes souhaitées au préambule du document, après le chargement du style :

```latex
\counterwithin{figure}{section}
\counterwithin{table}{section}
\numberwithin{equation}{section}
```

Chaque ligne est indépendante : il est possible de numéroter les figures par section tout en conservant des tableaux et des équations numérotés en continu. Laisser ces lignes commentées ou les omettre pour conserver la numérotation continue.

## Contributions

Les corrections, suggestions et améliorations sont les bienvenues.

Les modifications sont développées sur la branche [`dev`](https://github.com/shocktubeM81/uqat-genie-latex/tree/dev). Les pull requests doivent viser `dev`, puis les changements prêts pour publication sont intégrés à `main`.

L’objectif est de rester conforme aux directives de l’École de génie de l’UQAT. Consultez [CONTRIBUTING.md](CONTRIBUTING.md) pour le fonctionnement des contributions et les vérifications attendues.

Vous pouvez ouvrir une *issue* pour signaler un problème ou proposer une idée.

## Licence

Les fichiers originaux de ce projet sont distribués sous licence [MIT](LICENSE). Vous pouvez les utiliser, les modifier et les redistribuer conformément à cette licence.

Les éventuels éléments provenant de tiers restent soumis à leurs licences respectives.

## Affiliation

Ce projet est une initiative indépendante et ne constitue pas un modèle officiel approuvé par l’UQAT.
