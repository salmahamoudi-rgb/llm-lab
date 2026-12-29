# RENDU — Salma Hamoudi

Évaluation : reconstruire l'assistant, puis déployer ses modèles par le pipeline.

Dépôt : https://github.com/salmahamoudi-rgb/llm-lab

---

## Étape 1 — Repartir de zéro

Vérification que le compte est propre : numéro de compte, pile `llm-lab` inexistante, aucun dépôt ECR.

![Étape 1 : vérification](captures/01-etape1-verification.png)

## Étape 2 — Lab 4 : CloudFormation

Sortie de `describe-stacks` :

![Étape 2 : sortie de la pile](captures/02-etape2-pile.png)

L'interface répond à une question :

![Étape 2 : première réponse](captures/03-etape2-chat.png)

## Étape 3 — Lab 5 : le pipeline CI/CD

Exécution rouge de la tâche 4 (`MAX_CARACTERES` passé à 400000) : `test` échoue, `deploy` est ignoré, et la version en service ne change pas.

![Étape 3 : test en échec](captures/04-etape3-test-rouge.png)

Historique de l'onglet Actions :

![Étape 3 : historique](captures/05-etape3-actions.png)

## Étape 4 — Lab 6 : le modèle affiné

L'assistant `eps-assistant` donne la bonne adresse de l'école :

![Étape 4 : modèle affiné](captures/06-etape4-chat.png)

Rappel moyen sur 5 questions : 40,7 % pour `llama3.2:3b` (0 réponse sur 5 à plus de 80 %), et 100 % pour `eps-assistant` (5 sur 5).

![Étape 4 : rappels](captures/07-etape4-rappel.png)

## Étape 5 — Lab 7 : la recherche documentaire (RAG)

Une réponse avec sa ligne « Sources » :

![Étape 5 : réponse avec sources](captures/19-etape5-sources.png)

Rappels avec et sans RAG, sur 5 questions. Le modèle affiné en service, `mon-assistant:v2`, obtient 100 % avec et sans RAG. La mesure du modèle d'origine `llama3.2:3b` sans RAG a été interrompue par un redémarrage de l'application. Pour comparaison, ce modèle obtenait 40,7 % à l'étape 4, interrogé directement dans Ollama, sans RAG.

![Étape 5 : quatre rappels](captures/20-etape5-rappels.png)

Après l'ajout du paragraphe « Événements » dans `app/connaissances.md`, l'assistant connaît la session TEF Canada, sans aucun réentraînement. Ici, c'est même le modèle d'origine `llama3.2:3b` qui répond, grâce au passage [54] :

![Étape 5 : session TEF](captures/21-etape5-tef.png)

---

## Partie 1 — Registre de modèles dans S3

![Partie 1 : versionnage activé](captures/08-partie1-versioning.png)

## Partie 2 — Version v1 publiée

![Partie 2 : contenu du registre](captures/09-partie2-s3.png)

## Partie 4 — Questions sur le script de déploiement

**Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?**

Le modèle est déjà sur le disque de l'instance : retélécharger 2 Go serait inutile. Pour un retour en arrière, il suffit donc de changer le nom du modèle dans `.env` et de redémarrer l'application. C'est rapide, et cela ne dépend pas du registre S3.

**Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?**

Le script supprime le fichier, affiche « Empreinte différente » et s'arrête avec `exit 1`. Le job `deploy` échoue et les étapes suivantes ne s'exécutent pas. Le `.env` n'est pas modifié, car la bascule vient après la vérification : l'ancien modèle reste en service.

**Le modèle est créé sous le nom `eps-assistant:v1`, et non `eps-assistant`. Pourquoi est-ce utile ?**

Plusieurs versions peuvent coexister dans Ollama sans s'écraser. On sait exactement laquelle est en service, le pipeline peut le vérifier, et on peut revenir à une version précise.

## Partie 5 — Le pipeline déploie v1

![Partie 5 : étape Déployer le modèle](captures/10-partie5-deploiement-v1.png)

![Partie 5 : interface avec eps-assistant:v1](captures/11-partie5-interface-v1.png)

## Partie 6 — Version v2 publiée

Voie choisie : **voie B**, le modèle Colab de l'enseignant, publié sous le nom `mon-assistant`, version `v2`.

![Partie 6 : v1 et v2 dans le registre](captures/12-partie6-s3-v1-v2.png)

## Partie 7 — Déploiement de v2, puis retour à v1

Premier déploiement de v2 :

![Partie 7 : déploiement de v2](captures/13-partie7-deploiement-v2.png)

Retour à v1, sans téléchargement :

![Partie 7 : retour à v1](captures/14-partie7-retour-v1.png)

L'interface avec v2 (capture prise après la partie 8 et l'activation du RAG) :

![Partie 7 : interface avec v2](captures/15-partie7-interface-v2.png)

**Problème rencontré.** Lors d'un premier retour à v1, le script a retéléchargé le modèle alors qu'il était déjà dans Ollama. Cause probable : avec `set -o pipefail`, `grep -q` s'arrête dès qu'il trouve la ligne, ce qui peut interrompre `ollama list` et faire croire que le modèle est absent. J'ai remplacé `grep -q "^$NOM "` par `grep "^$NOM " > /dev/null` dans `deploy/deployer_modele.sh`, pour que toute la liste soit lue.

---

## Partie 8 — Interface personnalisée

Modifications : couleur principale vert canard, bandeau coloré avec sous-titre, bulles arrondies, message d'accueil, titre de l'onglet « Assistant de Salma ». Modification personnelle : un pied de page avec mon nom.

Avant :

![Partie 8 : avant](captures/16-partie8-avant.png)

Après :

![Partie 8 : après](captures/17-partie8-apres.png)

Le changement de titre a fait échouer `test_page_accueil`, qui cherchait « LLM Lab ». J'ai mis le test à jour pour qu'il cherche « Assistant de » :

![Partie 8 : test en échec](captures/18-partie8-test-echec.png)

---

## Partie 9 — Questions de synthèse

**1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?**

Il pèse 2 Go. Git est fait pour du texte : il garderait chaque version pour toujours, le dépôt deviendrait très lourd à cloner, et GitHub refuse les fichiers de plus de 100 Mo. Le dépôt contient à la place `deploy/modele.env`, la description du modèle : nom, version, emplacement S3, empreinte et prompt système.

**2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?**

Elle prouve que le fichier téléchargé est exactement celui prévu, ni corrompu ni remplacé. Si le fichier changeait dans S3, l'empreinte ne correspondrait plus au prochain téléchargement : le déploiement serait annulé et l'ancien modèle resterait en service. En revanche, si cette version est déjà dans Ollama, le script ne télécharge rien et le remplacement passe inaperçu, sans effet sur le service.

**3. Pourquoi générer une URL d'envoi dans CloudShell, plutôt que de coller des identifiants AWS dans Colab ?**

L'URL ne permet qu'une seule action, envoyer un fichier à un emplacement précis, et elle expire au bout d'une heure. Des identifiants AWS donneraient accès à tout ce que mon compte peut faire. Ils pourraient aussi rester dans le notebook et être partagés avec lui par erreur.

**4. Le chemin S3 contient déjà la version. À quoi sert alors le versionnage du bucket ?**

Le chemin distingue les versions que je choisis de publier. Le versionnage protège contre les erreurs : si `v1/model.gguf` est écrasé ou supprimé, l'ancien fichier est conservé par S3 et peut être restauré.

**5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir pour 20 versions successives ?**

v1 était toujours dans Ollama, sur le disque de l'instance : il n'y avait qu'à modifier `.env` et redémarrer l'application. Mais 20 versions de 2 Go font 40 Go, alors que le disque en fait 30. Il faudrait supprimer automatiquement les anciennes versions avec `ollama rm`, en gardant les deux ou trois dernières. Les autres resteraient dans S3 et pourraient être retéléchargées.
