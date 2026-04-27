# [Database Schema]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur Web, Encodage d'URL]
**Techniques utilisées :** [SQL Injection]

**Étapes de reproduction :**
1.  [Nous recherchons un point d'entrée pour accéder à la base de données, après plusieurs tests la barre de recherche des produits est le meilleur endroit pour lancer l'injection]
2.  [Nous modifions donc l'url qui est utilisée dans la barre de recherche ``https://ctf.juice.cyber.epitest.eu/rest/products/search?q=``]
3.  [Dans l'url, nous modifions pour faire une injection SQL, nous utilisons plusieurs éléments, nous prenons les tables depuis la table maître ``sqlite_master``, et nous allons faire une Union pour révéler les tables une à une. Nous procédons à l'injection en faisant sortir l'utl avec ``qwert'))`` --> `https://ctf.juice.cyber.epitest.eu/rest/products/search?q=qwert%27))%20UNION%20SELECT%201,2,3,sql,5,6,7,8,9%20FROM%20sqlite_master%20--%20-`]
4.  [Une fois notre URL modifiée, nous obtenons toutes les tables de la base de données et nous obtenons le flag]
---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [SQL Injection]
* **Composant affecté :** [Base de données SQLite via l'API de recherche]
* **Niveau de sévérité estimé :** [Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Vol de données massive de toutes les informations (utilisateurs, produits et autres), perte de confiance et de client élevé ainsi qu'une perte de revenu]
* **Risques potentiels :** [Cartographie complète de toutes les tables et informations, usurpation d'identité, préparation d'attaque sur le site (identification de faillies, comptes mal supprimés, librairie, ...)]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Changer les paramètres de la requête, retirer la possibilité de pouvoir injecter du code dans l'url et que le serveur l'exécute, notamment avec l'utilisation d'un ORM]
    * [Par mesure de sécurité, changer le nom des tables de la base de données et vérifier si cette faille n'est pas présente ailleurs]
* **Bonnes pratiques de sécurité :**
    * [Appliquer le principe de moindre privilège, ne pas autoriser un simple utilisateur à avoir les droits de lecture]

---

## 5. Preuves / Artifacts (Optionnel)

*[![DB img](<img/DbPreuve.png>)]*