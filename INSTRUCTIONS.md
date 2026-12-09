# Créer un rapport avec uqat-genie-latex

Ce guide reprend une organisation de rapport avec des fichiers distincts pour la configuration, la page titre, les listes, les sections, la bibliographie et les annexes. Les fichiers ci-dessous sont à créer dans un **nouveau dossier de rapport** : les styles seuls ne les génèrent pas.

## 1. Préparer les outils et récupérer les styles

Pour compiler localement, disposer d’une distribution LaTeX avec pdfLaTeX, le français pour Babel et les packages demandés par les styles, ainsi que Biber, Latexmk et makeglossaries avec MakeIndex. Selon l’installation, Latexmk et makeglossaries nécessitent aussi Perl.

Les exemples utilisent **pdfLaTeX** : le style actuel contient des réglages PDF propres à ce moteur.

1. Créer un dossier pour le rapport.
2. Télécharger **Source code (zip)** pour la version souhaitée dans les [releases](https://github.com/shocktubeM81/uqat-genie-latex/releases).
3. Extraire son contenu dans un sous-dossier nommé exactement `uqat-genie-latex`.

Le chemin `uqat-genie-latex/styles/uqat.sty` doit exister depuis la racine du rapport. Si aucune release n’est publiée, télécharger l’archive de `main`.

Conserver les styles avec le rapport et noter le tag ou le commit utilisé dans son README permet de retrouver la mise en forme utilisée lors de la remise.

## 2. Organiser les fichiers

Cette structure est adaptable au travail :

| Chemin depuis la racine | Rôle |
| --- | --- |
| `00-Rapport.tex` | Document principal et ordre des parties. |
| `config/packages.tex` | Chargement des styles et packages. |
| `config/metadonnees.tex` | Cours, titre, auteurs, destinataire et date. |
| `config/acronymes.tex` | Définitions des acronymes. |
| `prelim/page-titre.tex` | Page titre. |
| `prelim/listes.tex` | Table des matières et listes. |
| `sections/00-introduction.tex` | Introduction. |
| `sections/01-developpement.tex` | Développement, à subdiviser selon le travail. |
| `sections/99-conclusion.tex` | Conclusion. |
| `ref/references.bib` | Sources bibliographiques BibLaTeX. |
| `annexes/liste-annexes.tex` | Contenu et ordre des annexes. |
| `figures/` | Images et graphiques. |
| `donnees/` | Données et fichiers de calcul, si nécessaires. |
| `uqat-genie-latex/styles/` | Styles téléchargés. |
| `build/` | PDF produit et fichiers temporaires. |

Créer les dossiers nécessaires. Compiler depuis la **racine du rapport** : les chemins des exemples sont relatifs à cette racine.

## 3. Créer la configuration

### `config/packages.tex`

Le style général charge déjà les principaux packages de mathématiques, unités, figures, bibliographie, hyperliens et acronymes.

Charger `code` avant `annexes` : les annexes utilisent le compteur des extraits de code fourni par `listings`.

```latex
\usepackage{uqat-genie-latex/styles/uqat}
\usepackage{uqat-genie-latex/styles/code}
\usepackage{uqat-genie-latex/styles/annexes}

% Facultatif : tableaux provenant de fichiers CSV.
% \usepackage{uqat-genie-latex/styles/csvtables}

% Facultatif : insertion de pages PDF.
% \usepackage{pdfpages}

% Facultatif : numérotation par section.
% \counterwithin{figure}{section}
% \counterwithin{table}{section}
% \numberwithin{equation}{section}
```

### `config/metadonnees.tex`

Remplacer les valeurs d’exemple. Les métadonnées alimentent aussi les en-têtes et pieds de page. Fixer la date évite qu’elle change lors des recompilations.

```latex
\newcommand{\titreduCours}{GEN0000 -- Nom du cours}
\newcommand{\titreduDocument}{Rapport de projet}
\newcommand{\soustitreduDocument}{Titre du projet}
\newcommand{\auteur}{Prénom Nom}
\newcommand{\auteurs}{\auteur}
\newcommand{\auteursCourt}{P. Nom}
\newcommand{\professeur}{Nom de la personne destinataire}

\setduedate{2026}{12}{09}
% Pour imposer aussi la session :
% \setduedate[Automne 2026]{2026}{12}{09}

\hypersetup{
    pdftitle={\titreduDocument{} -- \soustitreduDocument},
    pdfauthor={\auteursCourt},
    pdfsubject={\titreduCours},
    pdflang={fr-CA},
    pdfdisplaydoctitle=true
}
```

Pour plusieurs auteurs, **remplacer** les deux définitions correspondantes par :

```latex
\newcommand{\auteurs}{Prénom Nom\\Autre Prénom Nom}
\newcommand{\auteursCourt}{P. Nom et A. Nom}
```

### `config/acronymes.tex`

```latex
\newacronym{uqat}{UQAT}{Université du Québec en Abitibi-Témiscamingue}
```

Utiliser `\gls{uqat}` dans le texte : la première occurrence développe l’acronyme, les suivantes utilisent sa forme courte.

## 4. Créer le document principal

Dans `00-Rapport.tex` :

```latex
\documentclass[12pt,letterpaper]{article}

\input{config/packages.tex}
\input{config/metadonnees.tex}
\makeglossaries
\input{config/acronymes.tex}
\addbibresource{ref/references.bib}

\begin{document}

\input{prelim/page-titre.tex}
\pagestyle{plain}
\input{prelim/listes.tex}

\clearpage
\pagenumbering{arabic}
\pagestyle{main}

\input{sections/00-introduction.tex}
\input{sections/01-developpement.tex}
\input{sections/99-conclusion.tex}

\printbibliography

\begin{annexes}
    \input{annexes/liste-annexes.tex}
\end{annexes}

\end{document}
```

Ce fichier fixe l’ordre du rapport. Les fichiers inclus contiennent seulement leur partie, sans `\documentclass`, `\begin{document}` ni `\end{document}`.

## 5. Préparer les pages préliminaires

### `prelim/page-titre.tex`

```latex
\pagenumbering{roman}
\hypersetup{pageanchor=false}

\begin{titlepage}
    \centering
    \begin{flushleft}
        \includegraphics[height=1.75cm]{uqat-genie-latex/styles/UQAT.png}
    \end{flushleft}
    \vfill
    {\LARGE \departement\par}
    \vfill
    {\Large\bfseries \titreduDocument\par}
    \bigskip
    {\Large \soustitreduDocument\par}
    \vfill
    {\Large \titreduCours\par}
    \vfill
    Présenté par :\par
    \auteurs
    \bigskip

    Présenté à :\par
    \professeur
    \vfill
    \dateremise
\end{titlepage}

\hypersetup{pageanchor=true}
\setcounter{page}{2}
```

La page titre occupe la page i sans numéro visible ; les pages préliminaires suivantes commencent à ii. Adapter ce choix aux consignes du travail.

### `prelim/listes.tex`

```latex
\tableofcontents
\clearpage

\phantomsection
\addcontentsline{toc}{section}{Liste des figures}
\listoffigures
\clearpage

\phantomsection
\addcontentsline{toc}{section}{Liste des tableaux}
\listoftables
\clearpage

\printglossary[
    type=\acronymtype,
    title={Liste des acronymes},
    style=compactlist
]
\clearpage
```

Retirer les listes inutiles. La liste des acronymes contient les entrées utilisées et nécessite l’étape `makeglossaries` décrite plus bas.

## 6. Rédiger et citer les sources

Dans `sections/00-introduction.tex` :

```latex
% !TeX root = ../00-Rapport.tex
\section{Introduction}
\label{sec:introduction}

Ce rapport présente un projet réalisé à l’\gls{uqat}.
La référence d’exemple est citée ici \cite{reference-exemple}.
```

Dans `sections/01-developpement.tex` :

```latex
% !TeX root = ../00-Rapport.tex
\section{Développement}
\label{sec:developpement}

\subsection{Méthode}
Décrire la démarche et les hypothèses retenues.

\subsection{Résultats}
Présenter les résultats et leur interprétation.
La longueur retenue est de \qty{2.5}{\meter}.
Les données complémentaires figurent à l’\annref{ann:donnees}.
```

Dans `sections/99-conclusion.tex` :

```latex
% !TeX root = ../00-Rapport.tex
\section{Conclusion}

Rappeler les résultats qui répondent aux objectifs du travail.
```

La directive `% !TeX root` aide les éditeurs compatibles à retrouver le document principal depuis une section.

### Bibliographie

Dans `ref/references.bib`, créer une entrée par source. L’entrée suivante est **fictive et à remplacer** :

```bibtex
@misc{reference-exemple,
  author = {Nom, Prénom},
  title  = {Titre de la référence à remplacer},
  year   = {2026},
  note   = {Entrée fictive pour illustrer la structure}
}
```

Citer avec `\cite{cle-de-la-reference}`. Le style configure BibLaTeX avec Biber. Plusieurs fichiers `.bib` sont possibles : ajouter une commande `\addbibresource{ref/autre-fichier.bib}` au préambule pour chacun.

### Figures et renvois

Après avoir ajouté une image à `figures/`, l’insérer en adaptant son nom :

```latex
\begin{figure}[htbp]
    \centering
    \includegraphics[width=0.8\textwidth]{figures/mon-image.png}
    \caption{Description de la figure}
    \label{fig:mon-image}
\end{figure}

La \autoref{fig:mon-image} présente les résultats.
```

Placer le `\label` après la légende et utiliser les renvois automatiques au lieu d’écrire les numéros à la main. Les options de numérotation et l’ajout de fichiers MATLAB sont détaillés dans le [README](README.md).

## 7. Ajouter les annexes

Dans `annexes/liste-annexes.tex` :

```latex
% !TeX root = ../00-Rapport.tex
\annexe{Données complémentaires}{ann:donnees}

Présenter ici les données, tableaux ou calculs complémentaires.
```

Chaque commande `\annexe{Titre}{label}` crée une nouvelle annexe, avec une pagination A-1, B-1, etc. Utiliser `\annref{ann:donnees}` pour y renvoyer.

Pour importer un PDF existant, charger `pdfpages` dans `config/packages.tex` et ajouter, en adaptant le chemin :

```latex
\annexe{Document complémentaire}{ann:document}
\includepdf[
    pages=-,
    pagecommand={\thispagestyle{annexe}}
]{annexes/document.pdf}
```

Cette variante place les pages importées après la page de titre de l’annexe. Vérifier les marges et la pagination dans le PDF produit.

## 8. Compiler

Ouvrir un terminal **à la racine du rapport**, puis exécuter :

```powershell
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build 00-Rapport.tex
makeglossaries -d build 00-Rapport
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build 00-Rapport.tex
```

Latexmk gère les passages de pdfLaTeX et de Biber. La commande intermédiaire construit la liste des acronymes ; le dernier passage l’intègre. Refaire cette séquence après une modification des acronymes.

Le résultat attendu est `build/00-Rapport.pdf`. Assembler les fichiers indiqués avant la compilation. Les exemples de figure et d’import PDF sont facultatifs et nécessitent leurs fichiers externes.

| Problème | Vérification |
| --- | --- |
| Package introuvable | Installation du package ou chemin vers les styles. |
| Image introuvable | Nom, extension et chemin depuis la racine du rapport. |
| Citation non résolue | Clé du fichier `.bib` et exécution de Biber par Latexmk. |
| Liste des acronymes vide | Utilisation avec `\gls`, puis makeglossaries et recompilation. |
| Renvoi affiché `??` | Présence du `\label` et fin des passages de compilation. |

## 9. Conserver et remettre le rapport

Avant la remise :

- Vérifier les auteurs, le destinataire et la date de la page titre.
- Lire le PDF et vérifier les figures, tableaux, annexes et sauts de page.
- Corriger les citations et les renvois non résolus.
- Vérifier les exigences particulières du cours.
- Conserver les sources et la version des styles utilisées.

Avec Git, conserver les `.tex`, `.bib`, images et données nécessaires à la reproduction. Ajouter `/build/` au `.gitignore` du rapport pour exclure les sorties de compilation. Les PDF servant d’entrées, comme les annexes importées, doivent rester disponibles.

Une release du dépôt du rapport peut réunir un tag identifiant la remise et le PDF final en pièce jointe. L’archive des sources ne remplace pas le PDF demandé pour la remise.

Ce guide décrit une organisation adaptable et ne constitue pas une validation de conformité aux exigences d’un cours ou de l’UQAT.
