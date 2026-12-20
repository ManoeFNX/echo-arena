# ECHO ARENA

Jeu coopératif fantastique en réalité augmentée, conçu pour les téléphones. Le menu et la préparation sont en portrait ; les missions se jouent en paysage et passent en plein écran lorsque le navigateur l'autorise.

## Lancer le jeu

Le point d'entrée est **index.html** à la racine du dépôt.

Pour publier avec GitHub Pages :

1. Ouvre **Settings → Pages** dans ce dépôt.
2. Dans **Build and deployment**, sélectionne **Deploy from a branch**.
3. Choisis la branche `main` et le dossier `/(root)`.
4. Enregistre. Après publication, l'adresse prévue est :

   https://manoefnx.github.io/echo-arena/

Utilise une adresse HTTPS pour les fonctions caméra, mouvements, microphone et localisation.

## Fonctionnalités

- Menu portrait : mode solo, création de salon et rejoindre par code.
- Lobby pair-à-pair via PeerJS/WebRTC avec paramètres gérés par le chef.
- 24 équipements énergétiques fictifs avec caractéristiques de jeu.
- Illustrations vectorielles SVG différenciées selon les familles d'équipement.
- Vue d'équipement stylisée en bas de l'écran pendant la mission.
- Créatures fantastiques dessinées en SVG, dispersées dans la scène.
- Caméra arrière optionnelle.
- Missions en paysage, plein écran et verrouillage d'orientation lorsque le navigateur le permet.
- Viseur fixe au centre ; les mouvements du téléphone déplacent le panorama virtuel sans bouton de calibration. Le glissement tactile sert de solution de secours.
- Commandes réduites : viseur, recharge, tir virtuel et faisceau lumineux.
- Bouton de lampe du téléphone affiché uniquement si la caméra et le navigateur exposent la capacité `torch`.
- Paramètres de partie, commandes vocales facultatives et mode casque simplifié.

## Limites techniques connues

Cette version reste un prototype web front-end. Elle n'intègre pas encore de compte cloud, de base de données persistante, de serveur de jeu dédié ni de système anti-triche.

- Les équipements sont des objets énergétiques de science-fiction, pas des reproductions d'armes réelles. Les tirs sont des événements virtuels dirigés uniquement vers les créatures du jeu.
- Le capteur d'orientation permet de déplacer le panorama virtuel. Cette méthode n'est pas un suivi spatial AR complet et les créatures ne sont pas encore ancrées durablement à des coordonnées réelles.
- La détection fiable des murs physiques et l'occlusion du décor réel nécessitent une intégration AR native (ARKit/ARCore) ou une API de profondeur compatible. Les obstacles actuels sont simulés dans le jeu ; ils ne garantissent pas la détection des murs réels.
- Le plein écran et le verrouillage paysage dépendent du navigateur. Sur certains appareils, il faut tourner le téléphone manuellement ; le jeu affiche alors un rappel.
- Le mode casque est une vue stéréoscopique simplifiée, pas une intégration VR complète.
- La lampe utilise uniquement la LED du téléphone lorsque le navigateur confirme la prise en charge du flash. Elle n'est pas présentée comme une lampe montée sur une vraie arme.
- Les salons utilisent PeerJS et une infrastructure de signalisation publique. Les connexions peuvent échouer selon le réseau ou les restrictions NAT. Une infrastructure STUN/TURN et un serveur dédié seront nécessaires pour une version publique robuste.
- Le profil est local à l'appareil et n'est pas synchronisé entre téléphones.

## Confidentialité

Aucun compte e-mail ou mot de passe n'est demandé. Le pseudo, l'avatar, le score local et le choix d'équipement sont enregistrés dans le stockage local du navigateur. La localisation est facultative ; seule une zone arrondie est affichée dans l'interface et elle n'est pas envoyée au lobby. Les autorisations caméra et microphone sont demandées uniquement au démarrage ou à l'activation d'une fonction concernée.

## Technologies

HTML, CSS, JavaScript, PeerJS/WebRTC et les API web du navigateur (MediaDevices, Geolocation, DeviceOrientation, Web Speech et Screen Orientation lorsqu'elles sont disponibles).
