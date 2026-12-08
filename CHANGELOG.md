# Journal des modifications (Changelog)

## [1.0.1] — 2026-12-08

### Corrections critiques
- **Export PDF (`reportlab`)** : ajout effectif de `reportlab` (`5.1.3`) dans l'environnement `.venv` et le bundle PyInstaller afin que l'export des PDF (texte natif avec valeurs masquées, formulaires, PDF scannés) fonctionne sans erreur `ModuleNotFoundError`.
- **Déblocage après expiration d'essai** :
  - `/api/coffre/ouvrir`, `/api/coffre/fermer`, `/api/reglages`, `/api/lots`, `/api/purger`, `/api/journal`, `/api/conseils` et `/api/maj/*` restent accessibles lorsque la période d'essai ou la licence est expirée ; seul le traitement de documents (`/api/analyser`, `/api/ajouter`, `/api/exporter`, `/api/reintegrer`) reste bloqué en HTTP `402`.
  - L'interface affiche un accès vers *Licence, aide et mises à jour* dès l'écran de déverrouillage (avec bouton retour) ainsi qu'une bannière explicite lorsque le coffre est ouvert.
- **Installeur Windows (`packaging/installer.iss`)** : correction de `TesseractAInstaller()` qui vérifiait `{src}` au lieu de `{tmp}` (empêchant l'exécution automatique de `tesseract-ocr-setup.exe` lorsqu'il est embarqué).

### Sécurité & Détection
- **OOXML (`.docx`, `.xlsx`, `.pptx`)** :
  - Prise en charge des graphiques et diagrammes Word/PowerPoint (`word/charts/`, `word/diagrams/`, `ppt/charts/`, `ppt/diagrams/`) et des dessins/diagrammes Excel (`xl/drawings/`, `xl/diagrams/`).
  - Extraction et pseudonymisation des noms d'onglets Excel dans `xl/workbook.xml` (`<sheet name="...">`) et des références d'onglets dans les formules (`'Onglet'!`).
  - Extraction des chaînes entre guillemets dans les champs Word `w:instrText` et des cibles externes `mailto:` / URL dans les fichiers `.rels`.
  - Nettoyage des métadonnées EXIF étendu aux images `.webp` intégrées.
- **Détection & Noms de fichiers** :
  - `ETIQUETTE_RE` reconnaît désormais un deuxième champ étiqueté sur la même ligne s'il est séparé par au moins deux espaces (`Nom : DUPONT    Identifiant : ...`).
  - `remplacer_nom_fichier` préserve les tirets internes (ex. `Jean-Pierre_Dupont`).
  - Prévention des collisions de noms de fichiers exportés dans un même lot (`_nom_sortie_unique`).
- **Licence & Chemins** :
  - `enregistrer_licence` refuse immédiatement une licence attachée à une autre empreinte machine.
  - En mode compilé (`sys.frozen`), les données utilisateur sont systématiquement rangées dans `%APPDATA%\Anonymiseur` même hors `Program Files`.
- **OCR** : repli automatique sur `lang="eng"` si le pack `fra` est absent de Tesseract.

### Interface & Aide
- Sélection manuelle dans l'aperçu : coche désormais automatiquement la valeur même si elle figurait déjà en mode *À vérifier* (`DATE`, `SENSIBLE`).
- Suppression des textes factices `[adresse de support]`, `[horaires]`, `[lien]` dans `static/aide.html`.

## [1.0.0] — 2026-12-05
- Version initiale publique.
