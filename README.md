# 🛍️ Classification automatique de produits e-commerce — NLP & Computer Vision

![Python](https://img.shields.io/badge/Python-3.8-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)
![BERT](https://img.shields.io/badge/BERT-Transformers-yellow)
![CNN](https://img.shields.io/badge/CNN-VGG16%20%7C%20CLIP-purple)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 🎯 Objectif

Automatiser la **catégorisation de produits e-commerce** par une approche multimodale combinant **NLP** (description texte) et **Computer Vision** (image produit).

Contexte : un marketplace souhaite automatiser l'assignation des catégories produits pour réduire les erreurs de classification manuelle et améliorer l'expérience client.

---

## 📊 Résultats

| Approche | Modèle | Score |
|---------|--------|-------|
| NLP — Bag of Words | TF-IDF + SVM | Baseline |
| NLP — Embeddings | Word2Vec · USE | Amélioré |
| NLP — Transformers | BERT | Meilleur texte |
| Vision — CNN classique | VGG16 (Transfer Learning) | Bon |
| Vision — Multimodal | CLIP | Meilleur image |
| **Approche retenue** | **BERT + features visuelles** | **Meilleur global** |

---

## 🏗️ Architecture du pipeline

```
Données e-commerce
(descriptions + images)
via API REST
        │
        ├─────────────────┐
        ▼                 ▼
   Branche NLP      Branche Vision
        │                 │
   TF-IDF           Preprocessing
   Word2Vec         images
   USE              │
   BERT             VGG16
        │           CLIP
        └─────────────────┘
                  │
                  ▼
         Comparaison systématique
         des approches
                  │
                  ▼
         Modèle retenu
         Classification finale
```

---

## ⚙️ Stack technique

| Composant | Technologie |
|-----------|------------|
| NLP classique | TF-IDF · SVM |
| NLP embeddings | Word2Vec · Universal Sentence Encoder (USE) |
| NLP transformers | BERT (HuggingFace) |
| Computer Vision | VGG16 · CLIP |
| Transfer Learning | TensorFlow / Keras |
| Collecte données | API REST |
| Visualisation | Matplotlib · Seaborn · t-SNE |

---

## 🔑 Choix techniques clés

**Approche comparative systématique**
Le projet ne se limite pas à un seul modèle — il compare méthodiquement 5 approches NLP et 2 approches Vision pour identifier la meilleure solution selon le contexte métier.

**CLIP pour la vision**
CLIP (Contrastive Language–Image Pretraining d'OpenAI) permet une représentation conjointe texte-image — particulièrement adapté aux produits e-commerce où description et image sont complémentaires.

**Collecte via API REST**
Les données produits sont collectées programmatiquement via API REST — approche scalable et reproductible, contrairement à un scraping fragile.

**Visualisation t-SNE**
Les embeddings sont visualisés en 2D via t-SNE pour vérifier la séparabilité des classes avant modélisation — bonne pratique rarement appliquée.

---

## 🗂️ Structure du projet

```
OC_DS_P6_Classification_biens/
│
├── notebooks/
│   └── P6_1_Pretraitement_features.ipynb     # EDA + feature engineering
│   └── P6_2_Classification_NLP.ipynb         # Approches NLP
│   └── P6_3_Techniques_recommandees.ipynb    # CV + approche finale
│
├── src/
│   └── P6_script_Python.ipynb                # Script de production
│
├── data/
│   └── products_champagne.csv                # Données collectées via API
│
└── README.md
```

---

## 📚 Formation

Projet réalisé dans le cadre de la formation **Data Scientist** — [OpenClassrooms](https://openclassrooms.com)
Accréditation universitaire **WSCUC** (Western Association of Schools and Colleges — USA) · Niveau Master / Bac+5

---

## 👤 Auteur

**Stéphane Barré**
Data Scientist | PySpark · AWS · ML · NLP | Double profil Ingénieur · Data Scientist

[![LinkedIn](https://img.shields.io/badge/LinkedIn-stephane--barre--data-blue?logo=linkedin)](https://www.linkedin.com/in/stephane-barre-data)
[![GitHub](https://img.shields.io/badge/GitHub-stephanebarre13--boop-black?logo=github)](https://github.com/stephanebarre13-boop)
