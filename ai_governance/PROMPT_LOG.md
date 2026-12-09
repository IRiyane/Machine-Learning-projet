# Prompt log

Add an entry for each substantial project request. Include the date, student, AI assistant and model, purpose, exact prompt, final output, and checks or constraints. Record the exact model variant when known and use "Not recorded" for unknown models. Keep the prompt and output in their original language. Link to outputs delivered as project files.

For the course submission, select 4–6 significant prompts from this log, with at least one per student.

## Selected prompts for the submission

Our early prompts were short questions without context ("Peux tu annoter le code"). The selected prompts show how we learned to give the AI the data schema, the leakage boundaries, our sources and explicit constraints.

| Student | Prompt | Why we selected it |
| --- | --- | --- |
| Nathan Kang | [Week 3 topic holdout and Lab 6](#2026-11-27--week-3-topic-holdout-and-lab-6) | Asks for a new notebook that holds out whole topics to avoid data leakage, building on Week 2 and Lab 6. |
| Nathan Kang | [Explain the Week 3 notebook and leakage controls](#2026-11-27--explain-the-week-3-notebook-and-leakage-controls) | Checks, cell by cell, how the code prevents leakage. |
| Lucas Goutodier | [Explain the topic split and check for leakage](#2026-12-09--explain-the-topic-split-and-check-for-leakage) | Gives the code, the columns and the split sizes, forbids changing the split and asks for stated assumptions. The answer contained an error recorded in the AI audit. |
| Riyane Idrissi Kaitouni | [Restart from Week 2 using only the course documents](#2026-11-27--restart-from-week-2-using-only-the-course-documents) | Restricts the AI to the instructor's documents and sets aside the team's own notes. |
| Riyane Idrissi Kaitouni | [Write the final report](#2026-12-09--write-the-final-report) | Sets the audience, the tone and the course notions to use, with the three lectures attached. |
| Riyane Idrissi Kaitouni | [Second review of the final report](#2026-12-09--second-review-of-the-final-report) | Asks for a list of changes instead of a rewrite. The review found an error recorded in the AI audit. |

## 2026-11-20 — Week 2 notebook review

- **Student** — Nathan Kang
- **AI model** — Not recorded
- **Purpose** — Review the Week 2 work pulled from GitHub and compare it with the agreed evaluation protocol.
- **Checks** — Replayed all seven code cells in a temporary copy, compared the regenerated CSVs with the committed files, and checked topic overlap across the splits and validation folds.

### Exact prompt

> J'ai pull le travail de mon collègue du week2, Peux tu l'analyser?

### Output

J’ai analysé le dernier pull (`95f9815`) du projet Machine Learning et rejoué [Week2.ipynb](notebooks/Week2.ipynb). **Le notebook s’exécute et reproduit les résultats enregistrés. Le Week 2 reste incomplet sur deux points principaux, le protocole de test et la baseline prévue.**

1. **Le test ne mesure pas la généralisation à de nouveaux sujets.** J’ai retrouvé les mêmes 15 sujets dans `train.csv`, dans `test.csv` et des deux côtés de chacun des cinq plis de validation. Le protocole du groupe prévoit de réserver trois sujets entiers, de construire un test sur les sujets connus avec les mêmes effectifs par classe, puis de grouper les plis de validation par sujet. [Découpage actuel](notebooks/Week2.ipynb) · [Protocole du groupe](report/project-specification.md#9-evaluation-strategy-data-splitting-methodology-evaluation-metrics-and-validation-approach)
2. **Le seul modèle exécuté prédit toujours « humain ».** J’ai reproduit ses scores en validation croisée : **61 % d’accuracy, F1 de 0 pour la classe IA et ROC AUC de 0,50**. C’est un point de comparaison utile. Il reste à entraîner la baseline TF‑IDF + régression logistique et à mesurer, sur les deux tests, le F1 de la classe IA et la part des textes humains signalés à tort. Le notebook n’évalue actuellement aucun modèle sur `test.csv`. [Évaluation actuelle](notebooks/Week2.ipynb) · [Baseline prévue](report/project-specification.md#8-baseline-strategy-selected-baseline-algorithm-and-justification)
3. **La provenance des textes peut influencer les scores.** Sur 17 sources, 16 contiennent une seule classe. Près de 95 % des textes humains viennent de `persuade_corpus`. Même avec des sujets réservés, un bon score pourrait donc refléter en partie des différences entre sources de rédaction. C’est une limite à signaler dans le rapport. [Analyse par source](notebooks/Week2.ipynb)

L’exploration initiale est en place. Le découpage utilise **10 000 textes sur 44 868**, les deux CSV sont régénérés à l’identique et je n’ai trouvé aucun texte commun aux deux jeux, même après normalisation de la casse et des espaces. Les versions des dépendances restent à renseigner pour reproduire l’exécution sur une autre machine. [Dépendances](requirements.txt)

Je corrigerais **le découpage en premier**, puis je garderais le Dummy comme référence et j’évaluerais TF‑IDF + régression logistique sur les deux nouveaux jeux de test.

## 2026-11-20 — Class proportions and topic holdout in Week 2

- **Student** — Nathan Kang
- **AI model** — Not recorded
- **Purpose** — Evaluate a teammate's observation in the attached screenshot that stratifying the split preserves the minority-class percentage.
- **Checks** — Inspected the split code, counted each label in the exported CSVs, compared the distinct topic lists, and checked the project specification.

### Exact prompt

> Concernant le notebook Week2

### Output

**Ton collègue a raison sur la proportion des classes.** Le découpage est stratifié par label, et j’ai vérifié que la classe IA représente exactement **39 %** des deux jeux : 3 120 textes sur 8 000 dans le train, et 780 sur 2 000 dans le test. [Notebook Week 2](notebooks/Week2.ipynb)

Le point soulevé dans la revue concerne **les sujets des textes**. Les mêmes 15 sujets apparaissent dans les deux jeux. Le test actuel mesure donc la performance sur de nouveaux textes écrits sur des **sujets déjà vus à l’entraînement**.

Votre protocole prévoit **deux tests**. Gardez le principe du découpage stratifié pour le test sur les sujets connus, après avoir réservé tous les textes de trois sujets pour le test sur les sujets inédits. Les deux tests finaux doivent avoir les mêmes effectifs par classe pour que la comparaison se fasse avec la même proportion humain/IA. [Protocole du projet](report/project-specification.md#9-evaluation-strategy-data-splitting-methodology-evaluation-metrics-and-validation-approach)

## 2026-11-20 — Week 2 submission requirements

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Identify what the Week 2 submission still needs after reviewing the current repository.
- **Checks** — Checked the Lab 5 Week 2 instructions and the agreed protocol, inspected the current notebook and dependency file, and used the verified split findings already recorded in the project logs.

### Exact prompt

> Pour le rendu du week2 qu'est ce qu'il faut faire?

### Output

Pour le rendu **Week 2**, la consigne demande **un dataset nettoyé, une baseline implémentée et les premiers résultats**.

1. **Fournir les données nettoyées et le code qui les régénère.** Résumer en anglais le nettoyage, les valeurs manquantes et la répartition humain/IA. Le notebook actuel explore les données et exporte des jeux à partir de 10 000 essais. Si vous retenez ce sous-échantillon, justifiez-le.
2. **Corriger le découpage selon votre spécification.** Réserver trois sujets entiers pour le test « sujets inédits ». Construire un test « sujets vus » avec les mêmes effectifs par classe, puis faire la validation en trois plis groupés par sujet sur le reste. Les deux CSV actuels partagent les 15 sujets. Le test actuel porte donc sur des sujets déjà vus.
3. **Entraîner TF-IDF + régression logistique et présenter les scores des deux tests.** Le notebook a déjà un modèle majoritaire qui sert de référence. Il reste à entraîner la baseline prévue et à présenter, pour chaque test, le **F1 de la classe IA**, le **taux de faux positifs sur les essais humains** et la **matrice de confusion**, avec un court commentaire en anglais.

**Concrètement**, complétez `notebooks/Week2.ipynb`, gardez ses résultats et renseignez les versions utilisées dans `requirements.txt`. Le premier chantier est le découpage.

[Week 2 notebook](notebooks/Week2.ipynb) · [Project specification](report/project-specification.md)

## 2026-11-20 — Verify the current Week 2 work

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Verify which Week 2 tasks are already present and reproducible.
- **Checks** — Compared local HEAD with GitHub main in read-only mode. Replayed all eight code cells in a temporary copy, compared SHA-256 hashes of the regenerated CSVs, and checked the evaluated model, the confusion matrix and topic overlap.

### Exact prompt

> Normalement le travail a déjà été fait, peux tu vérifier?

### Output

**Une partie du Week 2 est terminée.** J’ai vérifié que le dépôt local correspond à la branche `main` sur GitHub (`c6ce23f`) et rejoué les huit cellules de code du notebook sur une copie temporaire. Les deux CSV produits sont identiques à ceux du dépôt.

- **Déjà fait.** L’exploration des données, le découpage de 10 000 essais en 8 000 pour l’entraînement et 2 000 pour le test, ainsi que la baseline majoritaire et sa matrice de confusion. J’ai reproduit ses résultats en validation croisée, avec **61 % d’accuracy et un F1 de 0 pour la classe IA**. Elle prédit toujours « humain ».
- **Encore à faire selon votre spécification.** Les mêmes 15 sujets figurent dans les deux CSV. Il reste à réserver les sujets inédits et à former les deux tests prévus, puis à entraîner **TF-IDF + régression logistique** et à mesurer ses résultats sur ces deux tests. La matrice déjà ajoutée provient de la validation croisée du modèle majoritaire sur les données d’entraînement. Les versions des dépendances restent aussi à renseigner.

**Le travail de ton collègue est bien présent et reproductible.** Ce qui manque, c’est l’expérience qui répond à la question du projet sur les sujets inédits.

[Week 2 notebook](notebooks/Week2.ipynb) · [Project specification](report/project-specification.md)

## 2026-11-20 — Status of the three Week 2 deliverables

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Separate completed work from remaining work for the three Lab 5 deliverables.
- **Checks** — Reviewed the notebook's data operations and the prior replay. Checked normalized text uniqueness, overlap, and empty fields in the exported files. Counted duplicate groups in the full raw CSV after Unicode, case, and whitespace normalization.

### Exact prompt

> Dans ces points là (Clean dataset, baseline implementation and initial experimental results) qu'est ce qui a été fait et qu'est ce qui n'a pas été fait?

### Output

Sur les trois livrables demandés, **une baseline simple et des premiers résultats existent déjà. Le dataset est partiellement préparé.**

| Livrable | Déjà fait | Reste à faire |
| --- | --- | --- |
| **Clean dataset** | Le notebook vérifie les valeurs manquantes et les doublons exacts. Il exporte `train.csv` et `test.csv` à partir de **10 000 essais**. J’ai vérifié que ces deux fichiers contiennent zéro champ vide et zéro doublon après normalisation. | Appliquer et documenter le nettoyage avant de créer les jeux finaux. Sur le corpus brut complet, j’ai trouvé **12 lignes appartenant à 6 groupes de doublons** après normalisation. Préparer aussi les jeux qui isolent les sujets inédits. |
| **Baseline implementation** | Le **modèle majoritaire** est implémenté et s’exécute. Il prédit toujours « humain » et constitue une baseline simple au sens du Lab 5. | Implémenter et entraîner **TF-IDF + régression logistique**, la baseline prévue dans votre spécification. |
| **Initial experimental results** | Le modèle majoritaire a déjà des résultats en **validation croisée sur le train** et une matrice de confusion. Il obtient **61 % d’accuracy** et un **F1 de 0 pour la classe IA**. | Évaluer la régression logistique sur les deux jeux finaux, **sujets vus et sujets inédits**, puis comparer le F1 IA et le taux de faux positifs sur les essais humains. |

[Week 2 notebook](notebooks/Week2.ipynb) · [Project specification](report/project-specification.md)

## 2026-11-20 — Recording the AI model

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Add the model used to the prompt log and repository instructions.
- **Checks** — Checked the five existing entries. Recorded the known model family for this chat and marked unverified historical models as not recorded.

### Exact prompt

> Dans les prompts log, peux tu aussi ajouter le modèle d'ia utilisé? (dans les instructions aussi)

### Output

J’ai ajouté le champ **AI model** au journal des prompts et aux consignes du dépôt. Les entrées de ce chat indiquent **Codex, famille GPT-6**. J’ai marqué **« Not recorded »** dans les deux entrées antérieures où je n’ai pas pu vérifier le modèle. Les prochaines entrées devront indiquer la variante exacte quand elle est connue.

[Prompt log](PROMPT_LOG.md) · [Repository instructions](AGENTS.md)

## 2026-11-20 — Review of the Week 2 report

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Compare the newly pulled Week 2 report with the agreed project protocol and identify what to add.
- **Checks** — Read the report from commit `0a47bab`, compared it with the project specification and discussion log, and used the previously reproduced notebook outputs and normalized duplicate counts.

### Exact prompt

> J'ai pull le report du week2, qu'est ce qu'il faudrait ajouter comparé à ce qu'on s'est dit?

### Output

Le rapport décrit bien ce qui a été exécuté en Week 2. Il présente le corpus, explique le sous-échantillon de 10 000 essais et donne les résultats du modèle majoritaire. **L’ajout prioritaire est le protocole sur les sujets inédits**, qui est au cœur de votre spécification.

1. **Objectif et découpage.** Rétablir le titre ou la question de recherche sur les sujets inédits. Présenter le découpage actuel comme une première expérience, puis décrire le protocole convenu. Réserver trois sujets entiers, constituer un test « sujets vus » avec les mêmes effectifs humains/IA et faire la validation en trois plis groupés par sujet sur le train. Le futur test sur un générateur d’IA inédit peut rester une extension.
2. **Baseline et résultats.** Nommer les chiffres actuels comme les résultats du `DummyClassifier` en validation croisée sur le train. Une fois **TF-IDF + régression logistique** exécuté, ajouter un tableau comparant, pour les deux tests, le **F1 de la classe IA**, le **taux de faux positifs** (essais humains signalés / total des essais humains) et les matrices de confusion. Présenter les scores après les avoir mesurés.
3. **Nettoyage.** Préciser que le notebook trouve zéro doublon **exact**. Après normalisation de l’Unicode, de la casse et des espaces, le corpus brut contient **six groupes de doublons, soit douze lignes**. Documenter la règle retenue et le nombre de lignes conservées avant le découpage final.
4. **Limites.** La provenance des textes est très liée à la classe. Présenter la longueur des essais comme une piste à tester, car une partie de l’écart observé peut venir des différences entre sources.

Dans la conclusion, je distinguerais le **résultat déjà mesuré** avec le modèle majoritaire et l’**expérience à terminer** avec TF-IDF sur les deux tests.

[Week 2 report](<report/Week 2. Data Preparation and Baseline.md>) · [Project specification](report/project-specification.md)

## 2026-11-20 — Add the topic-based evaluation to the Week 2 report

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Add the agreed topic-based split and validation plan to the report.
- **Checks** — Checked the report's existing split and the project specification. Verified that the new text describes future work and that the generator holdout is presented as optional.

### Exact prompt

> oui ajoute ça

The student annotated the recommendation to reserve three topics, match the class counts in a familiar-topic test, and use three validation folds grouped by topic.

### Output

J’ai ajouté au rapport le découpage prévu avec trois sujets réservés, deux tests aux mêmes effectifs par classe et trois plis de validation groupés par sujet. Le test sur un générateur inédit figure comme extension facultative.

[Updated Week 2 report](<report/Week 2. Data Preparation and Baseline.md>)

## 2026-11-27 — Week 3 topic holdout and Lab 6

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Implement the agreed topic-based evaluation, tune the two text classifiers, and apply soft voting.
- **Checks** — Ran all six code cells against the local DAIGT v2 CSV. Checked essay uniqueness after normalization, split coverage, topic separation in the test and grouped folds, matching test class counts, and the saved metrics and figures. Checked that the Week 2 notebook was byte-identical.

### Exact prompt

> Il y a normalement un notebook nommé week2. Peux tu faire un nouveau notebook nommé week3 qui reprend le week2 en appliquant ce qu'il manquait pour le week2 (les sujets complètements différents pour éviter le "data leakage") et le lab6 qu'on vient de faire.

### Output

J’ai créé et exécuté [Week3.ipynb](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/notebooks/Week3.ipynb>).

- **Découpage par sujet.** Trois sujets entiers sont réservés au test et exclus de l’entraînement et de la validation. Les tests sur sujets connus et inédits contiennent chacun **4 162 textes humains et 1 429 textes IA**. La validation se fait en trois plis groupés par sujet, avec TF-IDF ajusté dans chaque pli.
- **Lab 6.** Le notebook optimise la régression logistique et Complement Naive Bayes avec `GridSearchCV`, puis les combine par vote souple.

Sur les sujets inédits, le vote obtient un **F1 IA de 0,903** et signale à tort **0,62 %** des textes humains. La régression logistique seule obtient un F1 de **0,896** et **3,10 %** de fausses alertes.

J’ai aussi épinglé les dépendances et mis à jour les journaux du projet.

[Project notebook](../notebooks/Week3.ipynb)

## 2026-11-27 — Annotate the Week 3 notebook

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Explain the main steps in the Week 3 code with short English comments.
- **Checks** — Compared the parsed Python for all six code cells, compiled each cell, and verified the saved notebook and its recorded outputs.

### Exact prompt

> Peux tu annoter le code

### Output

J’ai ajouté des commentaires courts en anglais dans [Week3.ipynb](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/notebooks/Week3.ipynb>). Ils expliquent le rôle de `prompt_name`, la séparation des sujets, la validation et le calcul des faux positifs. J’ai vérifié les six cellules de code et leurs sorties enregistrées.

[Project notebook](../notebooks/Week3.ipynb)

## 2026-11-27 — Explain the Week 3 notebook and leakage controls

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Explain the six Week 3 code cells and how the evaluation protects against leakage.
- **Checks** — Read all six cells in the saved notebook. Verified the split assertions, the topic groups used in validation, the location of TF-IDF inside the pipeline, and the use of test labels for evaluation.

### Exact prompt

> Peux tu m’expliquer simplement le code de Week3, cellule par cellule, surtout comment on évite le data leakage ?

### Output

Dans [Week3.ipynb](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/notebooks/Week3.ipynb>), le **data leakage** serait par exemple d’utiliser les textes du test pour apprendre le vocabulaire. Le notebook sépare les données avant d’entraîner les modèles, puis réserve des sujets entiers pour mesurer leur capacité à traiter une consigne inédite.

1. **Charger et nettoyer les textes.** Le CSV fournit le texte, son label (`0` humain, `1` IA) et son sujet (`prompt_name`). Le code uniformise la casse et les espaces pour repérer les doublons et retire toutes leurs copies. Ainsi, le même essai ne peut pas se retrouver à la fois dans l’entraînement et le test.

2. **Former les deux tests.** `GroupShuffleSplit` réserve trois sujets entiers au **test inédit**. Par exemple, tous les essais conservés de `Phones and driving` vont dans ce test. Le **test connu** prend d’autres essais sur des sujets représentés dans l’entraînement, avec les mêmes nombres de textes humains et IA que le test inédit. Le code vérifie que chaque essai appartient à un seul jeu.

3. **Régler les deux modèles.** `GridSearchCV` essaie plusieurs réglages pour la régression logistique et Complement Naive Bayes. À chaque pli, les sujets de validation sont séparés des sujets d’entraînement. Le `Pipeline` apprend le vocabulaire et les poids TF-IDF **uniquement sur les textes d’entraînement du pli**, puis applique cette transformation aux textes de validation. Les deux tests finaux restent réservés à l’évaluation.

4. **Construire le vote souple.** Le modèle de référence prédit toujours la classe majoritaire. Le vote souple réentraîne les deux modèles optimisés sur le jeu d’entraînement et moyenne leurs probabilités de prédire « IA ».

5. **Évaluer sur les deux tests.** Les modèles déjà entraînés font leurs prédictions. Les labels du test servent à calculer les scores et les matrices de confusion. Le **taux de faux positifs** est le pourcentage de textes humains signalés à tort comme IA.

6. **Afficher les résultats.** Les deux graphiques comparent le F1 de la classe IA et les faux positifs, sur sujets connus et inédits, pour chaque modèle.

[Project notebook](../notebooks/Week3.ipynb)

## 2026-11-27 — Write the Week 3 report

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Write the Week 3 report in English and summarize its contents.
- **Checks** — Read the Week 2 report and project specification. Checked split sizes, selected hyperparameters, and scores against the saved Week 3 notebook. Read back the report and checked the notebook link.

### Exact prompt

> Peux tu faire un rapport pour le week3. dis moi ce que t'as mis

### Output

J’ai rédigé le [rapport Week 3](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/Week 3. Topic-Based Evaluation and Ensemble Learning.md>) en anglais, dans le même format que celui de Week 2.

J’y ai mis le nettoyage du corpus, le découpage en sujets connus et inédits, les étapes qui évitent le *data leakage*, puis l’optimisation des deux modèles et leur combinaison par vote souple. Un tableau compare les quatre modèles sur les deux tests.

Sur les sujets inédits, le vote souple obtient le meilleur **F1 de la classe IA (0,903)** et produit **26 fausses alertes**, contre **129** pour la régression logistique. Le rapport montre aussi que le vote manque davantage de textes IA.

[Week 3 report](<../report/Week 3. Topic-Based Evaluation and Ensemble Learning.md>)

## 2026-11-27 — Verify Lab 6 Part II completion

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Verify the five Lab 6 Part II requirements shown in the attached screenshot.
- **Checks** — Validated the Week 3 notebook and read its saved grid-search results and figures. Compared the project specification and Week 3 report with the screenshot. Queried the live GitHub branch refs and compared the remote main commit and tracked files with the local Git status.

### Exact prompt

> Peux tu vérifier que tous ces points ont été fait?

The attached screenshot shows the five requirements from Lab 6 Part II.

### Output

| Point du Lab 6 | État | Vérification |
| --- | --- | --- |
| Optimiser les modèles avec Grid Search | **Fait** | `GridSearchCV` a sélectionné `C=4.0` pour la régression logistique et `alpha=1.0` pour Complement Naive Bayes. [Notebook Week 3](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/notebooks/Week3.ipynb>) |
| Inclure cette étape dans la proposition finale | **Partiel** | La proposition décrit la validation groupée par sujet. Il reste à y ajouter `GridSearchCV` et les réglages retenus. [Proposition](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/project-specification.md:47>) |
| Appliquer une méthode d’ensemble | **Fait** | Le vote souple combine les deux modèles optimisés. Il obtient un F1 de **0,903** sur les sujets inédits. |
| Discuter les résultats et présenter les figures dans le rapport final | **Partiel** | Le rapport Week 3 compare les deux tests. Les trois figures sont dans le notebook. Il reste à intégrer cette analyse et les figures au rapport final. [Rapport Week 3](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/Week 3. Topic-Based Evaluation and Ensemble Learning.md>) |
| Pousser le code sur GitHub | **À faire** | J’ai vérifié la branche distante `main`. Elle est au commit `7d33b16`. Le notebook et le rapport Week 3 sont encore des fichiers locaux non suivis par Git. [Branche main](https://github.com/IRiyane/Machine-Learning-projet/tree/main) |

## 2026-11-27 — Add Lab 6 evaluation results to the final report

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Add the Week 3 model comparison and figures to the submission source, and explain how to describe the grid search in the proposal.
- **Checks** — Confirmed the submission source in the README. Cross-checked the comparison with the Week 3 report and saved notebook outputs. Verified the three PNG files and their relative links. Confirmed that the existing proposal text remains byte-identical.

### Exact prompt

> Discuter les résultats et présenter les figures dans le rapport final : ok ajoute.
> La proposition décrit la validation groupée par sujet. Il reste à y ajouter `GridSearchCV` et les réglages retenus.   c'est à dire?

### Output

J’ai ajouté le tableau comparatif, l’analyse des résultats et les trois figures au [document source du rapport final](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/project-specification.md>). Sur les sujets inédits, le vote souple obtient le meilleur F1 (**0,903**) et réduit les fausses alertes de **129 à 26** par rapport à la régression logistique. Il détecte aussi moins de textes IA.

Pour la **proposition**, la validation groupée explique **comment on forme les trois plis**. Décrire `GridSearchCV`, c’est préciser **quels réglages ont été essayés et comment on a choisi les meilleurs**. Le critère était le F1 moyen de la classe IA sur les trois plis.

- **Régression logistique** — `C` testé à 0,1, 1 et 4. Valeur retenue **4**.
- **Complement Naive Bayes** — `alpha` testé à 0,1, 0,5 et 1. Valeur retenue **1**.

[Submission source](../report/project-specification.md#lab-6-week-3-evaluation-results)

## 2026-11-27 — Next experiments to improve the essay detector

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Prioritize follow-up experiments and assess whether a neural model could be tested.
- **Checks** — Calculated the current precision and recall from the recorded confusion-matrix counts. Checked the official documentation for threshold tuning, character TF-IDF, and DistilBERT.

### Exact prompt

> Quel serait les next step pour améliorer les précisions? Peut on utiliser un systeme de neural network ?

### Output

Oui, on peut tester un réseau de neurones. Sur les sujets inédits, le vote de Week 3 a déjà une **précision de 97,9 %** parmi les textes signalés comme IA. Son **rappel est de 83,8 %**. Il détecte 1 197 des 1 429 textes IA et déclenche 26 fausses alertes. Je viserais donc à **détecter plus de textes IA en gardant peu de fausses alertes**. [Résultats Week 3](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/project-specification.md:87>)

1. **Ajuster le seuil du vote.** Essaie plusieurs seuils sur les plis de validation groupés par sujet. Un seuil plus strict peut réduire les fausses alertes et faire manquer davantage de textes IA. La courbe précision-rappel permet de choisir le compromis. [Documentation scikit-learn](https://scikit-learn.org/stable/modules/classification_threshold.html)
2. **Tester le TF-IDF sur les caractères.** Garde la régression logistique et essaie des suites de 3 à 5 caractères. Cela donne au modèle accès à des fragments de mots et à des motifs de ponctuation. Vérifie si ça aide sur les sujets de validation. [Documentation TF-IDF](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)
3. **Adapter DistilBERT.** C’est un réseau de neurones préentraîné sur des textes anglais. On peut l’ajuster sur les essais étiquetés « humain » ou « IA », puis comparer son rappel, son F1 et ses fausses alertes à ceux du vote avec les mêmes plis groupés. [Fiche DistilBERT](https://huggingface.co/distilbert/distilbert-base-uncased) · [Guide de classification de textes](https://huggingface.co/docs/transformers/tasks/sequence_classification)

Choisis le modèle et le seuil sur la validation groupée. Pour confirmer un gain après ces essais, l’idéal est d’avoir un nouveau lot de sujets réservé au test final.

## 2026-11-27 — Document the planned Week 4 experiments

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Record the three agreed follow-up experiments in the report.
- **Checks** — Read back both Markdown files and verified that the submission source links to the Week 4 experiment section.

### Exact prompt

> Dans le rapport, indique qu'on testera ça au week4

### Output

J’ai ajouté au [rapport Week 3](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/Week 3. Topic-Based Evaluation and Ensemble Learning.md>) les essais prévus pour Week 4. On testera le réglage du seuil du vote souple, le TF-IDF sur les caractères et l’adaptation de DistilBERT.

L’objectif est de détecter davantage de textes IA tout en gardant peu de fausses alertes. Le [document source du rapport final](<C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/project-specification.md>) renvoie aussi à ce plan.

[Week 4 experiment plan](../report/Week%203.%20Topic-Based%20Evaluation%20and%20Ensemble%20Learning.md#week-4-experiments)

## 2026-11-27 — Embed the Week 3 figures in the report

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Put all three figures inside a single PDF and update the Markdown figure references.
- **Checks** — Rendered and inspected all three PDF pages. Verified the embedded images against the source figures at pixel level and confirmed that the original PNGs are available in the saved Week 3 notebook before removing the separate copies.

### Exact prompt

> Peux tu mettre les screen shot dans le rapport directement au lieu de le placer à part

The attached screenshot shows the report folder and its separate figures directory.

### Output

J’ai intégré les trois figures directement dans le PDF du rapport. J’ai retiré le dossier de copies séparées et les légendes du document Markdown renvoient aux pages correspondantes.

:codex-file-citation{path="C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/Project-Report.pdf" purpose="output"}

[PDF report](../report/Project-Report.pdf)

## 2026-11-27 — Clarify the error increase on unseen topics

- **Student** — Nathan Kang
- **AI model** — Codex (GPT-6 family; exact variant not recorded)
- **Purpose** — Verify and clarify how the report discusses errors on unseen topics.
- **Checks** — Cross-checked the error totals with the confusion matrices, rendered the three updated PDF pages, and verified the updated discussion on page 2 and the three embedded figures.

### Exact prompt

> Tu l'as bien dis dans le rapport?

### Output

Le rapport mentionnait déjà la baisse du F1. J’ai précisé dans la **discussion, page 2**, que les trois modèles font plus d’erreurs sur les sujets inédits.

Pour le vote souple, le total passe de **65 à 258 erreurs**. Les fausses alertes restent à **26** sur chaque test. La hausse vient des textes IA manqués, qui passent de **39 à 232**.

:codex-file-citation{path="C:/Users/natha/Documents/GitHub/Machine-Learning-projet/report/Project-Report.pdf" purpose="output"}

[PDF report](../report/Project-Report.pdf#page=2)

## 2026-11-20 — Coherence review of the notebook and project documents

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Opus 5.5, `claude-opus-5-5`)
- **Purpose** — Check that the Week 2 notebook and the project documents are consistent with each other.
- **Checks** — Read every tracked document and dumped all notebook cells with their outputs. Recounted duplicates in the raw CSV (exact, stripped, case- and whitespace-normalized), the number of topics, the AI share per topic, and the number of essays under 50 words.

### Exact prompt

> ok verifie un peu mon code et dit moi si tot est coherent, verifie aussi les autres docs

### Output

Le code tourne et le Dummy est bien justifié, mais le notebook ne suit pas le protocole de la spécification. Le split est aléatoire sur 10 000 essais, avec `StratifiedKFold(5)`. La spec prévoit au contraire 3 sujets réservés, un test « sujets vus » aux mêmes effectifs par classe et 3 plis groupés par sujet. TF-IDF + régression logistique est importé mais pas entraîné. La part d'IA varie de 14 % à 70 % selon le sujet, donc le choix des sujets réservés doit être justifié. Côté documents : le chiffre de 12 doublons n'est pas reproduit par le notebook, la spec annonce environ 40 features stylistiques alors que la baseline utilise TF-IDF, `requirements.txt` est vide et les trois fichiers de gouvernance sont vides.

## 2026-11-27 — What the governance policy requires and next steps

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Opus 5.5, `claude-opus-5-5`)
- **Purpose** — Turn the course's Project Brief & Governance Policy into a concrete action plan for the team.
- **Checks** — Read the two-page policy PDF and compared it with the current repository layout, the prompt log, the empty contribution and audit files, the Week 2 report, and the notebook code.

### Exact prompt

> attend en fait je comprend plus c'est qoi ce que je doit faire avec ce nouveau fichier, concretement c quoi la marche a suivre et quesque je doit faire mtn

### Output

Le PDF ne demande pas de nouveau livrable. Il précise comment le rendu final est noté : 14 points pour le groupe et 6 points pour l'oral individuel. Voici les actions à faire :

1. **Découper le projet en 4 modules, avec un responsable chacun**, dans `CONTRIBUTIONS.md`. Le brief prévoit des groupes de 4 et vous êtes 3, donc il faut demander à la prof comment adapter.
2. **Corriger le notebook**, car une fuite de données non détectée plafonne la note technique à 10/20 : test sur les sujets réservés, plis groupés par sujet, TF-IDF dans un `Pipeline`, seeds fixées.
3. **Choisir 4 à 6 prompts « contraints » pour `PROMPT_LOG.md`**, au moins un par étudiant. Ils doivent montrer le passage d'un prompt vague à un prompt qui précise le schéma, la limite anti-fuite, les hypothèses et un plan de repli.
4. **Documenter au moins 4 erreurs de l'IA dans `AI_AUDIT.md`**, au moins une par étudiant, avec la cause et la vérification du correctif.
5. **Archive** : remettre `PROMPT_LOG.md` à la racine, figer les versions dans `requirements.txt`, puis faire le rapport PDF avec des intervalles de confiance et l'analyse des erreurs.
6. **Oral** : chaque étudiant doit pouvoir expliquer chaque ligne de son module.

La priorité immédiate est de se répartir les modules et de corriger le split.

## 2026-11-27 — Reconciling the Project Guidelines with the governance brief

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Opus 5.5, `claude-opus-5-5`)
- **Purpose** — Compare the 29-slide Project Guidelines with the Governance Policy brief and adjust the project plan.
- **Checks** — Read all 29 slides. Compared team size, governance file counts and location, the Step 2 and Step 3 requirements, the report template and language rule, and the milestone weights against the brief and the current project specification.

### Exact prompt

> y'a lui aussi

### Output

Les deux documents se complètent. Les guidelines ajoutent surtout des points sur le contenu technique. Elles autorisent les groupes de 2 à 4 : être 3, c'est OK. Elles demandent 3–5 prompts et 3 erreurs d'IA, contre 4–6 et 4 dans le brief. On vise les chiffres les plus stricts, et ce sont les fichiers du dossier `ai_governance/` qui feront foi. Le plan doit s'élargir au-delà de LR + CNB :
- un pipeline « autoML v0.1 » avec plusieurs modèles standards et du tuning d'hyperparamètres ;
- des benchmarks issus de l'état de l'art ;
- un ensemble ;
- un modèle hors cours justifié par un article scientifique.

Le rapport doit être en anglais, sinon la note est divisée par 2, et LaTeX rapporte +1 à +2. Chaque erreur d'IA doit montrer la version avant et après la correction.

## 2026-11-27 — Concrete Week 3 action list

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Opus 5.5, `claude-opus-5-5`)
- **Purpose** — Turn the Week 3 milestone and the Step 2–3 guidelines into a task list.
- **Checks** — Compared the Week 3 assessment criteria (model relevance, experimental methodology, comparison with the baseline, analysis of results) with the open Week 2 items and the governance requirements.

### Exact prompt

> donc concretement c quoi les actions a faire la pour le week 3

### Output

Week 3 : terminer les points ouverts du Week 2, c'est-à-dire le split par sujets et TF-IDF + LR. Ensuite, comparer plusieurs modèles standards avec un tuning en `GroupKFold`, puis les évaluer sur les deux tests avec le F1 de la classe IA, le FPR et des IC bootstrap. Terminer par l'analyse des erreurs et le rapport Week 3 en anglais. Chaque étudiant ajoute au moins un prompt contraint et une erreur d'IA vérifiée. L'ensemble et le modèle hors cours peuvent être démarrés en Week 3 et finis en Week 4.

## 2026-11-27 — Restart from Week 2 using only the course documents

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Opus 5.5, `claude-opus-5-5`)
- **Purpose** — List the required work from Week 2 onward using only the instructor's Project Guidelines and Governance Policy, setting aside the team's own Markdown documents.
- **Checks** — Mapped the milestone table, Steps 2 and 3, the report template, and the governance rubric to the current Week2.ipynb code.

### Exact prompt

> bon ok ne regarde pas les md qui sont dedans, la actuellement reprennons depuis le week 2, et on va se baser uniquement sur ce qui es demandé dans les fichiers du projet donné par la prof. EN faisant il faut qu'on fasse quoi

### Output

Liste des tâches par semaine, d'après les deux PDF de la prof :
- **Week 2 :** analyse des données, prétraitement justifié, plan d'apprentissage et de test anti-fuite, baseline avec calibration justifiée, benchmarks de l'état de l'art, pipeline autoML v0.1, risques et plan.
- **Week 3 :** limites de la v0.1, versions avancées, ensemble, un modèle hors cours avec un article de référence, comparaison avec la baseline.
- **Week 4 :** rapport en anglais selon le modèle de plan et oral.

La gouvernance s'applique tout au long du projet. Le test sur des sujets inédits n'est pas imposé par la prof : c'est un choix de l'équipe.

## 2026-11-27 — Review of a teammate's Week 3 notebook

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Opus 5.5, `claude-opus-5-5`)
- **Purpose** — Check what a teammate's Week 3 notebook (local copy in Downloads) implements and whether it meets the instructor's Week 3 and governance requirements.
- **Checks** — Read every cell and its saved outputs, parsed the full results table, and compared the code with Step 3 of the Project Guidelines and the Governance Policy rubric. The notebook was not re-run.

### Exact prompt

> la dedans quesqui a ete fait et esque ca respecte

### Output

Le notebook met en place :
- le nettoyage des doublons (12 lignes retirées) ;
- le split par sujets avec un test « sujets connus » aux mêmes effectifs ;
- `StratifiedGroupKFold(3)`, avec TF-IDF dans le pipeline ;
- le tuning de la régression logistique et de Complement NB ;
- un soft voting ;
- l'évaluation avec F1 IA et FPR sur les deux tests.

Il n'y a pas de fuite détectée. Le F1 de la régression logistique passe de 0,992 sur les sujets connus à 0,896 sur les sujets inédits. Il manque pour la Step 3 et le brief :
- les intervalles de confiance ;
- d'autres modèles standards ;
- un modèle hors cours appuyé sur un article ;
- la validation de l'ensemble avant le test ;
- l'analyse des erreurs et des limites ;
- la variabilité selon les sujets réservés ;
- la déclaration de l'usage de l'IA.

## 2026-12-09 — Explain the topic split and check for leakage

- **Student** — Lucas Goutodier
- **AI model** — Not recorded
- **Purpose** — Explain the cleaning and topic-split code of the Week 3 notebook line by line and check for leakage between training, the familiar-topic test and the unseen-topic test.
- **Checks** — Gave the AI only the code of sections 1 and 2 and the split sizes printed by the notebook. Asked it not to change the split and to state its assumptions. Compared each claim with the assertions and the split summary table in the [Week 3 notebook](../notebooks/Week3.ipynb). The error found is recorded in the [AI audit](../AI_AUDIT.md).

### Exact prompt

> Voici le code de nettoyage et de découpage des données de notre projet de machine learning (détection d'essais écrits par une IA, dataset DAIGT v2, colonnes text, label et prompt_name).
>
> [Code des sections 1 et 2 de `notebooks/Week3.ipynb` : chargement, suppression des doublons normalisés, `GroupShuffleSplit`, construction du test sur sujets connus et assertions.]
>
> Sortie du notebook : 44 868 essais au départ, 12 lignes de doublons supprimées, 44 856 essais sur 15 sujets. Entraînement : 19 035 humains et 14 639 IA sur 12 sujets. Test sur sujets connus : 4 162 humains et 1 429 IA. Test sur sujets inédits : 4 162 humains et 1 429 IA sur 3 sujets.
>
> Explique ligne par ligne ce que fait chaque étape, en particulier la suppression des doublons, GroupShuffleSplit et la construction du test sur sujets connus. Vérifie ensuite s'il y a une fuite de données entre l'entraînement, le test sur sujets connus et le test sur sujets inédits.
> Contraintes : ne propose pas de modifier le split, appuie-toi uniquement sur le code donné, et signale clairement toute hypothèse que tu fais.

### Output

L'IA explique chaque étape :
- `dropna` ne retire aucune ligne ici ;
- la normalisation (NFKC, casefold, espaces) sert uniquement à détecter les doublons, et `keep=False` supprime toutes les copies (12 lignes) ;
- avec un entier, `test_size=3` réserve 3 sujets entiers à `GroupShuffleSplit` ;
- le test sur sujets connus est tiré classe par classe pour reproduire les effectifs du test inédit (4 162 humains, 1 429 IA).

Verdict sur les fuites :
- aucun essai n'est partagé entre les trois ensembles, ce que garantit la dernière assertion ;
- le partage des sujets entre l'entraînement et le test connu est voulu, puisqu'il sert à mesurer la performance sur des sujets vus ;
- aucun sujet inédit n'apparaît dans l'entraînement.

Risque résiduel signalé : des quasi-doublons (ponctuation, fautes de frappe) ne seraient pas détectés par la normalisation.

Erreur relevée : l'IA affirme que `assert familiar_topics <= train_topics` confirme que les 12 sujets sont tous dans le test connu, et que c'est vrai « par construction ». L'assertion vérifie seulement que ses sujets font partie de ceux de l'entraînement. Le chiffre de 12 vient du tableau récapitulatif. L'IA mentionne aussi une « hypothèse 4 » qu'elle n'a jamais définie.

## 2026-12-09 — Week-by-week checklist of the course requirements

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Sonnet 5.5, `claude-sonnet-5-5`)
- **Purpose** — List what each milestone required and mark what the repository already covers.
- **Checks** — Compared the course requirements summarised in the prompt log with the notebooks, reports and governance files on `main`. Searched the notebooks and reports for bootstrap, calibration, state of the art, error analysis and risks.

### Exact prompt

> ok a part ca mtn il reste quoi a faire, tu sais quoi fait la liste de chaque chose qu'il fallait faire chaque semaine et coche ou pas

### Output

Liste par semaine :
- **Week 1** : spécification complète.
- **Week 2** : EDA, nettoyage, split anti-fuite et baseline faits. Manquent la calibration justifiée, l'état de l'art, le pipeline « autoML v0.1 » et les risques.
- **Week 3** : versions avancées, ensemble, DistilBERT et comparaison avec la baseline faits. Manquent les intervalles de confiance et l'analyse des erreurs.
- **Week 4** : rapport final et oral à faire.
- **Gouvernance** : `CONTRIBUTIONS.md` vide, une seule erreur dans `AI_AUDIT.md`, aucun prompt de Lucas.

Priorités : le rapport final, la gouvernance, puis les intervalles de confiance et l'analyse des erreurs.

## 2026-12-09 — Write the final report

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Sonnet 5.5, `claude-sonnet-5-5`)
- **Purpose** — Draft the final report in English from the Week 3 and Week 4 results, using notions from the course.
- **Checks** — Attached Lesson 2 (model selection), Lesson 3 (evaluation metrics) and Lecture 6 (ensemble learning and grid search). Every score was taken from the saved outputs of the Week 3 and Week 4 notebooks. Recomputed precision, recall, F1 and false-positive rate from the confusion counts, and checked that they match the notebooks.

### Exact prompt

> ok commencon le rapport /humanizer:humanizer , Soit concis et clair n'oublie pas que nous sommes des etudiants. Tu peu si necessaire utiliser des notions du cours

### Output

Rapport final en LaTeX : [Report_Group_XX.tex](../report/Report_Group_XX.tex). Il suit le plan demandé :
- business scope, formalisation avec le risque empirique et les métriques du cours ;
- données et méthodologie : nettoyage, split par sujets, folds groupés, hyperparamètres ;
- résultats des huit modèles sur les deux tests ;
- discussion : modèle recommandé, limites, état de l'art, déclaration de l'usage de l'IA.

Le soft vote est recommandé : 0,62 % de faux positifs et un F1 de 0,903 sur les sujets inédits. Les intervalles de confiance proposés dans ce premier jet ont ensuite été limités aux modèles dont le bootstrap est calculé dans le notebook Week 4 (voir l'[audit](../AI_AUDIT.md)).

## 2026-12-09 — Second review of the final report

- **Student** — Riyane Idrissi Kaitouni
- **AI model** — Claude Code (Claude Sonnet 5.5, `claude-sonnet-5-5`)
- **Purpose** — Review the final report again for unclear or AI-sounding sentences and list what should change.
- **Checks** — Asked for a list of changes instead of a rewrite. Checked the flagged definition of overfitting against Lesson 2.

### Exact prompt

> ok refait un /humanizer:humanizer pour etre sur et dit moi ce qui devrait etre modifier

### Output

Cinq corrections proposées :
- deux phrases de suite qui commencent par « Every » ;
- une phrase mal construite sur le TF-IDF par caractères ;
- une tournure « not only » à rendre directe ;
- une phrase de conclusion inutile sur la baseline ;
- l'emploi du mot « overfitting » pour l'écart entre sujets connus et inédits.

Le dernier point est une erreur de fond : au sens du cours, l'overfitting compare l'erreur d'entraînement et l'erreur de test. Ici, l'écart vient d'un changement de distribution. La phrase a été corrigée dans le rapport (voir l'[audit](../AI_AUDIT.md)).
