# Recherche et déplace

![Capture d'écran de l'application](<ReD>)

Application Windows Forms (.NET 10) pour retrouver et copier automatiquement des fichiers de plans (`.pdf`, `.dwg`, `.dxf`) à partir d’une liste contenue dans un fichier Excel.

## ✨ Fonctionnalités

- Ouverture d’un fichier Excel (`.xlsx`, `.xlsm`, `.xls`).
- Sélection de :
  - la **feuille**,
  - la **colonne** (A → Z),
  - la **ligne de départ**,
  - le **format de fichier** recherché (`.pdf`, `.dwg`, `.dxf` ou Tous).
- Lecture des valeurs de la colonne puis transformation des noms selon la règle métier de l’application.
- Recherche des fichiers correspondants dans le dossier cible.
- Copie automatique des fichiers trouvés dans un dossier horodaté.
- Génération d’un fichier texte listant les références non trouvées.

## 🧱 Stack technique

- **.NET 10** (`net10.0-windows`)
- **Windows Forms**
- **NPOI** (lecture Excel)
- **System.Data.OleDb** (fallback de lecture `.xls`)

## ⚙️ Prérequis

- Windows (application WinForms)
- .NET 10 SDK pour compiler depuis le code source
- Optionnel pour certains `.xls` anciens :
  - provider OLE DB (ACE/Jet),
  - ou LibreOffice (`soffice` dans le `PATH`),
  - ou Microsoft Excel (interop COM)

## 🖱️ Utilisation

1. Cliquer sur **Ouvrir document Excel**.
2. Choisir la feuille, colonne, ligne de départ et format recherché.
3. Indiquer le **dossier des plans à examiner**.
4. Cliquer sur **Recherche et copie**.
5. Récupérer les fichiers copiés dans le dossier horodaté créé à côté de l’exécutable.

## 📦 Publication (exécutable autonome)

Le projet est configuré pour une publication **self-contained** Windows x64 (single-file).

