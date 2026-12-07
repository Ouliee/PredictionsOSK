# Prédictions OSK : application Streamlit de Machine Learning

Application web **Streamlit** qui réunit quatre modèles de Machine Learning (forêts aléatoires) pour estimer des prix ou classer l'état de biens : voitures, courses de taxi et téléphones.

**Auteure :** Ouleymatou Sidy KANE

---

## Les quatre modèles

| Onglet | Tâche | Ce que le modèle prédit | Variables d'entrée |
|---|---|---|---|
| **Prix voiture** | Régression | Prix de vente d'une voiture d'occasion | Âge, kilométrage, prix du neuf, carburant, type de vendeur, boîte de vitesses |
| **Prix taxi** | Régression | Prix d'une course | Distance, durée, passagers, moment de la journée, type de jour, trafic, météo, tarif de prise en charge, tarif au km, tarif à la minute |
| **État téléphone** | Classification | D'occasion, Neuf, Réconditionné ou Venant | Prix (FCFA), marque, adresse, taille d'écran, RAM, stockage |
| **État voiture** | Classification | Venant ou D'occasion | Marque, année, boîte de vitesses, quartier, prix (FCFA) |

Pour les classifications, l'application affiche aussi un **niveau de confiance** (probabilité de la classe prédite).

## Fonctionnalités

- **Prédiction simple** : un formulaire pour saisir les caractéristiques d'un seul cas et obtenir le résultat immédiatement.
- **Prédiction multiple** : import d'un fichier CSV pour prédire plusieurs lignes à la fois.
  - Téléchargement d'un modèle de fichier CSV avec les bonnes colonnes
  - Vérification des colonnes manquantes et des valeurs inconnues
  - Export des résultats en CSV
- Listes déroulantes alimentées directement par les encodeurs des modèles (seules les valeurs connues sont proposées).
- Interface personnalisée (thème clair aux tons caramel / espresso).

## Structure du dépôt

```
App_model_TAXI-VOITURE-TELEPHONE/
├── .devcontainer/
│   └── devcontainer.json        # Environnement GitHub Codespaces (lance l'app automatiquement)
├── .streamlit/
│   └── config.toml              # Thème et taille max d'import (50 Mo)
├── Devoir-ML-S/
│   ├── app.py                   # Application Streamlit
│   ├── requirements.txt         # Dépendances Python
│   └── models/
│       ├── voiture/             # Prix voiture : rf_model, scaler, encoders
│       ├── taxi/                # Prix taxi : rf_model, scaler, encoders
│       ├── telephone/           # État téléphone : rf_model, scale, uniques
│       └── voiture_etat/        # État voiture : rf_model, scaler, uniques
└── README.md
```

Chaque dossier de `models/` contient le modèle entraîné (`rf_model.joblib`), le scaler utilisé à l'entraînement et les classes des variables catégorielles. L'application reproduit le même prétraitement que dans les notebooks d'entraînement (encodage, puis mise à l'échelle) avant d'appeler le modèle.

## Installation et lancement en local

### Prérequis
- Python 3.9 ou plus récent (3.11 recommandé)

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/Ouliee/App_model_TAXI-VOITURE-TELEPHONE.git
cd App_model_TAXI-VOITURE-TELEPHONE

# 2. (Optionnel) Créer un environnement virtuel
python -m venv .venv
source .venv/bin/activate      # Windows : .venv\Scripts\activate

# 3. Installer les dépendances
pip install -r Devoir-ML-S/requirements.txt

# 4. Lancer l'application
streamlit run Devoir-ML-S/app.py
```

L'application s'ouvre ensuite dans le navigateur à l'adresse `http://localhost:8501`.

> Lancez la commande depuis la racine du dépôt : le thème défini dans `.streamlit/config.toml` n'est appliqué que dans ce cas.

### Avec GitHub Codespaces

Le dépôt contient une configuration `.devcontainer` : en ouvrant un Codespace, les dépendances s'installent et l'application démarre automatiquement sur le port 8501.

## Utiliser la prédiction multiple

1. Choisissez un modèle, puis l'onglet **Prédiction multiple**.
2. Cliquez sur **Télécharger le modèle de fichier** pour obtenir un CSV vide avec les bonnes colonnes.
3. Remplissez-le, puis importez-le.
4. Cliquez sur **Lancer les prédictions** et téléchargez les résultats.

Les valeurs des colonnes catégorielles doivent correspondre exactement à celles vues pendant l'entraînement. En cas de valeur inconnue, l'application l'indique et liste les valeurs acceptées.

Exemple pour le modèle **Prix voiture** :

```csv
Age,Kms_Driven,Present_Price,Fuel_Type,Seller_Type,Transmission
8,70000,15.0,Petrol,Dealer,Manual
3,25000,9.5,Diesel,Individual,Automatic
```

## Ajouter ou modifier un modèle

Toute la configuration se trouve dans le dictionnaire `MODELS` de `app.py` (section « Configuration des modèles »). Pour chaque modèle, on y indique :

- `path` / `files` : les fichiers `.joblib` nécessaires
- `task` : `"classification"` ou `"regression"`
- `loader` et `predict` (optionnels) : chargement et prétraitement sur mesure
- `labels` (classification) ou `unit` (régression) : affichage du résultat
- `features` : les champs du formulaire (`number` ou `select`)

## Technologies

- [Streamlit](https://streamlit.io/) pour l'interface
- [scikit-learn](https://scikit-learn.org/) (Random Forest, StandardScaler, LabelEncoder)
- pandas, NumPy, joblib
