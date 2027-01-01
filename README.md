# Atlas

![Atlas](logo.png)

L'assistant personnel de Thousand Labs pour Android. Il agit sur le téléphone à la voix ou au clavier. Deux modes au choix, en haut de l'écran : En ligne, pour discuter et poser des questions, et Hors ligne, où rien ne sort du téléphone.

**[Télécharger la dernière version](https://github.com/ThousandLabs-Games/Atlas-Telechargement/raw/main/Atlas.apk)** · version 1.5, 94 Mo · Android 10 ou plus récent

## Ce qu'il fait
- Alarmes, minuteurs, rappels, agenda, lampe, son, luminosité, mode silencieux, ouverture d'applis
- Notes, listes, calculs, conversions, compte à rebours
- Modes à composer soi-même (« mode exposé »), ordres programmés (« tous les jours à 22 h… »), règles (« quand la batterie passe sous 20 %… »)
- Appels et messages préparés, toujours avec accord
- Retour en arrière : « remets comme avant »
- Apprentissage : « quand je dis on décolle, ça veut dire mode cours », et un espace Intelligence à remplir soi-même
- Commande de [Sunny Deck](https://github.com/ThousandLabs-Games/Sunny-Deck) : clim, télé, tableau, classe (version 3.11 ou plus récente pour le dessin)
- Mode Tableau : « page 3 », « agrandis », « écris Chapitre 2 », « dessine un chapeau de paille »
- Dessin au tableau : plus de neuf cents objets en couleurs sans Internet ; en ligne, il dessine aussi le reste (« refais-le mieux », « ajoute un ruban rouge »)
- Documents d'[All Blue](https://github.com/ThousandLabs/All-Blue) : les trouver, les projeter, les faire lire (dernière version d'All Blue)
- Discussion suivie et réponses aux questions, en ligne
- Dictée : le texte s'écrit en direct, puis on l'envoie ou on le corrige
- Aide sur les applis Thousand Labs, tirée de leurs guides, même sans réseau

## Ce qu'il ne fait pas
Il ne lit ni les messages, ni les notifications, ni l'écran. Il n'écrit aucun son dans un fichier. Il ne touche pas aux applis d'argent. Il n'installe rien. Chaque action est notée dans un journal, et chaque capacité a son interrupteur.

## Ce qui part en ligne
Seulement en mode En ligne, vers un gardien chez Cloudflare qui n'obéit qu'à un téléphone et ne garde rien :
- le texte de la demande et les six derniers échanges, noms et numéros masqués, et le genre de chose en cours (« un document est au tableau », sans son nom) ;
- le son d'une dictée, après un appui sur le micro. Dans une voix, les noms ne peuvent pas être masqués. Cet envoi a son interrupteur.
- pour un dessin libre : le nom de l'objet, la retouche demandée et, pour une retouche, le dessin à retoucher.

Jamais : messages, fichiers, noms de documents trouvés sur le téléphone, contacts, souvenirs, espace Intelligence, mots de passe. Chaque envoi est dans le journal.

## Installation
1. Télécharger `Atlas.apk`, l'ouvrir et accepter l'installation.
2. Dans Atlas, menu en haut à gauche, Réglages, « Assistant par défaut », choisir Atlas.
3. Le guide « Comment faire » est dans Réglages.

## Crédits
Dessins : [Fluent Emoji](https://github.com/microsoft/fluentui-emoji) (Microsoft, MIT), [Lucide](https://lucide.dev) (ISC). Dessin libre : Qwen3.8 chez Cloudflare. Modèle de sens tiré de paraphrase-multilingual-MiniLM-L12-v2 (sentence-transformers, Apache 2.0). MASSIVE (Amazon, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Vosk, modèle français (Alpha Cephei, Apache 2.0). En ligne : Whisper large v3 turbo (OpenAI, MIT) et Gemma 4 (Google), chez Cloudflare. Icônes Lucide (ISC). Police Figtree (OFL).

## Nouveautés
### 1.5

- Plus de neuf cents dessins en couleurs, même sans Internet : chapeau de paille, baobab, château, drapeau du Sénégal
- En ligne, il dessine aussi ce qu'il n'a pas, puis le retouche : « refais-le mieux », « ajoute un ruban rouge », « plus grand », « en bleu »
- « Fais un dessin au hasard » en tire un au sort
- Il ne fait plus un schéma quand on lui demande un dessin

Un dessin libre reste simple, prend une dizaine de secondes et compte environ comme sept questions. « Improvise » reprend le dernier objet demandé.

Se pose par-dessus la 1.4 : réglages, voix apprise et enregistrement sont gardés.

### 1.4

- Mode Tableau : « prends le contrôle du tableau », et les ordres vont au tableau jusqu'à « rends le tableau »
- Il dessine au tableau : 221 objets et des schémas, tracés peu à peu, puis « ajoute une étape », « mets-le en vert »
- Il trouve les documents dans All Blue, les projette ou les fait lire à voix haute
- Il suit la conversation : « ce document », « le deuxième », « non, l'autre », « reviens au document »
- Plusieurs étapes d'un coup : « trouve le cours de macro, mets-le au tableau page 12 et agrandis »
- « Comment je connecte mon téléphone au tableau ? » : il guide, une étape à la fois
- La fenêtre tirée vers le haut devient la vraie appli, présente dans les applis récentes
- Plus rapide en ligne, et un ordre simple dicté se fait sans Internet
- Discussion plus agréable : il dit ce qu'il fait, un bouton l'arrête, l'écran ne saute plus, le texte en cours n'est plus perdu

Ses limites : il ne voit pas le tableau, et ne dessine que sur la page de Sunny Deck. Hors ligne, il comprend moins bien les longues phrases.

Se pose par-dessus la 1.3 : réglages, voix apprise et enregistrement sont gardés. Mettre d'abord à jour Sunny Deck (3.11) et All Blue.

### 1.3

- Mode En ligne ou Hors ligne, au choix en haut de l'écran. Hors ligne automatique sans réseau, en panne ou quand le quota du jour est vide
- En ligne, il suit la discussion, répond aux questions et fait plusieurs choses d'un coup
- Nouvelle dictée : appuyer, voir le texte s'écrire, envoyer ou corriger. Rien ne part tout seul
- En ligne, la dictée est transcrite par Whisper large v3 turbo
- Il connaît les applis Thousand Labs : « comment je signe un PDF dans All Blue ? »
- Hors ligne, il comprend « règle 5 alarmes entre 10 h et 11 h », « et une autre à 8 h », et retient ce qu'il a compris en ligne
- Il pose une vraie question quand il hésite
- Page Utilisation : ce qu'il reste pour la journée, en pourcentage
- Réglages, « Qui écoute » : dit quel moteur transcrit la voix

Se pose par-dessus la 1.2 : réglages, voix apprise et enregistrement sont gardés. L'écoute ne démarre plus toute seule à l'ouverture : un appui sur le micro, ou un réglage.

### 1.2

- Comprend beaucoup mieux sans Internet, même les tournures qu'il n'a jamais vues
- Apprend : « quand je dis… ça veut dire… », « non, je voulais dire… », « garde ça en mémoire »
- Espace Intelligence, avec import relu ligne par ligne avant d'être ajouté
- Voix au choix parmi celles du téléphone
- Fenêtre qui suit le doigt : vers le haut pour le plein écran, vers le bas pour fermer
- « Dis Atlas » pendant le temps voulu, et « Atlas, dors » pour arrêter
- Commande Sunny Deck et projette un document, avec accord
- Questions en ligne, éteintes au départ

Se pose par-dessus la 1.1 : réglages, voix apprise et enregistrement sont gardés.

### 1.1

- Assistant par défaut : s'ouvre d'un geste par-dessus les autres applis et écoute tout de suite
- Alarmes, minuteurs, rappels, notes, listes, lampe, son, luminosité, applis, calculs, conversions
- Modes à composer soi-même, ordres programmés, règles automatiques, retour en arrière
- « Dis Atlas » en charge ou pendant un temps choisi, pour une seule voix
- Tout sur le téléphone, avec un journal et un interrupteur par capacité

Empreinte SHA-256 du fichier : `30d73f697da562f986e3401b6aa9f45b881d04c5636ecfb16833f2f638f82fe8`
