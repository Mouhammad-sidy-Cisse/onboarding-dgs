# Notes TP Docker et Git — Mouhammad Sidy Cissé

## Contexte
Dans le cadre de la validation de mon DUT2 Télécommunications et Réseaux 
à l'École Supérieure Polytechnique (ESP) de Dakar, j'ai effectué un stage 
de fin d'études au sein de l'entreprise Dynamic Global Services (DGS), 
située au Point E à Dakar. Ce stage a débuté le 9 juin 2026, sous la 
supervision de M. Babacar Mbaye Fall.

## Ce que j'ai réalisé
- TP1 : Lancement de mon premier conteneur avec hello-world
- TP2 : Lancement d'un serveur nginx avec mapping de port
- TP3 : Entrée dans un conteneur et exploration des fichiers
- TP4 : Création de ma propre image Docker avec un Dockerfile
- TP5 : Utilisation de docker-compose pour lancer un environnement
- Défi 403 : Résolution d'une erreur 403 Forbidden

## Ce que j'ai appris
- Comment fonctionne un conteneur Docker
- Le mapping de ports entre la machine et le conteneur
- Comment créer une image personnalisée avec un Dockerfile
- Comment utiliser docker-compose pour orchestrer des services
- Les permissions de fichiers sous Linux et leur impact sur nginx
- Les commandes de base Git et GitHub

## Difficultés rencontrées et solutions

### Difficulté 1 — TP5 docker compose
La commande `docker compose up -d` ne fonctionnait pas.
**Solution :** Utiliser `docker-compose up -d` avec un tiret,
car l'environnement utilisait une ancienne version de Docker Compose.

### Difficulté 2 — Défi 403
La commande `echo` refusait d'écrire le fichier index.html
à cause du caractère spécial `!`.
**Solution :** Utiliser `printf` à la place de `echo`.

### Difficulté 3 — Docker en ligne
Docker Desktop ne se lançait pas sur mon poste Windows.
**Solution :** Utilisation de Killercoda (environnement Ubuntu en ligne)
avec l'accord de l'encadrant M. Babacar Mbaye Fall.

## Défi 403 — Causes et corrections
- **Cause 1 :** Les permissions du fichier `index.html` étaient à `000`,
  nginx ne pouvait pas lire le fichier.
  **Correction :** `chmod 644 html/index.html`
- **Cause 2 :** Le fichier `index.html` ne contenait pas le bon contenu
  à cause de l'erreur avec `echo`.
  **Correction :** Utiliser `printf` pour créer le fichier correctement.

## Lien du dépôt GitHub
https://github.com/Mouhammad-sidy-Cisse/onboarding-dgs