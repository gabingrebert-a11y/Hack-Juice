# [Forgotten Developer Backup]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [None]
**Techniques utilisées :** [Injection de Null Byte, forced Browsing]

**Étapes de reproduction :**
1.  [*Découverte du répertoire* -> nous nous sommes rendus dans le dossier /ftp, pour avoir accès à ce fichier nous avons été regarder le fichier Robots.txt qui nous montre le /ftp, également avec le ffuf nous pouvons le trouver ou même encore dans le fichier main.js]
2.  [*Identification de la faille de chemin* -> nous avon essayer d'accéder au fichier de sauvegarde package.json.bak en utilisant l'injection de Null Byte. Le fichier recherché est package.json.bak et nous forçons le serveur à l'interpréter comme la fin du chemin d'accès.]
3.  [*Construction de l'Exploit (Injection de Null Byte)* -> Le serveur gère la requête ``.../ftp/package.json.bak%2500.md`` va récupérer notre URL et passer en travers de notre fichier et nous permettre directement de récupérer le fichier ``package.json.bak`` en signalant la fin de la chaîne de caractères avec ``%2500`` et faire abstraction du .md ce qui nous permet de le lire]
4.  [*Confirmation de la réussite* -> La lecture du fichier ``package.json.bak`` et nous donne accès au package de l'application (voir dossier Fichier -> package_json_bak)]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Injection de Null Byte (Null Byte Injection)]
* **Composant affecté :** [Système de gestion des fichiers et chemins]
* **Niveau de sévérité estimé :** [Élevé]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Divulgation d'informations sensibles (Confidentiel) et fuite de propriété intellectuelle]
* **Risques potentiels :** [Connaissance du système -> révélation des dépendances et de la structure du projet, attaque possible identique sur d'autres fichiers, possibilité de Remote Code Execution (élévation de privilège)]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [évaluation stricte de la chaîne de caractères, s'assurer que l'attaque Null Byte soit inefficace et que la gestion de fichiers vérifie le nom complet]
    * [Déplacement de fichiers, migrer les fichiers comme le package JSON en dehors du répertoire public accessible par tous]
* **Bonnes pratiques de sécurité :**
    * [Mettre à jour les dépendances du package.json pour éviter d'exposer une faille due à une librairie obsolète]

---

## 5. Preuves / Artifacts

*[![alt text](<img/Forgotten_dev_Backup.png>)]*