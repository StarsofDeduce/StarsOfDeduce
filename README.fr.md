<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header.svg">
    <img src="./assets/profile-header.svg" alt="StarsofDeduce — Répertoire Personnel d'Opérations" width="100%">
  </picture>
</p>

<p align="center">
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <strong>Français</strong>
</p>

<p align="center">
  <a href="https://starsofdeduce.github.io/"><strong>Site Web</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/StarsofDeduce?tab=repositories"><strong>Dépôts</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/StarsofDeduce/SKILL"><strong>Agent Skills</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/StarsofDeduce/StarsOfDeduce/issues"><strong>Contact</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-AI%20Agent%20Infra-1267b5?style=flat-square" alt="AI Agent Infra">
  <img src="https://img.shields.io/badge/Platform-Windows%20Systems-1f6feb?style=flat-square" alt="Windows Systems">
  <img src="https://img.shields.io/badge/Principle-0--Token%20Local--First-2782d5?style=flat-square" alt="0-Token Local-First">
  <a href="https://starsofdeduce.github.io/"><img src="https://img.shields.io/badge/Site-starsofdeduce.github.io-1a7f9c?style=flat-square" alt="Personal Website"></a>
</p>

---

## Dossier Personnel

> Bâtir de l'ordre à la croisée du code, des systèmes et des interfaces.

Développeur indépendant concentré sur deux axes durables : **l'infrastructure d'ingénierie locale pour agents IA** (moteurs 0-Token, hooks multi-hôtes, serveurs MCP minimalistes et mémoire de projet sous budget strict) et **les utilitaires système Windows**. Je laisse volontairement la complexité dans les couches basses afin que les interfaces restent claires, sobres et sans friction.

| BASE | AXE | PRINCIPES |
| :--- | :--- | :--- |
| GitHub · Windows | Infra Agent IA & Efficacité Windows | Local-First 0-Token · Git propre · UI sobre |

---

## Systèmes Déployés

<p align="center">
  <img src="./assets/project-grid.svg" alt="Matrice des systèmes StarsofDeduce" width="100%">
</p>

### 01 · Infrastructure & Mémoire pour Agents IA

| ID | Projet | Problème résolu | Stack |
| :---: | :--- | :--- | :--- |
| <code>AGENT&#8209;01</code> | [**Project_Criterion**](https://github.com/StarsofDeduce/Project_Criterion) | Moteur adaptatif de standards d'ingénierie pour agents IA : noyau local `<50 ms` sans token, hooks multi-hôtes et micro-compétences à la demande | `TypeScript`<br>`Hooks · MCP` |
| <code>AGENT&#8209;02</code> | [**Project_Memory**](https://github.com/StarsofDeduce/Project_Memory) | Moteur de mémoire projet inter-sessions à budget fixe (6 sections, `/memoff` sans fuite en lecture, routage par tranches 0-Token) | `TypeScript`<br>`Local Core · MCP` |
| <code>AGENT&#8209;03</code> | [**Project_Criterion_Team**](https://github.com/StarsofDeduce/Project_Criterion_Team) | Gouvernance d'équipe Git-native pour agents IA : plancher de règles verrouillé, packs partagés, contrôle local & porte CI PR | `TypeScript`<br>`CI Action · SARIF` |
| <code>AGENT&#8209;04</code> | [**SKILL**](https://github.com/StarsofDeduce/SKILL) | Collection curatée de 26 compétences d'agents IA classées en 8 domaines avec installateur sans dépendance | `Node.js`<br>`Agent Skills` |

### 02 · Utilitaires Bureau & Système Windows

| ID | Projet | Problème résolu | Stack |
| :---: | :--- | :--- | :--- |
| <code>SYS&#8209;01</code> | [**Aplomb**](https://github.com/StarsofDeduce/Aplomb) | Centrage de fenêtres Windows au pixel près avec compensation DWM, sélecteur à vignettes et centrage automatique événementiel | `Python · PySide6`<br>`Win32` |
| <code>SYS&#8209;02</code> | [**Tar V**](https://github.com/StarsofDeduce/Tar-V) | Panneau de lancement local Windows rapide, sobre et strictement cloisonné (sandbox & CSP) pour applications, jeux et raccourcis | `Electron · Node.js`<br>`Win32` |
| <code>SYS&#8209;03</code> | [**vpngate2usque**](https://github.com/StarsofDeduce/vpngate2usque) | Outil Python sans dépendance pour filtrer VPNGate, sonder la poignée de main OpenVPN et importer via Windows DPAPI dans Usque | `Python · Tkinter`<br>`DPAPI` |
| <code>SYS&#8209;04</code> | [**WindHawk**](https://github.com/StarsofDeduce/WindHawk) | Collection de mods Windhawk pour bureau et Explorateur Windows : masquage d'icônes, menu Démarrer acrylique et collage d'images | `C++`<br>`System Hooks` |

### 03 · Forks & Site Personnel

| ID | Projet | Présentation | Stack |
| :---: | :--- | :--- | :--- |
| <code>EXT&#8209;01</code> | [**CFPilot (Fork UI)**](https://github.com/StarsofDeduce/CFPilot) | Fork multiplateforme de `xmwengxing/CFPilot` doté des thèmes *Nocturnal Marine* (sombre) & *Soft Mist* (clair) | `TypeScript · Go`<br>`Android` |
| <code>EXT&#8209;02</code> | [**StarsofDeduce.github.io**](https://github.com/StarsofDeduce/StarsofDeduce.github.io) | Archive système personnelle et blog technique avec CSP stricte, dépendances verrouillées par SHA-256 et Sveltia CMS | `HTML/CSS · JS`<br>`CSP` |

---

## Stack Technique

| Couche | Technologies & Outils |
| :--- | :--- |
| **Infra Agent & Automatisation** | `TypeScript` · `Node.js (>=20)` · `Stdio MCP` · `Lifecycle Hooks` · `GitHub Actions` |
| **Bureau & Système Natif** | `Python` · `PySide6` · `C++` · `Win32 API` · `DWM` · `Electron` · `PowerShell` |
| **Interface & Web Statique** | `HTML5` · `CSS3` · `JavaScript` · `SVG` · `CSP stricte` · `Sveltia CMS` |

---

## Archives & Notes

Les notes de conception, limites d'implémentation et choix techniques sont publiés sur mon [**site personnel**](https://starsofdeduce.github.io/). Aucun widget statistique superflu : uniquement un répertoire clair de ce que je construis et pourquoi.

<p align="center">
  <a href="https://starsofdeduce.github.io/">
    <img src="./assets/status-strip.svg" alt="Archive en ligne — starsofdeduce.github.io" width="100%">
  </a>
</p>
