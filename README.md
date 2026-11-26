# Écran de chargement — Claude RP

Page affichée par Garry's Mod pendant la connexion au serveur : logo (étoile + « Claude RP » en texte), accroche, nom du serveur et de la ville, barre de progression des téléchargements, statut en cours, panneau « À savoir » (règles clés et astuces, une toutes les 7 s) et rappel du poids de la première connexion (environ 1,9 Go).

Un seul fichier, `index.html` (environ 18 Ko) : CSS et JS intégrés, aucune police ni aucun fichier externe. Le code reste en ES5 et en CSS prudent, parce que le navigateur de GMod (Awesomium sur la branche par défaut) est un vieux Chromium. Les polices de la charte (Source Serif 4, Inter) ne sont pas embarquées : la page utilise Georgia et Segoe UI/Tahoma en repli.

## Aperçu en local

Ouvrir `index.html` dans un navigateur. Si GMod n'appelle aucun hook, la page passe en **mode démo** au bout de 1,5 s, avec des valeurs fictives et une progression simulée. Dès qu'un vrai hook arrive, la démo s'arrête.

## Mise en service

GMod doit charger la page **en HTTP(S)** : un fichier local ne marche pas. Dans la config du serveur (`server.cfg`) :

```
sv_loadingurl "https://…/index.html"
```

L'hébergement reste à choisir avec la tâche d'hébergement. Deux options : GitHub Pages, ou l'espace web de l'hébergeur du serveur de jeu.

## Hooks JS implémentés

GMod appelle ces fonctions globales si elles existent. Chacune est protégée (`try/catch`) et peut ne jamais être appelée.

| Fonction | Effet |
|---|---|
| `GameDetails(servername, serverurl, mapname, maxplayers, steamid, gamemode, volume, language)` | Nom du serveur, nombre de places, map technique en petit sous « Ville de Claude » |
| `SetFilesTotal(total)` | Nombre total de fichiers ; la barre devient déterminée |
| `SetFilesNeeded(needed)` | Fichiers restants ; met à jour la barre, le pourcentage et le compteur |
| `DownloadingFile(fileName)` | Affiche le fichier en cours de téléchargement |
| `SetStatusChanged(status)` | Ligne de statut. Les statuts anglais courants sont traduits, les autres restent tels quels |

Mouvement : fondus de 200 à 250 ms, rien du tout si le système demande de réduire les animations (`prefers-reduced-motion`).
