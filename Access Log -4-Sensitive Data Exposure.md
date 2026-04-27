# [Access Log]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [ffuf]
**Techniques utilisées :** [Forced Browsing]

**Étapes de reproduction :**
1.  [Après exécution du ffuf nous avons pu numéroter tous les ports disponibles. Après observations et tests, nous nous rendons compte que le dossier support nous intéresse. Également, nous pouvons trouver le dossier support dans le fichier main.js]
2.  [Une fois dans le dossier support, nous faisons une déduction et nous mettons /logs. Généralement le fichier support sert au développeur, pour la maintenance, un fichier logs est probablement présent. Également, un autre FUZZ est possible et permet de découvrir également les fichiers et sous-dossiers du dossier support]
3.  [Un fois sur la page nous pouvons ouvrir le fichier ``access.log.2025-12-08``]
4.  [Une fois le fichier téléchargé, le flag apparaît]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Sensitive Data Exposure]
* **Composant affecté :** [Le serveur WEB (Système de gestion des fichiers)]
* **Niveau de sévérité estimé :** [Moyen +]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Fuite de données client (adresse IP, données de navigation), perte de confiance]
* **Risques potentiels :** [Cartographie de l'application Web, établissement des requêtes et des statuts, identifications d'utilisateurs.Peut servir de reconnaissance pour des attaques plus graves]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Remediation Fixes -> rendre le fichier seulement accessible pour un compte de niveau administrateur ou alors un compte spécifique]
    * [Migration des logs -> Changer l'emplacement des logs pour les rendre inaccessibles depuis la racine web publique]
* **Bonnes pratiques de sécurité :**
    * [Analyse du fichier -> suppression de toutes informations potentiellement dangereuses]

---

## 5. Preuves / Artifacts
*[![alt text](<img/Logs.png>)]*
