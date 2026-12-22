# Traduction automatique du moundang et de l'akiba vers le français

Projet du cours de traitement automatique du langage naturel (NLP), AS3.
Encadrante : Marie Thérèse Mbia Ndi.
Auteur : Daiba Kagonbe Ezechiel. Groupe :Yano Payang Merveille et Ndongo Abossolo Evelyn Junior.

## Présentation

Ce projet construit et évalue de petits modèles de traduction du **moundang** et du **bulu**, deux langues du Cameroun, vers le **français**.

Le travail suit la démarche du cours :

- constitution, nettoyage et documentation d'un corpus parallèle (paires de phrases alignées) ;
- découpage en entraînement, validation et test, sans fuite de données ;
- référence simple (phrase d'entraînement la plus proche) ;
- encodeur-décodeur GRU, avec et sans attention ;
- comparaison avec un modèle pré-entraîné ;
- évaluation avec BLEU et chrF (sacreBLEU), analyse des erreurs et limites.

La qualité de la démarche compte davantage que le score : les corpus sont petits.

## Langues et données

| Langue | Source | Statut des données |
|---|---|---|
| Moundang | Corpus moundang-français (fichier PDF dans `data/`) | Licence à vérifier, données non publiées |
| bulu | cameroon Bubles-Hugging Face,common Voice 28.0,AlCAM Multimodal dataset |corpus textuel parallele,versets alignables avec le francais,corpus audio transcrit 7957,corpus lexical et grammatical

Les données brutes ne sont pas versionnées tant que leur licence n'a pas été vérifiée. Le dossier `data/` contient un `README.md` qui décrit la source, la licence et les étapes de nettoyage.

## Structure du dépôt

```
.
├── Apprentissage.ipynb   # notebook principal : nettoyage, modèles, évaluation
├── Untitled.ipynb        # brouillons
├── data/                 # corpus (non publiés) et description des sources
├── docs/                 # fiche de données et rapport
├── requirements.txt      # versions des bibliothèques
├── .gitignore
└── README.md
```

## Installation

```bash
git clone https://github.com/DAIBA237k/NLP_Moundang_Akiba-Abo-ui.git
cd NLP_Moundang_Akiba-Abo-ui
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

## Utilisation

Ouvrez le notebook `Apprentissage.ipynb` et exécutez les cellules dans l'ordre. Le notebook doit s'exécuter du début à la fin, avec les données placées dans `data/`.

## Méthode

1. **Normalisation** : forme Unicode NFC, conservation des tons et des caractères spéciaux.
2. **Nettoyage** : suppression des doublons et des paires incomplètes ou mal alignées.
3. **Découpage** : entraînement, validation et test, en retirant les doublons avant la séparation.
4. **Tokenisation** : sous-mots avec SentencePiece.
5. **Modèles** : référence simple, GRU sans attention, GRU avec attention, modèle pré-entraîné.
6. **Évaluation** : BLEU et chrF sur le jeu de test, analyse de trente traductions classées par type d'erreur.

## Résultats

À compléter après les expériences : tableau des scores BLEU et chrF pour chaque modèle et chaque langue.

## Limites

- Les corpus sont petits et leur vocabulaire est souvent spécialisé (récits, Bible, oral transcrit).
- Les scores BLEU ne sont pas comparables d'une langue à l'autre.
- Le modèle ne couvre pas toutes les variantes dialectales.


## Droits et éthique

- Les données ne sont pas republiées sans licence ou autorisation vérifiée.
- Aucune paire d'entraînement n'a été fabriquée avec un traducteur automatique ou un grand modèle de langue.
- Les assistants d'intelligence artificielle ont été utilisés pour déboguer le code, comme l'autorise la fiche projet : [à préciser].

## Licence


Données : voir `data/README.md`.
