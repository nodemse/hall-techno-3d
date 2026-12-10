# Hall Technologique – visite 3D multijoueur

Visite à la première personne du Hall Technologique (bâtiment J, Pôle universitaire d'Illkirch), exportée de la maquette Revit.

- Se promener au clavier et à la souris (ZQSD / WASD), mini-carte, téléportation vers chaque local
- Conduire la voiture rouge du parvis (touche F)
- Battle royale paintball : en solo contre 10 bots, ou à plusieurs entre amis

## Jouer à plusieurs
1. Une personne ouvre le site, entre un pseudo et clique **Créer une partie**.
2. Elle envoie le lien (ou le code à 4 caractères) aux autres, qui cliquent **Rejoindre**.
3. Tout le monde clique **Commencer la visite**. L'hôte lance le battle royale depuis le menu (Échap).

Le multijoueur fait transiter les messages par deux serveurs MQTT publics (HiveMQ et EMQX) en parallèle : aucun serveur à héberger, et ça passe en 4G comme sur une box. Certains réseaux très filtrés (école, entreprise) peuvent bloquer ces serveurs.

## Fichiers
- `index.html` : la visite (three.js r128, mqtt.js 5.10 depuis CDN)
- `geo.json` / `geo.txt` : géométrie exportée de Revit (coordonnées 16 bits en base64)
