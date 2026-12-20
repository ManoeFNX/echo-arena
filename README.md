# ECHO ARENA

Jeu coopératif fantastique en réalité augmentée, conçu en priorité pour les téléphones en mode portrait.

## Lancer le jeu

Le point d'entrée est **index.html** à la racine du dépôt.

Pour publier avec GitHub Pages :

1. Ouvre **Settings → Pages** dans ce dépôt.
2. Dans **Build and deployment**, sélectionne **Deploy from a branch**.
3. Choisis la branche `main` et le dossier `/(root)`.
4. Enregistre. Après le déploiement, le jeu sera disponible à l'adresse :

   https://manoefnx.github.io/echo-arena/

Le site se lance directement depuis la page d'accueil du dépôt une fois GitHub Pages activé. Utilise une adresse HTTPS pour les fonctions caméra et localisation.

## Fonctionnalités du prototype

- Interface mobile portrait.
- Mode solo avec créatures fantastiques virtuelles.
- Création et connexion à des salons par code avec PeerJS/WebRTC.
- Paramètres de partie configurables par le chef de lobby.
- 24 équipements énergétiques fictifs, avec statistiques de jeu.
- Personnalisation du viseur et de modules visuels.
- Profil local (pseudo et avatar).
- Caméra arrière optionnelle et créatures virtuelles superposées.
- Viseur tactile ou piloté par les mouvements du téléphone.
- Recharge, scan, faisceau holographique et commande vocale facultative.
- Mode casque simplifié en écran partagé.
- Localisation facultative réduite à une zone approximative calculée sur l'appareil.

## Limites techniques connues

Cette version est un prototype front-end. Elle n'intègre pas encore de compte cloud, de base de données persistante, de serveur de jeu dédié ni de système anti-triche.

- Les salons utilisent PeerJS et une infrastructure de signalisation publique. Les connexions peuvent échouer selon le réseau, le navigateur ou les restrictions NAT. Une infrastructure STUN/TURN et un serveur dédié seront nécessaires pour une version publique robuste.
- Le profil est local à l'appareil et n'est pas synchronisé entre téléphones.
- Le mode casque est une vue stéréoscopique simplifiée, pas une intégration complète à un casque VR.
- Les obstacles de cette version sont des obstacles virtuels de jeu. La détection fiable des murs et l'occlusion du décor réel exigent une intégration AR native (ARKit/ARCore) ou une API de profondeur compatible.
- La caméra affiche des éléments fantastiques virtuels. Les joueurs, les passants et les objets réels ne sont jamais des cibles. Les tirs sont uniquement des événements de jeu ; aucun accessoire physique ni flash réel du téléphone n'est activé.
- Le bouton « faisceau » produit un effet visuel dans le jeu. Il n'allume pas la lampe torche du téléphone.
- Les permissions caméra, microphone, mouvements et localisation ne sont demandées qu'à la demande. Caméra et localisation nécessitent un contexte HTTPS.

## Confidentialité

Aucun compte e-mail ou mot de passe n'est demandé. Le pseudo, l'avatar, le score local et le choix d'équipement sont enregistrés dans le stockage local du navigateur. La localisation est facultative ; seule une zone arrondie est affichée dans l'interface et elle n'est pas envoyée au lobby.

## Technologies

HTML, CSS, JavaScript, PeerJS/WebRTC et les API web du navigateur (MediaDevices, Geolocation, DeviceOrientation et Web Speech lorsqu'elles sont disponibles).
