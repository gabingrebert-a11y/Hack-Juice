# [Email Leak]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [None]
**Techniques utilisées :** [Modification de l'Url]

**Étapes de reproduction :**
1.  [Nous avons étudié les requêtes réseau, on voit une requête avec whoami chargée à chaque lancement du site, cette requête se charge de récupérer des informations sur l'utilisateur (email, id, ...)]
2.  [On copie l'URL de la requête dans le navigateur (https://ctf.juice.cyber.epitest.eu/rest/user/whoami), puis on va la modifier pour récupérer des informations sur un utilisateur de notre choix]
3.  [On fait des recherches sur les retours, rapidement nous arrivons sur les CallBack, une technique permettant de renvoyer des données. Sur internet, les Hackers Éthique modifient l'url en rajoutant un ? suivie d'un = avec l'utilisateur de notre choix]
4.  [Après nous avons le flag avec cette URL ``https://ctf.juice.cyber.epitest.eu/rest/user/whoami?callback=ttt``]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Open Redirect]
* **Composant affecté :** [Le serveur WEB (Système de gestion des fichiers)]
* **Niveau de sévérité estimé :** [Moyen +]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Fuite de données client (email, id), perte de confiance]
* **Risques potentiels :** [Identifications d'utilisateurs, usurpation d'identité]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Remediation Fixes -> rendre le fichier seulement accessible pour un compte de niveau administrateur ou alors un compte spécifique]
    * [cacher l'origine de la requête dans l'onglet réseau]
* **Bonnes pratiques de sécurité :**
    * [encodage de sortie -> encoder le json de sortie pour le rendre illissible]

---

## 5. Preuves / Artifacts

*[![alt text](<img/EmailLeak.png>)]*