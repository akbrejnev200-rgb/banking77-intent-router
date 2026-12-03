# Banking77 Intent Router

Classification automatique des demandes de clients bancaires en 77 intentions (carte non reçue, double prélèvement, carte perdue...), pour orienter chaque message vers le bon service sans tri manuel.

**[Voir la démo en ligne](https://banking77-intent-router-mgkdtpmzzvkqmjldzbnnpt.streamlit.app/)**

## Résultats

| Métrique (jeu de test officiel Banking77, 3 080 messages) | Score |
|---|---|
| Accuracy | 87,0 % |
| F1 macro (moyenne sur les 77 intentions) | 0,87 |

Le F1 macro donne le même poids à chaque intention : il vérifie que le modèle ne réussit pas seulement sur les intentions les plus fréquentes.

## Approche

Un modèle volontairement simple, rapide et explicable, qui sert de référence avant des approches plus lourdes (Transformers) :

- **Prétraitement** : minuscules, suppression de la ponctuation, retrait des mots vides en conservant les mots de négation (« not », « no », « never », « failed »...) qui changent le sens d'une demande, lemmatisation (NLTK).
- **Vectorisation** : TF-IDF sur unigrammes et bigrammes.
- **Classifieur** : LinearSVC (scikit-learn).

## Données

[Banking77](https://github.com/PolyAI-LDN/task-specific-datasets) (PolyAI) : 13 083 messages de clients en anglais, 77 intentions, découpage officiel 10 003 entraînement / 3 080 test.

## Exemples

Le jeu de données est en anglais : le modèle attend donc des messages en anglais, et les intentions portent leurs noms d'origine.

| Message saisi (traduction) | Intention prédite |
|---|---|
| *I haven't received my card after two weeks* (je n'ai pas reçu ma carte après deux semaines) | `card_arrival` (réception de la carte) |
| *Why was I charged twice for the same transaction?* (pourquoi ai-je été débité deux fois ?) | `extra_charge_on_statement` (prélèvement en double) |
| *I need to block my lost card immediately* (je dois bloquer ma carte perdue) | `lost_or_stolen_card` (carte perdue ou volée) |

## Pistes d'amélioration

- Fine-tuning d'un modèle Transformer (BERT ou équivalent), qui dépasse en général 90 % sur ce jeu de données.
- Seuil de confiance pour transmettre à un conseiller humain les messages ambigus plutôt que de les classer à tort.

## Lancer le projet en local

```bash
git clone https://github.com/akbrejnev200-rgb/banking77-intent-router.git
cd banking77-intent-router
pip install -r requirements.txt
streamlit run app.py
```

L'application s'ouvre sur http://localhost:8501.

## Structure du projet

```
banking77-intent-router/
├── app.py                  Application Streamlit
├── deploy.py               Script de lancement local
├── best_model.pkl          Modèle LinearSVC entraîné
├── tfidf_vectorizer.pkl    Vectoriseur TF-IDF
├── label_map.pkl           Correspondance identifiant / intention
└── requirements.txt        Dépendances
```

## Stack technique

Python, scikit-learn, NLTK, Streamlit
