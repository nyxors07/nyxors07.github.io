---
title: "TryHackMe — Nom de la room"
date: 2026-12-12 16:00:00 +0100
categories: [TryHackMe, Pre Security]
tags: [linux, nmap, web]
description: "Writeup de la room Nom de la room sur TryHackMe."
media_subpath: /assets/img/posts/nom-de-la-room/
---

## Infos

| | |
|---|---|
| **Plateforme** | TryHackMe |
| **Room** | [Nom de la room](https://tryhackme.com/room/xxx) |
| **Difficulté** | Easy |
| **Thèmes** | Énumération, web, élévation de privilèges |

> Les flags ne sont pas publiés : ce writeup montre la démarche, pas les réponses.
{: .prompt-info }

## Énumération

Scan des ports ouverts :

```bash
nmap -sC -sV -oN nmap.txt 10.10.X.X
```

![Résultat du scan nmap](nmap.png)
_Ports 22 (SSH) et 80 (HTTP) ouverts_

Ce que j'en retiens : ...

## Accès initial

Démarche, outils utilisés, pourquoi ça marche.

```bash
gobuster dir -u http://10.10.X.X -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

> Point clé : expliquer la faille en une phrase.
{: .prompt-tip }

## Élévation de privilèges

```bash
sudo -l
```

Explication de la piste trouvée et de l'exploitation.

> Erreur que j'ai faite / piège à éviter.
{: .prompt-warning }

## Leçons retenues

- ...
- ...

## Commandes utiles

| Commande | Rôle |
|---|---|
| `nmap -sC -sV` | Scripts par défaut + détection des versions |
| `sudo -l` | Lister ce que l'utilisateur peut lancer en sudo |
