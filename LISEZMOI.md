# Inventaire véhicules — mise en ligne et installation

Appli web installable sur téléphone : scan des plaques (lecture dans le téléphone), du VIN (code-barres ou texte), choix de la zone, export Excel.
**Sans IA externe, sans abonnement, fonctionne hors connexion.** Les données restent sur le téléphone.

## 1. Mettre l'appli en ligne (une seule fois, ~15 min) — GitHub Pages, gratuit

1. Crée un compte sur https://github.com (gratuit).
2. En haut à droite : **+ > New repository**. Nom : `inventaire`. Coche **Public**. Clique **Create repository**.
3. Sur la page du dépôt : **Add file > Upload files**. Glisse les 5 fichiers :
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Clique **Commit changes**.
4. **Settings > Pages**. Source : **Deploy from a branch**, branche **main**, dossier **/(root)**. **Save**.
5. Après 1 à 2 minutes, l'adresse s'affiche : `https://TON-PSEUDO.github.io/inventaire/`

Seul le code est public. Aucune immatriculation ni aucun VIN ne quitte le téléphone.
Alternative : demander à la DSI de déposer ces 5 fichiers sur un serveur interne en **https**.

## 2. Installer sur le téléphone

- **iPhone** : ouvre l'adresse dans **Safari** > bouton Partager > **Sur l'écran d'accueil**.
- **Android** : ouvre l'adresse dans **Chrome** > menu ⋮ > **Installer l'application** (ou « Ajouter à l'écran d'accueil »).

**Première ouverture avec du réseau** : l'appli télécharge son lecteur de plaques (quelques Mo, une seule fois). Ensuite elle fonctionne hors connexion.

## 3. Utilisation

1. **Créer l'inventaire** : nom (= nom du fichier Excel) + zones, une par ligne.
2. **Démarrer la caméra**, choisir **Plaque** ou **VIN**, viser dans le cadre jaune. Bip + vibration quand c'est lu.
   - VIN : vise de préférence le **code-barres** de l'étiquette (montant de porte), c'est le plus fiable.
   - « **Relire** » relance la lecture ; « **Lampe** » allume le flash (Android).
3. Choisir la **zone** (ou « Autre (à préciser) »), **Valider la ligne**.
4. **Exporter Excel** (ou **Partager** pour l'envoyer par mail/Teams) à la fin.

Chaque téléphone a ses propres données : si vous êtes plusieurs, chacun exporte son fichier et on les assemble ensuite.

## Mettre à jour l'appli

Remplacer `index.html` sur GitHub (Add file > Upload files). Si `sw.js` change, augmenter son numéro de version (`inventaire-v2`…).
