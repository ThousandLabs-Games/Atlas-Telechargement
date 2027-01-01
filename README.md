# Atlas

![Atlas](logo.png)

L'assistant personnel de Thousand Labs pour Android. Il agit sur le téléphone à la voix ou au clavier. Deux modes au choix, en haut de l'écran : En ligne, pour discuter et poser des questions, et Hors ligne, où rien ne sort du téléphone.

**[Télécharger la dernière version](https://github.com/ThousandLabs-Games/Atlas-Telechargement/raw/main/Atlas.apk)** · version 1.3, 93 Mo · Android 10 ou plus récent

## Ce qu'il fait
- Alarmes, minuteurs, rappels, agenda, lampe, son, luminosité, mode silencieux, ouverture d'applis
- Notes, listes, calculs, conversions, compte à rebours
- Modes à composer soi-même (« mode exposé »), ordres programmés (« tous les jours à 22 h… »), règles (« quand la batterie passe sous 20 %… »)
- Appels et messages préparés, toujours avec accord
- Retour en arrière : « remets comme avant »
- Apprentissage : « quand je dis on décolle, ça veut dire mode cours », et un espace Intelligence à remplir soi-même
- Commande de [Sunny Deck](https://github.com/ThousandLabs-Games/Sunny-Deck) : clim, télé, tableau, classe (version 3.10 ou plus récente)
- Discussion suivie et réponses aux questions, en ligne
- Dictée : le texte s'écrit en direct, puis on l'envoie ou on le corrige
- Aide sur les applis Thousand Labs, tirée de leurs guides, même sans réseau

## Ce qu'il ne fait pas
Il ne lit ni les messages, ni les notifications, ni l'écran. Il n'écrit aucun son dans un fichier. Il ne touche pas aux applis d'argent. Il n'installe rien. Chaque action est notée dans un journal, et chaque capacité a son interrupteur.

## Ce qui part en ligne
Seulement en mode En ligne, vers un gardien chez Cloudflare qui n'obéit qu'à un téléphone et ne garde rien :
- le texte de la demande et les six derniers échanges, noms et numéros masqués ;
- le son d'une dictée, après un appui sur le micro. Dans une voix, les noms ne peuvent pas être masqués. Cet envoi a son interrupteur.

Jamais : messages, fichiers, contacts, souvenirs, espace Intelligence, mots de passe. Chaque envoi est dans le journal.

## Installation
1. Télécharger `Atlas.apk`, l'ouvrir et accepter l'installation.
2. Dans Atlas, menu en haut à gauche, Réglages, « Assistant par défaut », choisir Atlas.
3. Le guide « Comment faire » est dans Réglages.

## Crédits
Modèle de sens tiré de paraphrase-multilingual-MiniLM-L12-v2 (sentence-transformers, Apache 2.0). MASSIVE (Amazon, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Vosk, modèle français (Alpha Cephei, Apache 2.0). En ligne : Whisper large v3 turbo (OpenAI, MIT) et Gemma 4 (Google), chez Cloudflare. Icônes Lucide (ISC). Police Figtree (OFL).

## Nouveautés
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

Empreinte SHA-256 du fichier : `1a9d4f36207dd124e629a178761871be5fd147056033a5e9d5422cc71aa2da9f`
