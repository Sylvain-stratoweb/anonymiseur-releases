# Anonymiseur

Application **locale** pour pseudonymiser ou anonymiser des documents (Word, Excel, PowerPoint, PDF, images, CSV, texte) avant de les partager. Aucune donnée ne quitte votre poste : le serveur n'écoute que sur `127.0.0.1`.

## ⬇️ Télécharger

👉 **[Télécharger Anonymiseur 1.0.1 pour Windows (64 bits)](https://github.com/Sylvain-stratoweb/anonymiseur-releases/releases/download/v1.0.1/Anonymiseur-Setup-1.0.1.exe)**

Puis double-cliquez sur `Anonymiseur-Setup-1.0.1.exe` et suivez l'installation (Tesseract OCR est installé automatiquement si absent — utile pour les PDF scannés et images).

## 🆕 Nouveautés (1.0.1 — 2026-12-08)

- **Export PDF** : intégration de `reportlab` pour l'export des PDF texte, formulaires et PDF scannés.
- **Licence / fin d'essai** : accès conservé au déverrouillage du coffre, aux réglages, aux conseils et à l'onglet *Aide et mises à jour* après expiration de l'essai (pour saisir une licence ou purger les tables existantes).
- **Word / Excel / PowerPoint** : prise en compte des graphiques, diagrammes, dessins Excel, noms d'onglets (`workbook.xml`), champs `instrText` et liens externes `mailto:` ; nettoyage EXIF étendu aux images `.webp`.
- **Détection & interface** : reconnaissance multi-colonnes des étiquettes séparées par des espaces, conservation des tirets dans les noms de fichiers (`Jean-Pierre_Dupont`), coche automatique lors d'un ajout manuel sur une valeur « À vérifier ».
- **Installeur & OCR** : correction du chemin `{tmp}` pour l'installation automatique de Tesseract et repli sur `eng` si `fra` est absent.

Voir [CHANGELOG.md](CHANGELOG.md) pour le détail complet.

## ▶️ Utiliser

1. Lancez **Anonymiseur** (raccourci Bureau ou menu Démarrer).
2. Créez le **mot de passe du coffre** au premier lancement (10 caractères minimum, jamais enregistré ailleurs).
3. Déposez vos fichiers ou collez un texte → vérifiez les surlignages → **Exporter** (pseudonymiser = réversible, anonymiser = irréversible).
4. Pour réintégrer un document complété : onglet **Réintégrer**.

📖 Le guide complet est dans l'onglet **Aide** de l'application.

## 🔑 Licence

- **Essai gratuit de 30 jours** dès le premier lancement, sans licence.
- Ensuite, saisissez la licence reçue après achat dans l'onglet **Aide et mises à jour → Licence**.
- La licence est vérifiée localement (signée), attachée à votre poste, et couvre les mises à jour jusqu'à sa date de fin de contrat.

## 🔄 Mises à jour

Depuis l'application : onglet **Aide et mises à jour → Vérifier les mises à jour**. Le manifeste est signé : toute modification est détectée et refusée. Aucune donnée personnelle n'est transmise (ni nom, ni licence, ni document).

## 📁 Fichiers publiés ici

| Fichier | Rôle |
|---|---|
| `latest.json` + `.sig` | Manifeste signé des mises à jour (version, date, empreinte SHA-256 de l'installeur) |
| `contenu/conseils.json` + `.sig` | Pack signé de conseils RGPD du mois |
| Releases | Installeurs Windows signés |

Le code source de l'application n'est pas publié dans ce dépôt.
