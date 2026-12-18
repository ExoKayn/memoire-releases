<!-- Fichier produit par site/build.mjs depuis site/presentation.md (dépôt ecritoire) : ne pas modifier ici. -->

# Mémoire

![Capture de l’appli Mémoire](https://ecritoire-apps.pages.dev/img/memoire.webp)

## Mémoire (français)

Un éditeur pour écrire un TFE ou un mémoire. Le plan académique est prêt dès le départ, les notes, les citations et la bibliographie suivent toutes seules, et le travail sort en PDF ou en .odt selon le modèle de ton école.

- Pages liminaires, parties numérotées sur trois niveaux, annexes, table des matières tenue à jour.
- Notes de bas de page, figures et tableaux légendés (images glissées ou collées, largeur à la poignée), fiches sources (import Zotero, ISBN, DOI ou adresse).
- Citations et bibliographie en ISO 690, APA 7 ou en notes ; page de titre avec le logo de l'école et mise en page selon le modèle.
- Aperçu en vraies feuilles A4, mis en pages comme le PDF, avec le nombre exact de pages.
- Commentaires du promoteur en marge, échéances et objectifs de mots, carnet de recherche, versions automatiques.
- Aide pour chaque section, remarques à relire avant de remettre, relecture en quatre passes, préparation de la défense orale et feuille d'errata.

**Télécharger** : [dernière version](https://github.com/ExoKayn/memoire-releases/releases/latest)

### Installer

Chaque appli se télécharge sur sa page de versions : Windows (installateur `.exe`), macOS (le `.zip` « universal », pour puce Apple ou Intel) et Linux (`.AppImage`). Elles préviennent elles-mêmes quand une nouvelle version sort.

Les applis ne sont pas signées. Sous Windows, « Informations complémentaires » puis « Exécuter quand même ». Sous macOS, clic droit sur l'appli puis « Ouvrir » la première fois. Sous Linux, rendre l'AppImage exécutable.

Pour vérifier un téléchargement, chaque version joint `SHA256SUMS` et sa signature `SHA256SUMS.minisig`, à contrôler avec [minisign](https://jedisct1.github.io/minisign/) et cette clé publique :

    RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    minisign -Vm SHA256SUMS -P RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    sha256sum -c SHA256SUMS --ignore-missing

### Écritoire

Quatre applis de bureau pour écrire, chacune à sa place : Plume pour le blog, Encre pour le livre, Carnet pour le quotidien, Mémoire pour le TFE ou le mémoire. Elles se ressemblent, partagent leurs réglages et se passent des textes, mais chacune s'installe et fonctionne seule.

- [Plume](https://ecritoire-apps.pages.dev/#plume) : Un éditeur pour blogs Markdown.
- [Encre](https://ecritoire-apps.pages.dev/#encre) : Un éditeur pour écrire un livre, chapitre par chapitre et scène par scène.
- [Carnet](https://ecritoire-apps.pages.dev/#carnet) : Un bullet journal : journal du jour, du mois, futur log, migration des tâches, collections, habitudes et humeur.

[Site de la suite](https://ecritoire-apps.pages.dev/)

## Mémoire (English)

An editor for writing a school project or a thesis. The academic outline is ready from the start, notes, citations and bibliography follow by themselves, and the work comes out as PDF or .odt following your school's template.

- Front matter, parts numbered on three levels, appendices, table of contents kept up to date.
- Footnotes, captioned figures and tables (images dragged or pasted, width set with a handle), source records (Zotero import, ISBN, DOI or web address).
- Citations and bibliography in ISO 690, APA 7 or as notes; title page with the school's logo and layout from the template.
- Preview as real A4 sheets, laid out like the PDF, with the exact page count.
- Supervisor comments in the margin, deadlines and word goals, research notebook, automatic versions.
- Help for each section, remarks to go over before handing in, proofreading in four passes, oral defence preparation and an errata sheet.

**Download**: [latest release](https://github.com/ExoKayn/memoire-releases/releases/latest)

### Install

Each app is downloaded from its releases page: Windows (`.exe` installer), macOS (the “universal” `.zip`, for Apple silicon or Intel) and Linux (`.AppImage`). They tell you themselves when a new version is out.

The apps are not signed. On Windows, “More info” then “Run anyway”. On macOS, right-click the app then “Open” the first time. On Linux, make the AppImage executable.

To check a download, each release includes `SHA256SUMS` and its signature `SHA256SUMS.minisig`, to verify with [minisign](https://jedisct1.github.io/minisign/) and this public key:

    RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    minisign -Vm SHA256SUMS -P RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    sha256sum -c SHA256SUMS --ignore-missing

### Écritoire

Four desktop apps for writing, each in its place: Plume for the blog, Encre for the book, Carnet for everyday life, Mémoire for a thesis. They look alike, share their settings and pass texts to each other, but each one installs and works on its own.

- [Plume](https://ecritoire-apps.pages.dev/en/#plume): An editor for Markdown blogs.
- [Encre](https://ecritoire-apps.pages.dev/en/#encre): An editor for writing a book, chapter by chapter and scene by scene.
- [Carnet](https://ecritoire-apps.pages.dev/en/#carnet): A bullet journal: daily log, monthly log, future log, task migration, collections, habits and mood.

[Suite website](https://ecritoire-apps.pages.dev/en/)
