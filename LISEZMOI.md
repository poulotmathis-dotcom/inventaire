# Inventaire véhicules — mise en ligne et installation

Appli web installable sur téléphone : scan des plaques et des VIN (8 derniers caractères), choix de la zone, export Excel.
**Sans IA externe, sans abonnement, fonctionne hors connexion.** Les données restent sur le téléphone.

## Fichiers à déposer sur GitHub (6)

`index.html`, `vin-rec.onnx`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`
(`vin-rec.onnx` = le lecteur de plaques et de VIN, environ 11 Mo.)

## 1. Mettre l'appli en ligne — GitHub Pages, gratuit

1. Compte sur https://github.com, puis **+ > New repository**, nom `inventaire`, **Public**, **Create repository**.
2. **uploading an existing file** (ou **Add file > Upload files**) : glisser les 6 fichiers, **Commit changes**.
3. **Settings > Pages** : **Deploy from a branch**, branche **main**, **/(root)**, **Save**.
4. Adresse après 1 à 2 minutes : `https://TON-PSEUDO.github.io/inventaire/`

Mise à jour : **Add file > Upload files**, glisser les fichiers modifiés (ils remplacent les anciens), **Commit changes**, puis fermer et rouvrir l'appli sur le téléphone.

## 2. Installer sur le téléphone

- **iPhone** : Safari > Partager > **Sur l'écran d'accueil**.
- **Android** : Chrome > ⋮ > **Installer l'application**.

**Première ouverture d'un inventaire avec du réseau (Wi-Fi conseillé)** : l'appli télécharge son lecteur (environ 20 Mo, une seule fois). Ensuite elle fonctionne hors connexion.

## 3. Utilisation

1. **Créer l'inventaire** : nom (= nom du fichier Excel) + zones, une par ligne.
2. Choisir **Plaque** ou **VIN**, viser dans le cadre jaune et **maintenir la gâchette jaune** : la caméra ne lit que tant qu'on appuie (économie de batterie). Bip + vibration quand c'est lu.
   - VIN : l'appli exige les 17 caractères lisibles et n'enregistre que les **8 derniers**. Le code-barres d'étiquette, s'il y en a un, est lu en priorité.
   - Mode Plaque : le flash s’allume pendant l’appui (interrupteur « Flash plaques » pour le couper). Jamais de flash en mode VIN.
   - La caméra se coupe seule après 30 s sans appui.
3. Choisir la **zone** (ou « Autre (à préciser) »), **Valider la ligne**.
4. **Exporter Excel** (ou **Partager**) à la fin. Colonnes : Inventaire, Zone, Immatriculation, VIN (8 derniers), Commentaire, Date, Heure.

Chaque téléphone a ses propres données : si vous êtes plusieurs, chacun exporte son fichier et on les assemble ensuite.

## Crédits

Lecture de texte : PaddleOCR PP-OCRv3 (licence Apache 2.0) exécuté avec onnxruntime-web (licence MIT). Secours : Tesseract.js (Apache 2.0). Code-barres : ZXing (Apache 2.0). Excel : SheetJS (Apache 2.0).
