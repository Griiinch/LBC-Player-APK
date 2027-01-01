# LBC Player

Application IPTV pour **Android TV, Google TV, box Android, téléphones et tablettes** (Android 5.0 et plus).

## ⬇️ Télécharger

**[Télécharger LBC Player 2.9.2 (APK)](https://raw.githubusercontent.com/Griiinch/LBC-Player-APK/main/LBC-Player.apk)**

Lien direct (le téléchargement démarre tout de suite, toujours la dernière version) :

```
https://raw.githubusercontent.com/Griiinch/LBC-Player-APK/main/LBC-Player.apk
```

## Mises à jour

À partir de la 2.4, l'application se met à jour toute seule : à l'actualisation des playlists (ou avec « Rechercher une mise à jour » dans le menu profil), elle propose la nouvelle version et l'installe en un clic.
Depuis la 2.3 ou avant, installez la 2.4 une fois avec le lien ci-dessus.

## Installation

1. Téléchargez l'APK sur l'appareil (ou copiez-le avec une clé USB, ou avec l'application « Downloader » sur Google TV).
2. Autorisez l'installation d'applications inconnues pour l'application qui ouvre le fichier.
3. Ouvrez l'APK et installez. Les mises à jour s'installent par-dessus l'ancienne version sans perdre les réglages.

## Vérifier le fichier

- Version : 2.9.2 (code 128)
- SHA-256 de l'APK : `37b1bdd9ac4f79ef3ecaa5b875dca5e15389f5640831f472197f7758ed74e424`
- Certificat de signature (SHA-256) : `17421264620104d968d6430f2af6d49748f688261467770edfe0aa4f62e865ee`

## Historique des versions

### Nouveautés 2.9.2 — « Passer l'intro » retiré

- Le bouton « Passer l'intro » est retiré du lecteur
- « Épisode suivant » reste : sélection directe dans les 5 dernières minutes et écran au début du générique de fin
- Moins de requêtes vers les bases en ligne

### Nouveautés 2.9.1 — Correction

- « OK pour regarder » et « Mets Lupin » lancent bien le titre : LBC Launcher affichait « Ouverture impossible ».
- Les questions à LBC Assistant ne font aucune demande au serveur de la playlist.

### Nouveautés 2.9.0 — Commandé par LBC Assistant

- « Mets Lupin » ou « Mets TF1 » lance directement le titre (avec LBC Launcher 5.3.0).
- « Je regarde quoi ce soir ? » propose des idées prises dans ta playlist.
- « Pause », « Avance de 5 minutes », « Reprends du début » agissent sur la lecture.

### Nouveautés 2.8.3 — « Épisode suivant » au bon moment

- Dans les 5 dernières minutes, les commandes du lecteur s'ouvrent sur « Épisode suivant »
- L'écran « Épisode suivant » arrive au début du générique de fin (chapitres, TheIntroDB / IntroDB, ou appris sur la série)
- Aucune requête en plus : le générique vient de la même réponse que l'intro

### Nouveautés 2.8.2 — Les mêmes avatars que LBC Launcher

- « Logo du profil » : photo par défaut, neuf LBCMoji et vingt emoji 3D, rangés par catégories
- Les 48 anciens avatars sont supprimés ; chacun repart sur la photo par défaut
- Le mode Enfants garde ses 18 personnages

### Nouveautés 2.8.1 — Reprendre la lecture plus épuré

- Pour un épisode : seulement la série et S · E, sans l'année de la série ni le titre de l'épisode
- Sur l'accueil de l'application et sur l'accueil Android

### Nouveautés 2.8.0 — Nouveau logo

- Nouvelle bannière LBC Player dans le menu des applications Android TV / Google TV
- Le logo à l'intérieur de l'application ne change pas

### Nouveautés 2.7.9 — Images de reprise en haute qualité

- Les images de « Reprendre la lecture » envoyées à l'accueil passent de 640 à 1920 pixels au maximum
- Le grand visuel horizontal est choisi en priorité ; une affiche garde sa forme, sans bandes noires

### Nouveautés 2.7.8 — Nouveautés sur l’accueil LBC Launcher

- Les 15 derniers films et les 15 dernières séries s’affichent sur l’accueil de LBC Launcher 4.0
- Choisir une affiche sur l’accueil ouvre directement sa fiche dans LBC Player
- Partage en lecture seule : ni identifiants, ni mot de passe, ni lien de flux

### Nouveautés 2.7.7 — Correctif

- La liste des genres du menu Films / Séries ne déborde plus de son panneau
- Fondu doux aux bords, le genre sélectionné reste toujours visible

### Nouveautés 2.7.6 — Menu Films / Séries refait

- Style Apple en verre liquide, colonne des genres sombre avec raccourcis Tous, Ma liste, Nouveautés, Reprendre
- Tris en bloc segmenté, filtres par époque, « ★ 7+ » et sous-genres
- Bandeau « À la une » et sélection des cartes comme sur l'accueil
- Fond éclairé par la couleur choisie dans les paramètres

### Nouveautés 2.7.5 — Passer l'intro

- Bouton « Passer l'intro » / « Passer le récap » pendant le générique des épisodes (touche OK), qui disparaît après 15 s.
- Badges de séries : NOUVEL ÉPISODE, NOUVELLE SAISON (saison entière), NOUVEAUX ÉPISODES, NOUVEAU.
- Rangées « Parce que tu as regardé… » sur l'accueil.
- Journal des erreurs dans le profil, ménage automatique chaque semaine.

### Nouveautés 2.7.4 — Genres venus d'internet

- Films et séries rangés par genre d'après Wikidata (la base de Wikipédia) : le genre le plus cité l'emporte ; dans le doute, le genre du fournisseur est gardé. Aucune requête vers le serveur IPTV.

### Nouveautés 2.7.3 — « Continuer à regarder » sans doublons

- Google TV : un seul épisode par série ; le précédent disparaît quand on passe au suivant, et les doublons existants sont retirés au lancement.

### Nouveautés 2.7.2 — Position gardée dans les catégories

- En revenant d’une fiche, ou après un appui long pour Ma liste, la grille reste sur le même titre avec le même tri.

### Nouveautés 2.7.1 — Disney Channel Movie

- Univers Disney : rangée « Disney Channel Movie » tout en haut, 132 téléfilms de 1997 à 2026 par date de sortie (High School Musical, Camp Rock, Lemonade Mouth, Descendants, Zombies…).

### Nouveautés 2.7.0 — Top 10, Accueil et Star Wars

- Top 10 avec des titres vraiment récents ; avec la clé TMDB, les tendances de la semaine présentes dans la playlist d'abord.
- Accueil : Nouveaux films et Nouvelles séries au-dessus des Top 10 ; plus d'animation ni de documentaires dans les suggestions.
- Bande-annonce 60 % moins forte, sans voile de couleur ; fond Films/Séries plus doux ; logo de chargement sur TV.
- Univers Star Wars : plus d'épisodes reconnus.

### Nouveautés 2.6.9 — Avance rapide sans erreur de connexion

- Les appuis sur −15 / +15 et ⏪ ⏩ sont regroupés en une seule requête, espacée d'au moins 1,5 s de la précédente : plus d'erreur « connexions 1/1 ».
- Si le serveur refuse quand même, la lecture reprend seule au bon endroit.

### Nouveautés 2.6.8 — Numéros de chaînes

- Liste TV : les numéros à 3 ou 4 chiffres ne chevauchent plus le nom de la chaîne.

### Nouveautés 2.6.7 — Reprendre la lecture plus soigné

- Infos de l'aperçu plus claires : titre compact, année, 2 genres, durée, barre de progression et temps restant.
- Séries : « Nom - S04E01 - Titre » affiché en titre + « S4 E1 · Titre ».
- Bande-annonce muette tant qu'elle est cachée ; les infos s'effacent pendant qu'elle joue.

### Nouveautés 2.6.6 — Mise à jour de test

- Vérifie que l'appli trouve et propose seule les nouvelles versions (aucun autre changement).

### Nouveautés 2.6.5 — Mises à jour trouvées plus vite

- L'appli cherche une nouvelle version à chaque lancement, puis toutes les 3 h si elle reste ouverte.
- « Rechercher une mise à jour » redemande directement à GitHub si la copie en cache n'est pas encore à jour.

### Nouveautés 2.6.4 — Suggestion plus grande et aux couleurs du film

- Cadre de la suggestion 10 % plus haut ; le fond autour prend les couleurs de son image.
- Sans reprise de lecture : la première catégorie dépasse, et la page change en descendant.
- Aperçu « Reprendre la lecture » avec l'image de la fiche du film.
- Bande-annonce affichée sans le titre YouTube du début, arrêtée avant les suggestions de fin.

### Nouveautés 2.6.3 — Fond en couleur, grande photo et bande-annonce

- Fond en dégradé de la couleur choisie dans « Couleur » (Accueil, Films, Séries).
- Reprendre la lecture : sur une carte, la photo du film remplit l'écran avec titre, épisode et temps restant.
- Bande-annonce lancée automatiquement après 5 s sur la même carte, arrêtée dès qu'on bouge.

### Nouveautés 2.6.2 — Grande carte à l'accueil, barre du haut et recherche revues

- Accueil : la suggestion devient une grande carte arrondie.
- Films et Séries : plus de suggestion ni de « Reprendre la lecture » ; ordre Ma liste, Nouveautés, Top 10, genres.
- Rechercher et Actualiser en haut à gauche, logo du profil seul à droite (5 % plus grand).
- Recherche : touches ' : ( ) sur le clavier 123, passage direct Effacer ↔ début du clavier, dictée en verre style Apple.
- Actualiser : si une mise à jour existe, elle passe d'abord, puis la playlist s'actualise.
- Menu « Logo du profil » fluide et dessin de l'interface optimisé.

### Nouveautés 2.6.1 — Univers Marvel en 6 rangées

- Films du MCU dans l'ordre chronologique et par date de sortie.
- Rangées Saga de l'Infini, Saga du Multivers, X-Men et Séries.

### Nouveautés 2.6 — Fiche acteur, voile derrière les épisodes

- Un clic sur un acteur de la Distribution ouvre sa fiche style Apple : photo, métier, biographie (Wikipédia) et ses films et séries présents dans la playlist.
- En cherchant un acteur dans Recherche, sa carte « Voir la fiche » arrive en premier.
- Lecteur : voile sombre en fondu derrière la rangée Épisodes.

### Nouveautés 2.5 — Fiche série sur l'épisode en cours, épisodes vus, bouton Épisode suivant
- La fiche série s'ouvre sur la saison en cours, la sélection va sur l'épisode à reprendre (marqué « En cours » avec sa barre) et la page remonte pour voir les épisodes en entier.
- Check vert sur les épisodes vus : jusqu'au bout, arrivé au générique, ou laissé pour l'épisode suivant.
- Lecteur : nouveau bouton rond ⏭ « Épisode suivant » à côté de +15 s.

### Nouveautés 2.4.9 — Plus de boutons retour, menu TV sur la catégorie épinglée
- Tous les boutons retour à l'écran sont retirés : la touche Retour de la télécommande suffit.
- Menu TV : la catégorie par défaut ou épinglée reste sélectionnée et visible, même tout en bas d'une longue liste.
- Le focus arrive directement sur les chaînes.

### Nouveautés 2.4.8 — « Retournée » passe par l'affichage direct

- Avec « Retournée », la vidéo est envoyée directement à l'écran, comme dans VLC : nette et à l'endroit sur les box concernées (Bbox).
- La reconnaissance de la Bbox par son nom (2.4.7) est retirée.

### Nouveautés 2.4.7 — Lecteur net et à l'endroit sur Bbox

- Sur une Bbox Bouygues, la vidéo est envoyée directement à l'écran : plus nette et à l'endroit, sans réglage.
- Rien ne change sur les autres appareils.

### Nouveautés 2.4.6 — « Retourner l'image » sans effet miroir

- « Retournée » inverse maintenant l'image de haut en bas : sur Bbox, l'image et les écritures reviennent à l'endroit.

### Nouveautés 2.4.5 — Option « Retourner l'image »

- Dans le lecteur, menu Format d'image : rubrique Orientation, « Normale » ou « Retournée ».
- Pour les box dont la vidéo s'affiche à l'envers (Bbox Bouygues) : réglé une fois, gardé sur l'appareil.

### Nouveautés 2.4.4 — Orientation fixe sur TV

- Correction de l'image retournée sur certaines TV et box : elles restent en paysage fixe, comme avant la 2.0. Les téléphones tournent toujours avec l'appareil.

### Nouveautés 2.4.3 — Correction de l'image retournée

- Sur certaines TV, l'image de toutes les vidéos se retournait pendant la lecture : c'est corrigé.
- L'aperçu de l'avance rapide montre l'affiche pour les flux (la vraie image reste pour les films téléchargés).

### Nouveautés 2.4.2 — Correction de l'image à l'envers

- Certains films et épisodes s'affichaient la tête en bas : l'image est maintenant remise à l'endroit automatiquement.

### Nouveautés 2.4.1 — Mise à jour test

- Version de test pour essayer la mise à jour automatique sur les appareils en 2.4 : aucun autre changement.

### Nouveautés 2.4 — Mises à jour automatiques

- À l'actualisation des playlists, l'application vérifie s'il existe une nouvelle version sur GitHub (dépôt LBC-Player-APK).
  - Une seule petite requête, jamais vers le serveur IPTV.
  - Au plus toutes les 12 h, ou toutes les 10 min quand on appuie sur Actualiser.
- Fenêtre en verre « Mise à jour disponible » avec les nouveautés, puis **Mettre à jour** ou **Plus tard** (redemandé au bout de 24 h).
- Téléchargement avec barre de progression et bouton Annuler.
  - Le fichier est vérifié (taille, empreinte SHA-256, nom et version de l'application) avant l'installation.
- **Installer** ouvre la confirmation d'Android. Les profils, playlists et réglages sont conservés.
  - La première fois, Android demande d'autoriser LBC Player à installer des applications ; l'application ouvre directement ce réglage.
- En cas de souci (pas d'internet, fichier abîmé), un message simple et **Réessayer** : l'application ne plante jamais.
- Menu profil : nouveau bouton **Rechercher une mise à jour** (version installée affichée à droite) pour vérifier tout de suite.

### Nouveautés 2.3 — Nouveaux avatars enfants

- Les 18 avatars du mode Enfants sont redessinés, chacun avec son décor :
  - Pompon (boule rose), Biscotte (cookie), Zigzag (petit éclair), Mochi (mochi lapin), Plume (bébé oiseau), Tagada (fraise) ;
  - Noisette (écureuil), Grelot (chaton), Pistache (bébé dragon), Bulle (poisson rouge), Caramel (nounours), Filou (renardeau) ;
  - Myrtille, Cosmo (fusée), Praline (cupcake), Galopin (poney), Kiwi et Doudou (chiot en peluche).
- Ils sont dans le même style que les avatars adultes : ombre douce, relief, grands yeux brillants et joues roses.
- Chaque enfant garde son nom et prend automatiquement son nouveau personnage.
- Tout est dessiné dans l'application : aucune requête en plus.

### Nouveautés 2.2 — Avatars retravaillés avec leur décor

- Chaque avatar a maintenant **son propre décor** : prairie, forêt d'automne, savane au coucher du soleil, jungle, banquise, fond marin, espace, cimetière la nuit, jardin fleuri, dojo, bateau pirate, montagnes enneigées…
- Les personnages sont **retravaillés** : ombre douce sous le personnage, relief (lumière en haut, ombre en bas), yeux plus vivants avec deux reflets, et un léger halo pour rester lisibles en petit.
- La chauve-souris dans sa grotte ne change pas.
- Tout est dessiné dans l'application : aucune image à télécharger, aucune requête en plus.

### Nouveautés 2.1.1 — Avatar chauve-souris

- L'avatar **Tortue** devient une **Chauve-souris** dans sa grotte : stalactites, stalagmites, lumière chaude et petits cristaux bleus. Les profils qui avaient la tortue passent directement à la chauve-souris.

### Nouveautés 2.1 — Menu Reprendre, aperçu en avance rapide et Univers style Apple

- **Reprendre la lecture** : nouveau menu en verre liquide sur appui long d'une carte.
  - La carte reste éclairée devant l'écran assombri (et flouté sur Android 12+).
  - Actions : **Reprendre** (avec la minute), **Recommencer** depuis le début, **Voir la fiche** / **Voir la série**, et **Retirer de la reprise** en rouge.
  - Retour ferme sans rien retirer.
  - Notification « Retiré de la reprise · titre ».
- **Lecteur, avance rapide** : vignette en verre liquide au-dessus du curseur avec l'image, l'heure visée et l'écart (« + 7 min 45 · avance ×4 »). Aucune requête en plus :
  - film téléchargé : vraie image lue dans le fichier ;
  - en streaming : petites images gardées pendant la lecture (toutes les 10 s), donc vraie image en reculant ;
  - ailleurs : l'affiche du titre adoucie, déjà en mémoire.
- **Univers** (pages des sagas), la Recherche et ses boutons ne changent pas :
  - compteurs en capsules de verre ;
  - badge « Dans ta playlist » / « Absent de ta playlist » ;
  - boutons Lecture / Fiche / Ma liste en verre, blancs à la sélection ;
  - barre des sections en verre qui suit la rangée ;
  - affiches avec bord, reflet et étiquette ABSENT en verre, et reflet animé à la sélection.

