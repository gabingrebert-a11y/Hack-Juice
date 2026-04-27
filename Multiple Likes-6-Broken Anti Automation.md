# [Multiple Likes]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Burp Suite/Inspecteur requête réseau]
**Techniques utilisées :** [API Replay Attack, spamming]

**Étapes de reproduction :**
1.  [Se connecter à un compte et aller liker un objet dans le shop]
2.  [Une fois le  bouton ``j'aim`` cliqué, nous interceptons la requête avec BrupsSuite ou les requêtes de l'inspecteur. (Important, le bouton j'aime se grise après le clic)]
3.  [Nous remarquons que même si le bouton est gris, la requête passe toujours sans erreur, nous avons donc deux possibilités.
La première est de mettre la requête dans un outil d'automatisation qui va inonder le serveur avec la requête et faire plus de 3 likes sur le même item avec un seul compte.
La deuxième est de prendre sa souris et de cliquer très rapidement sur le bouton ``j'aime``, le bouton est gris mais la requête part toujours, le résultat sera le même nous maintiendrons le flag]
4.  [Après un court instant, le serveur procède à nos requêtes et nous obtenons le flag, le compteur de "Likes" dépasse 1 pour un seul utilisateur]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Race Condition, broken anti automatisation.]
* **Composant affecté :** [API de notation des commentaires ``(POST /rest/products/reviews/.../like)``]
* **Niveau de sévérité estimé :** [Faible +]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Influence sur certains produits, latence sur le serveur, perte de clients et potentiellement de chiffre d'affaires si l'opinion des clients est trompeuse]
* **Risques potentiels :** [Si la faille est présente à d'autres endroits sur le site, comme pour les paiements, cela peut devenir très problématique (exemple avec l'utilisation de coupons, ...) / la surcharge de requêtes peut entraîner un Dos du serveur]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Bloquer la requête en vérifiant avec la base de données si l'utilisateur a déjà aimé le produit sélectionné ``(Contrainte d'unicité)``, cela bloquera la possibilité de plusieurs j'aime]
    * [Utiliser des verrous transactionnels lors de la mise à jour des compteurs `(consiste à attendre la fin d'une modification pour vérifier que cette même information n'a pas ou n'est pas en train d'être modifiée)`]
* **Bonnes pratiques de sécurité :**
    * [Ne pas se fier à l'interface visuelle côté client pour empêcher un utilisateur d'exécuter une fonction, il faut l'assurer également dans le Backend]
    * [Vérifier que ce problème n'est pas présent ailleurs sur le site, par exemple sur les items hors stock]

---

## 5. Preuves / Artifacts (Optionnel)

*[![Like page All avec requet](<img/LikeAllImg.png>)]*
*[![Toutes les requets confirmation du like](<img/LikeRequestBug.png>)]*