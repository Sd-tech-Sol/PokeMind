<div align="center">

<img src="docs/assets/pokemind-logo.png" width="104" alt="Logo de PokeMind">

# PokeMind

### Chaque combat retenu. Chaque deck au même endroit.

PokeMind lit tes journaux de combat Pokémon TCG Live, garde tes decks et un classeur de cartes hors ligne,
et te laisse revoir le tout avec un coach qui fonctionne avec Codex, Claude Code ou un modèle Ollama local.
Tout est stocké sur ton PC.

[![Télécharger](https://img.shields.io/github/v/release/Sd-tech-Sol/PokeMind?include_prereleases&label=Télécharger&style=for-the-badge&color=3b82f6&logo=windows)](https://github.com/Sd-tech-Sol/PokeMind/releases/latest)
[![Site web](https://img.shields.io/badge/Site_web-videos_%26_guides-facc15?style=for-the-badge&logo=googlechrome&logoColor=black)](https://sd-tech-sol.github.io/PokeMind/)
[![Bande-annonce](https://img.shields.io/badge/Bande--annonce-1:00-e11d48?style=for-the-badge&logo=youtube&logoColor=white)](https://sd-tech-sol.github.io/PokeMind/#videos)

![Windows 10 · 11](https://img.shields.io/badge/Windows-10_·_11-0078d4)
![Python 3.11+ · PySide6](https://img.shields.io/badge/Python_3.11+_·_PySide6-3776ab?logo=python&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-3b82f6.svg)](LICENSE)
![English · Français](https://img.shields.io/badge/EN_·_FR-555)

<img src="docs/images/decklab-preview.webp" alt="La vraie fenêtre de PokeMind avec des données inventées : la galerie du Deck Lab avec 60 cartes inventées, puis les onglets Liste texte et Classement" width="100%">

[Site web](https://sd-tech-sol.github.io/PokeMind/) ·
[Vidéos](https://sd-tech-sol.github.io/PokeMind/#videos) ·
[Télécharger](#téléchargement) ·
[Sous le capot](#sous-le-capot) ·
[English](README.md) · **Français**

</div>

<table>
<tr>
<td width="33%" valign="top"><b>⚔️ Historique des combats</b><br>Les adversaires classés par défaites, et chaque partie affichée comme une chronologie de K.O. et de récompenses.</td>
<td width="33%" valign="top"><b>🃏 Deck Lab</b><br>Garde et compare tes decks, vois les taux de victoire publics BO1 par archétype, exporte une liste de 60 cartes pour TCG Live.</td>
<td width="33%" valign="top"><b>🤖 Ton coach, ton moteur</b><br>Codex CLI, Claude Code ou un modèle Ollama local. L'envoi en nuage se désactive n'importe quand.</td>
</tr>
<tr>
<td valign="top"><b>📖 Classeur hors ligne</b><br>Textes des cartes en français et en anglais, impressions et légalité datée, depuis le catalogue public TCGdex.</td>
<td valign="top"><b>🧠 Il apprend, prudemment</b><br>Les observations gardent la taille de leur échantillon et les hypothèses sont révisées; rien n'est deviné quand ce n'est pas connu.</td>
<td valign="top"><b>🛡️ Franc-jeu</b><br>Pas de surimpression, pas de robot, pas de clics automatiques : il ne joue jamais à ta place et ne parle jamais au client du jeu.</td>
</tr>
</table>

**Nouveau ici?** Regarde la [bande-annonce d'une minute et trois courts guides](https://sd-tech-sol.github.io/PokeMind/#videos)
(voix anglaise, sous-titres français et anglais), filmés dans la vraie fenêtre de PokeMind avec des parties, des decks et des cartes inventés.

---

**PokeMind est un compagnon Pokémon TCG Live pour Windows.** Il garde en mémoire tes combats, tes decks et
tes cartes sur ton PC, et te permet de les revoir avec un coach IA.

> ## État : préversion
>
> PokeMind **0.9.6** est une préversion publique (la première était 0.9.0; la 0.9.4 n'a jamais été publiée). L'installateur Windows n'est
> **pas signé**, et avant ces versions PokeMind n'avait été utilisé **que par son auteur**. Attends-toi à des défauts et à
> des fonctions manquantes, et garde ta propre copie de ce qui compte.

## Auteur

PokeMind est une **création originale de Sébastien Dubé**. Ses seuls emprunts sont les composants libres
et les sources de données publiques listés dans [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

- Auteur et mainteneur : **Sébastien Dubé** — <https://github.com/Sd-tech-Sol>
- Licence : [MIT](LICENSE) — © 2026 Sébastien Dubé
- Décisions et mémoire du projet : [`.orchestrator/DECISIONS.md`](.orchestrator/DECISIONS.md) et
  [`PROJECT_VISION.md`](PROJECT_VISION.md)

## Téléchargement

L'installateur Windows est publié dans les [Releases GitHub](https://github.com/Sd-tech-Sol/PokeMind/releases)
sous le nom `PokeMind-Setup-<version>.exe`, avec son SHA-256 dans `PokeMind-Setup-<version>.exe.sha256`. Il s'installe pour ton compte seulement (sans droits
administrateur) dans `%LOCALAPPDATA%\Programs\PokeMind`, avec un raccourci dans le menu Démarrer.

L'installateur n'est pas encore signé : si Windows affiche « Windows a protégé votre ordinateur », choisis
**Informations complémentaires → Exécuter quand même**. Voir [CODE_SIGNING.md](CODE_SIGNING.md).

## Ce que fait PokeMind

- **Combats** : colle tes journaux TCG Live dans le chat ou dépose des fichiers `.txt` / `.log`. Chaque
  partie reste sur ton PC; les adversaires sont classés par défaites et chaque partie est montrée en frise.
- **Coach** : discute avec ton propre **Codex CLI**, **Claude Code** ou un modèle **Ollama** local. La liste
  à gauche d'**Envoyer** choisit ce que fait le message : **Coach** (mémoire locale d'abord; Codex ou
  Claude cherchent sur le web seulement s'il manque la réponse, puis mémorisent ce qu'ils ont trouvé),
  **Recherche web** (recherche sur le web tout de suite, plus une collecte publique bornée) ou
  **Développement** (depuis le dossier des sources).
- **Deck Lab** : enregistre tes decks, compare-les, exporte des listes de 60 cartes à copier dans TCG Live.
  Le rang et le taux public BO1 précèdent le nom; **Classement** liste tous les decks, y compris ceux aux données
  insuffisantes. **Statistiques** montre les chiffres publics de l'archétype, l'échantillon et les dates,
  avec **Sources et détails** repliable.
- **Cartes & méta** : un classeur de cartes hors ligne (textes FR/EN, impressions, légalité datée) tiré du
  catalogue public TCGdex, et les résultats de tournois gardés sur ton PC.
- **Apprentissage** : les observations sont conservées avec la taille d'échantillon et les hypothèses sont
  révisées; aucun modèle n'est réentraîné.
- **Terminal** : Codex, Claude Code ou PowerShell dans un onglet de l'application.

## Ce que PokeMind ne fait pas

Ces absences sont des **choix de conception** :

- il ne joue **pas** à ta place : pas d'overlay, pas de bot, pas d'automatisation de clics, aucune
  interaction avec le client du jeu;
- il n'est **pas** fait pour les tournois officiels ni pour les endroits où l'assistance est interdite;
- l'envoi à Codex ou Claude (avec tes statistiques anonymisées) est **pré-coché** dans l'assistant de premier
  lancement; décoche-le là ou dans **Réglages → Coach IA** quand tu veux, et un journal collé n'atteint jamais un
  moteur capable d'exécuter des commandes;
- il n'a **ni compte, ni télémétrie, ni publicité**;
- il n'invente **pas** de taux de victoire, de coût en crédits ni ta collection quand ils sont inconnus.

## Langue

L'interface suit Windows au premier lancement : un Windows en français donne le français, toute autre
langue donne l'anglais. Change-la quand tu veux dans **Réglages → Général**; ton choix est conservé.

## Limites exactes de la version 0.9.6

| Limite | Détail |
|---|---|
| Plateforme | Windows 10 et 11, 64 bits. Ni macOS ni Linux ne sont construits. |
| Distribution | L'installateur n'est **pas signé** : Windows SmartScreen affiche un avertissement. |
| Catalogue de cartes | La version publique la plus récente de TCGdex (environ 25 Mo à télécharger, 175 Mo sur le disque); les nouvelles extensions arrivent par **Mettre à jour** dès que TCGdex publie leurs cartes. |
| Coach | Dépend d'un moteur que tu installes toi-même (Codex CLI, Claude Code ou Ollama), avec son compte et ses limites. |
| Analyse des combats | Tirée de ce que montre le journal TCG Live; l'information cachée (main, Récompenses face cachée) reste inconnue. |
| Statistiques du Deck Lab | Chiffres publics par **archétype**, pas pour tes 60 cartes exactes. Au plus une collecte par jour d'un tournoi en ligne récent (Limitless) : petits échantillons, pas des chiffres mondiaux; sous les seuils, aucun pourcentage. |
| Usage réel | Utilisé par une seule personne; les tests tournent sur des données inventées seulement. |
| Nom | **PokeMind** est un nom de projet de fans non officiel; aucune recherche de marque n'a été faite. |

## Sous le capot

```mermaid
flowchart LR
    L["Journaux de combat TCG Live<br/>collés ou déposés"] --> P["Lecteur de journaux<br/>parties, tours, K.O., récompenses"]
    P --> M["Mémoire locale<br/>%LOCALAPPDATA%\PokeMind"]
    C["Catalogue public TCGdex<br/>cartes FR/EN"] --> M
    S["Résultats publics Limitless<br/>au plus une fois par jour"] --> M
    M --> U["Fenêtre PySide6<br/>Vue d'ensemble · Combats · Deck Lab · Apprentissage"]
    M --> K["Contexte du coach<br/>aucun journal brut, nom ou chemin"]
    K --> E["Ton moteur<br/>Codex CLI · Claude Code · Ollama"]
```

| Partie | Ce qu'elle fait | Technologies |
|---|---|---|
| Appli de bureau | Pages, graphiques, galerie du Deck Lab, panneau du coach, thèmes clair et sombre | Python 3.11+, PySide6 (Qt) |
| Mémoire | Combats, decks, observations et hypothèses révisées, gardés sur le PC | SQLite, JSON |
| Cartes | Classeur hors ligne avec textes français et anglais, impressions et légalité datée | Catalogue public TCGdex |
| Coach | Mémoire locale d'abord; moteurs en nuage seulement si l'envoi est permis | Codex CLI, Claude Code, Ollama |
| Version | Installateur pour le compte courant, analysé pour y chercher des chemins de la machine de compilation | PyInstaller, Inno Setup |
| Contrôles | Près de 2 000 tests automatiques sur des données inventées, lancés dans une copie isolée | pytest |

## Sécurité et confidentialité

- Tes données restent dans `%LOCALAPPDATA%\PokeMind`, hors du dossier du programme; la désinstallation les
  conserve.
- L'usage du réseau est explicite : téléchargement du catalogue et de ses mises à jour, illustrations de
  l'API publique TCGdex (désactivables), vérification des mises à jour (au plus deux fois par jour,
  désactivable), messages en **Recherche web**, **Deck Lab → Statistiques** (au plus une collecte publique
  Limitless automatique par jour et un bouton **Actualiser** borné; tes decks ne sont pas envoyés), et les
  moteurs cloud que tu autorises, qui peuvent chercher sur le web quand la mémoire locale n'a pas la réponse.
- Les journaux bruts, identités de joueurs et chemins de fichiers ne font jamais partie du contexte
  automatique du coach.
- Toutes les données de ce dépôt sont inventées; les tests ne lisent jamais un vrai dossier utilisateur.
- Les binaires de release sont vérifiés pour qu'aucun chemin de la machine de construction n'en sorte.

Détails : [SECURITY.md](SECURITY.md) et [PRIVACY.md](PRIVACY.md).

## Prérequis de développement

- Windows 10 ou 11, 64 bits;
- Python 3.13 (3.11 ou plus récent);
- pour l'installateur : [Inno Setup 6](https://jrsoftware.org/isinfo.php)
  (`winget install --id JRSoftware.InnoSetup -e --scope user`);
- facultatif : `signtool` du SDK Windows pour la signature.

## Installer et vérifier

```powershell
.\scripts\Install-PokeMindDesktop.ps1   # crée .venv-desktop avec les dépendances de l'application
.\scripts\Start-PokeMindDesktop.ps1     # lance l'application depuis les sources
python scripts\local_gate.py            # copie le dépôt dans un dossier temporaire puis lance toute la suite
```

Ne lance jamais la suite de tests directement dans le dépôt : certains tests écrivent sous `data/local`.
Tous les tests tournent localement sous Windows.

### Construire une release

```powershell
.\scripts\Build-PokeMindDesktop.ps1     # construit dist\PokeMind\PokeMind.exe
.\scripts\Build-PokeMindInstaller.ps1   # le vérifie, puis crée dist\installer\PokeMind-Setup-<version>.exe et son .sha256
```

`Build-PokeMindInstaller.ps1` échoue si `scripts/scan_binary_personal_paths.py` trouve le nom du compte, le
profil utilisateur ou le chemin du dépôt dans les fichiers du programme. La signature est facultative, voir
[CODE_SIGNING.md](CODE_SIGNING.md). La liste complète est dans
[docs/release-checklist.md](docs/release-checklist.md).

Guides : [anglais](docs/user-guide-en.md) · [français](docs/user-guide-fr.md).

## Contribuer

Lis [CONTRIBUTING.md](CONTRIBUTING.md) et le [code de conduite](CODE_OF_CONDUCT.md). Une règle passe avant
toutes les autres : **aucune contribution ne contient de vraies données personnelles** — pas de vrai journal
avec des noms de joueurs, pas de capture de compte, pas de chemin personnel.

Les issues et pull requests peuvent être rédigées en anglais ou en français.

## Développement assisté par IA

PokeMind est un projet original de Sébastien Dubé : l'idée, la vision produit, les exigences, les priorités,
ainsi que toutes les approbations et décisions finales, lui appartiennent. Le développement a été assisté
par IA : OpenAI ChatGPT pour l'architecture et les audits indépendants, OpenAI Codex et Anthropic Claude Code
pour l'implémentation, les tests, les audits, la documentation et les revues, sous sa direction et sa
relecture. Aucun outil d'IA n'est auteur, propriétaire ou mainteneur du projet, et leur utilisation n'implique
aucune affiliation avec OpenAI ou Anthropic, ni aucune approbation de leur part. La responsabilité et la
maintenance finales reviennent à Sébastien Dubé. Voir [AI_ASSISTANCE.md](AI_ASSISTANCE.md).

## Organisation du dépôt

Les notes de travail internes sont en français : [`.orchestrator/`](.orchestrator/) (décisions, passations,
résultats) et les plans `docs/LOT_*` racontent comment le projet a été construit; leur lecture n'est pas
nécessaire pour utiliser PokeMind ou y contribuer. L'historique des livraisons internes est dans
[docs/HISTORIQUE_README.md](docs/HISTORIQUE_README.md).

## Mentions légales

PokeMind est un projet de fans non officiel, sans lien avec Nintendo, The Pokémon Company, Creatures ou
GAME FREAK, ni approuvé par eux. Pokémon est une marque de ses propriétaires respectifs. Le logo de PokeMind
est une création originale. Les textes et images des cartes appartiennent à leurs propriétaires et sont
affichés depuis des sources publiques, avec leur attribution.

## Licence

[MIT](LICENSE) — © 2026 Sébastien Dubé. Le catalogue de cartes téléchargé par PokeMind provient de
[TCGdex](https://github.com/tcgdex/cards-database) (licence MIT).
