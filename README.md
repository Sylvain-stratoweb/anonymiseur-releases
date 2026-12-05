# Anonymiseur

Application **locale** pour pseudonymiser ou anonymiser des documents (Word, Excel, PowerPoint, PDF, images, CSV, texte) avant de les partager. Aucune donnée ne quitte votre poste : le serveur n'écoute que sur `127.0.0.1`.

## ⬇️ Télécharger

👉 **[Télécharger Anonymiseur 1.0.0 pour Windows (64 bits)](https://github.com/Sylvain-stratoweb/anonymiseur-releases/releases/download/v1.0.0/Anonymiseur-Setup-1.0.0.exe)**

Puis double-cliquez sur `Anonymiseur-Setup-1.0.0.exe` et suivez l'installation (Tesseract OCR est installé automatiquement si absent — utile pour les PDF scannés et images).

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
