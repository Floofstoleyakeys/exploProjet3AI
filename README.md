Cette version est la version à corriger.

L'IA à été utilisée pour proposer une idée de départ, puis pour créer l'interface graphique de app.py. Elle à aussi été utilisée pour résoudre les bugs qui ont été rencontrés et pour écrire le guide de déploiement (README.md).

Comment utiliser app.py: (interface graphique)
- dans le fichier qui le contient, ouvrir powershell
- .\venv\Scripts\Activate.ps1
- python -m streamlit run app.py

on peut maintenant utiliser l'interface graphique pour analyser n'importe quel message recu, ou voir les messages déjas analysés.

Comment utiliser watch_inbox.py: (analyse automatique)
- dans le fichier qui le contient, ouvrir powershell
- .\venv\Scripts\Activate.ps1
- python watch_inbox.py
- (PREMIÈRE UTILISATION) Authoriser la connection avec le compte google.

Les messages reçus sont maintenant analysés, communiqués à l'app, et sont stocké dans logs.



# Guide de déploiement et de reproduction
## LocalPhish Detector

**Projet :** LocalPhish Detector  
**Technologies principales :** Python, Streamlit, Ollama, Llama 3.2 et Gmail API  
**Système d'exploitation de référence :** Windows 10/11  
**Type de déploiement :** Application locale

---

# 1. Présentation du projet

LocalPhish Detector est une application locale de détection de courriels potentiellement frauduleux (phishing).

Elle utilise un modèle d'intelligence artificielle exécuté localement avec Ollama afin d'analyser le contenu des courriels et d'estimer leur niveau de risque.

Le projet comporte deux fonctionnalités principales :

- **Analyse manuelle :** l'utilisateur peut importer un fichier `.eml` ou copier-coller le contenu d'un courriel dans une interface Streamlit.
- **Analyse automatique :** un programme Python surveille une boîte Gmail et analyse périodiquement les nouveaux courriels non lus.

Les résultats des analyses automatiques sont conservés dans des fichiers JSONL, ce qui permet de consulter un historique et des statistiques dans l'interface Streamlit.

### Architecture générale

1. Gmail reçoit les courriels.
2. `watch_inbox.py` récupère les nouveaux messages grâce à la Gmail API.
3. Le contenu est transmis à Ollama.
4. Le modèle Llama 3.2 analyse le message.
5. Les résultats sont enregistrés dans le dossier `logs/`.
6. Streamlit affiche les résultats et permet les analyses manuelles.

Toutes les analyses par intelligence artificielle sont effectuées localement. La connexion à Gmail nécessite toutefois un accès Internet.

---

# 2. Prérequis matériels et logiciels

## 2.1 Matériel

Configuration de référence :

- Ordinateur Windows.
- Minimum recommandé de 8 Go de mémoire vive.
- 16 Go de mémoire vive recommandés pour une utilisation plus confortable.
- Espace disque suffisant pour Python, Ollama et le modèle d'IA.
- Connexion Internet pour l'installation initiale et l'accès à Gmail.

Le modèle utilisé est relativement léger, mais ses performances dépendent du matériel disponible.

## 2.2 Logiciels nécessaires

| Logiciel | Version ou configuration |
|---|---|
| Windows | Windows 10 ou 11 |
| Python | Python 3.13.15 |
| pip | Version fournie avec Python, 26.2.1 |
| Ollama | 0.40.21 |
| Llama | `llama3.2:3b` |
| Streamlit | 1.68.0 |
| Gmail API | API activée dans Google Cloud |

## 2.3 Bibliothèques Python

Les bibliothèques nécessaires sont :

- `streamlit` : interface graphique.
- `requests` : communication avec Ollama.
- `google-api-python-client` : accès à Gmail API.
- `google-auth-httplib2` : authentification Google.
- `google-auth-oauthlib` : authentification OAuth2.

Les modules `json`, `os`, `time`, `base64`, `re`, `datetime`, `email` et `glob` sont inclus dans la bibliothèque standard de Python.

---

# 3. Installation des logiciels

## 3.1 Installer Python

Télécharger Python depuis :

https://www.python.org/downloads/

Pendant l'installation, activer l'option **Add Python to PATH**.

Vérifier l'installation dans PowerShell :

```powershell
python --version
pip --version
```

Conserver les versions affichées pour la documentation du déploiement.

## 3.2 Installer Ollama

Télécharger Ollama depuis :

https://ollama.com/download

Installer le logiciel pour Windows.

Ouvrir PowerShell et télécharger le modèle utilisé par le projet :

```powershell
ollama pull llama3.2:3b
```

Vérifier que le modèle est disponible :

```powershell
ollama list
```

Le modèle doit apparaître sous le nom :

```text
llama3.2:3b
```

Ollama fournit une API locale accessible à l'adresse :

```text
http://localhost:11434/api/generate
```

## 3.3 Créer le dossier du projet

Créer un dossier nommé :

```text
localPhishDetector
```

Ouvrir PowerShell dans ce dossier.

Créer un environnement virtuel Python :

```powershell
python -m venv venv
```

L'activer :

```powershell
.\venv\Scripts\Activate.ps1
```

Si PowerShell bloque l'activation des scripts, utiliser temporairement cette commande dans le terminal courant :

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Puis réessayer l'activation.

## 3.4 Installer les dépendances

Mettre pip à jour :

```powershell
python -m pip install --upgrade pip
```

Installer les bibliothèques :

```powershell
python -m pip install streamlit requests google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

Vérifier Streamlit :

```powershell
streamlit --version
```

Vérifier les bibliothèques installées :

```powershell
python -m pip list
```

Pour conserver les versions exactes de l'environnement utilisé, générer un fichier :

```powershell
python -m pip freeze > requirements.txt
```

Ce fichier permettra de reproduire les mêmes dépendances ultérieurement.

---

# 4. Configuration de Gmail API et OAuth2

L'analyse automatique nécessite une autorisation permettant à l'application de consulter une boîte Gmail.

Le projet utilise OAuth2 plutôt qu'un mot de passe Gmail. Cette méthode permet d'autoriser l'accès sans enregistrer le mot de passe du compte dans le programme.

## 4.1 Créer un projet Google Cloud

1. Ouvrir https://console.cloud.google.com/.
2. Créer un nouveau projet nommé `LocalPhishDetector`.
3. Sélectionner ce projet.
4. Ouvrir la section **APIs & Services**.
5. Activer la **Gmail API**.

## 4.2 Configurer l'écran de consentement OAuth

Dans Google Auth Platform :

1. Configurer le nom de l'application : `LocalPhishDetector`.
2. Configurer l'audience de l'application.
3. Pour un projet personnel en mode test, sélectionner l'audience appropriée, généralement External.
4. Dans la section Audience, ajouter l'adresse Gmail utilisée comme utilisateur de test.

Le compte utilisé pour l'authentification doit être autorisé dans la liste des utilisateurs de test.

## 4.3 Configurer les autorisations

Dans la section Data Access, ajouter le scope suivant :

```text
https://www.googleapis.com/auth/gmail.readonly
```

Cette autorisation permet uniquement la lecture des courriels.

L'application ne peut donc pas envoyer, supprimer ou modifier les messages avec cette autorisation.

## 4.4 Créer les identifiants OAuth2

1. Ouvrir la section Clients.
2. Créer un nouveau client OAuth.
3. Sélectionner le type **Desktop app**.
4. Télécharger le fichier JSON fourni par Google.
5. Renommer le fichier en :

```text
credentials.json
```

Placer ce fichier dans le dossier principal du projet, au même niveau que `watch_inbox.py`.

**Important :** ce fichier contient des informations sensibles. Il ne doit pas être publié sur GitHub ou partagé publiquement.

---

# 5. Structure du projet

La structure attendue est la suivante :

```text
localPhishDetector/
│
├── app.py
├── watch_inbox.py
├── requirements.txt
├── credentials.json
├── token.json
├── processed_emails.json
├── .gitignore
│
├── logs/
│   └── YYYY-MM-DD.jsonl
│
└── venv/
```

Certains fichiers sont générés automatiquement pendant l'utilisation :

- `token.json` : jeton OAuth2 obtenu après l'autorisation Google.
- `processed_emails.json` : identifiants des courriels déjà analysés.
- `logs/` : historique quotidien des analyses.
- `venv/` : environnement virtuel Python.

Il n'est pas nécessaire de créer manuellement ces fichiers générés.
---

# 6. Configuration de l'application

## 6.1 Configuration d'Ollama

Les deux programmes utilisent le modèle :

```python
MODEL = "llama3.2:3b"
```

L'adresse de l'API locale est :

```python
OLLAMA_URL = "http://localhost:11434/api/generate"
```

Le modèle doit être installé et Ollama doit être en fonctionnement pour effectuer une analyse.

## 6.2 Configuration de la surveillance Gmail

Dans `watch_inbox.py`, les paramètres principaux sont :

```python
SCOPES = [
    "https://www.googleapis.com/auth/gmail.readonly"
]

MODEL = "llama3.2:3b"

OLLAMA_URL = "http://localhost:11434/api/generate"

CHECK_INTERVAL = 30
```

Le programme vérifie la boîte de réception toutes les 30 secondes.

La recherche Gmail actuelle utilise :

```python
q="is:unread in:inbox"
```

Ainsi, seuls les courriels non lus présents dans la boîte de réception sont recherchés.

Les identifiants déjà analysés sont conservés dans `processed_emails.json`, afin d'éviter de répéter les analyses lors d'un redémarrage normal du programme.

## 6.3 Configuration des journaux

Les analyses automatiques sont enregistrées dans le dossier :

```text
logs/
```

Chaque journée possède son propre fichier JSONL.

Exemple :

```text
logs/
├── 2026-12-08.jsonl
├── 2026-12-09.jsonl
└── 2026-12-10.jsonl
```

Chaque ligne du fichier représente une analyse indépendante.

Les informations conservées comprennent :

- Date et heure de l'analyse.
- Date du courriel.
- Expéditeur.
- Sujet.
- Verdict.
- Niveau de risque.
- Raisons de la classification.
- Conseil fourni par l'intelligence artificielle.

Le contenu intégral du courriel n'est pas conservé dans les journaux.

---

# 7. Mise en service

## 7.1 Premier démarrage de la surveillance Gmail

Ouvrir PowerShell dans le dossier principal du projet.

Activer l'environnement virtuel :

```powershell
.\venv\Scripts\Activate.ps1
```

Démarrer le programme :

```powershell
python watch_inbox.py
```

Lors du premier démarrage, un navigateur s'ouvre pour demander l'autorisation d'accéder à Gmail.

1. Se connecter avec le compte Gmail autorisé.
2. Accepter les permissions demandées.
3. Une fois l'autorisation accordée, le fichier `token.json` est créé automatiquement.

Les démarrages suivants réutilisent normalement ce jeton et ne nécessitent pas une nouvelle authentification.

Une fois la connexion réussie, le terminal affiche que la surveillance de la boîte de réception est active.

## 7.2 Démarrer l'interface Streamlit

Ouvrir un deuxième terminal PowerShell dans le même dossier.

Activer également l'environnement virtuel :

```powershell
.\venv\Scripts\Activate.ps1
```

Démarrer Streamlit :

```powershell
streamlit run app.py
```

Le navigateur ouvre normalement l'interface à l'adresse :

```text
http://localhost:8501
```

L'application comporte trois sections :

- **Tableau de bord :** statistiques sur les analyses automatiques.
- **Historique :** consultation des analyses enregistrées.
- **Analyse manuelle :** importation d'un fichier `.eml` ou analyse d'un texte copié-collé.

Les résultats de l'analyse automatique sont lus directement depuis les fichiers JSONL.

## 7.3 Fonctionnement simultané

Les deux programmes sont indépendants.

Il est donc possible de laisser fonctionner `watch_inbox.py` dans un terminal tout en utilisant Streamlit dans un autre.

L'architecture de fonctionnement est la suivante :

```text
Terminal 1
watch_inbox.py
       |
       v
     Gmail
       |
       v
     Ollama
       |
       v
      logs/
       |
       v
Terminal 2
Streamlit (app.py)
```

Fermer Streamlit n'interrompt pas la surveillance Gmail.

Fermer `watch_inbox.py` arrête toutefois la surveillance automatique.

L'ordinateur doit rester allumé, connecté à Internet et disposer d'Ollama en fonctionnement pour que les analyses automatiques puissent être effectuées.

---

# 8. Vérification et tests

Après l'installation, effectuer les tests suivants.

| Test | Résultat attendu |
|---|---|
| Vérifier Python | La version Python s'affiche |
| Vérifier Ollama | Le modèle `llama3.2:3b` est disponible |
| Démarrer `watch_inbox.py` | Connexion Gmail réussie |
| Autoriser Gmail | Création de `token.json` |
| Recevoir un courriel non lu | Détection par le programme |
| Effectuer une analyse | Affichage d'un verdict dans PowerShell |
| Enregistrer une analyse | Création ou mise à jour d'un fichier JSONL |
| Redémarrer le programme | Les courriels déjà analysés sont ignorés |
| Démarrer Streamlit | Ouverture de l'interface |
| Consulter l'historique | Affichage des analyses enregistrées |
| Effectuer une analyse manuelle | Affichage du résultat dans Streamlit |

Pour les tests, utiliser des courriels fictifs ou des messages de démonstration. Ne pas cliquer sur des liens suspects ni ouvrir des pièces jointes inconnues.

---

# 9. Dépannage

## 9.1 Impossible de contacter Ollama

Vérifier qu'Ollama fonctionne et que le modèle est installé :

```powershell
ollama list
```

Vérifier également l'accès à l'API locale :

```powershell
Invoke-RestMethod http://localhost:11434/api/tags
```

## 9.2 Erreur OAuth2 403 access_denied

Vérifier que :

- Le compte Gmail est inscrit dans la liste des utilisateurs de test.
- Le projet Google Cloud sélectionné est le bon.
- La Gmail API est activée.
- Le scope `gmail.readonly` est configuré.

## 9.3 Fichier credentials.json introuvable

Vérifier que `credentials.json` se trouve dans le dossier principal du projet, à côté de `watch_inbox.py`.

Vérifier également que le client OAuth créé est de type Desktop app.

## 9.4 Courriels analysés plusieurs fois

Vérifier que `processed_emails.json` existe et que le programme peut écrire dans le dossier du projet.

Si ce fichier est supprimé, les courriels non lus déjà présents pourront être analysés de nouveau.

## 9.5 Historique vide dans Streamlit

Vérifier que :

- Le dossier `logs/` existe.
- Les fichiers `.jsonl` contiennent des entrées.
- Streamlit a été lancé depuis le dossier principal du projet.

---

# 10. Limites et considérations de sécurité

LocalPhish Detector est un outil expérimental de détection de phishing.

Il ne constitue pas une garantie de sécurité.

Les limites principales sont :

- Le modèle peut produire des faux positifs et des faux négatifs.
- Le modèle n'est pas spécialisé exclusivement dans la détection de phishing.
- L'analyse dépend de la qualité du contenu extrait du courriel.
- La surveillance automatique nécessite que le programme soit en fonctionnement.
- La version actuelle recherche uniquement les courriels non lus de la boîte de réception.
- Les analyses automatiques ne sont pas effectuées lorsque l'ordinateur est éteint ou que le programme est fermé.

Les résultats doivent être interprétés comme des indications et non comme une preuve définitive qu'un courriel est frauduleux ou légitime.

L'application ne doit pas supprimer ou bloquer automatiquement des courriels.

Les fichiers `credentials.json` et `token.json` doivent être protégés. Les journaux peuvent contenir des adresses électroniques et des sujets de messages : ils doivent également être conservés de manière sécurisée.

---

# 11. Conclusion

LocalPhish Detector combine un modèle d'intelligence artificielle local, une interface graphique et une connexion à Gmail afin de proposer une solution de détection de courriels potentiellement frauduleux.

L'application permet à la fois l'analyse manuelle et la surveillance automatique d'une boîte de réception.

L'utilisation d'Ollama permet de réaliser les analyses par intelligence artificielle sur l'ordinateur local, sans transmettre le contenu des courriels à un service d'IA infonuagique.

Les journaux JSONL assurent la conservation des résultats et permettent leur consultation ultérieure dans Streamlit.

Le projet peut être étendu avec de nouvelles fonctionnalités, notamment des statistiques avancées, une gestion des alertes et une automatisation du démarrage de la surveillance.
