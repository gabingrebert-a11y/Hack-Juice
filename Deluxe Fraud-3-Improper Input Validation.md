# [Deluxe Fraud]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Burp Suite/Inspecteur requête réseau]
**Techniques utilisées :** [Parameter Tampering (Modification de paramètres)]

**Étapes de reproduction :**
1.  [Nous commençons par créer un compte vierge et nous nous y connectons]
2.  [Accès à la page ``Become a Deluxe Membe``]
3.  [L'application demande un paiement de 49.00$, on paye donc via ``Portefeille ou carte`` et nous interceptons la requête de validation du paiement]
4.  [On modifie donc la requête, plusieurs manières de procéder, la plus simple est de modifier le ``paymentMode``, nous le changeons en n'importe quoi par exemple ``none`` et la requête va tout de même être envoyée et acceptée par le serveur]
5.  [Notre compte devient donc un compte ``Deluxe`` sans débit d'argent réel (ou malgré un échec de paiement), et nous obtenons le flag]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Improper input validation (Improper Payment Validation)]
* **Composant affecté :** [Endpoint de gestion des adhésions (/rest/deluxe-membership)]
* **Niveau de sévérité estimé :** [Élevé]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Perte potentiellement très lourde financière, perte de prestige / confiance, risque de fraude massive voire également de perdre des clients]
* **Risques potentiels :** [Accès à des fonctionnalités exclusives réservées aux membres payants (livraison gratuite, offres spéciales), Access à des pages et offres spéciales inédites]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Vérification du moyen et fond de paiement avant de donner le rôle ``Deluxe``, si l'un des deux n'est pas valide il ne faut pas donner le rôle, or ici nous le donnons même si les vérifications ne sont pas bonnes, l'ordre n'est pas bon]
    * [Patiente/ délivrer le rôle après vérification de l'opération auprès de la banque]
    * [Modifier la requête pour qu'elle délivre un contenu strict et ne pas pouvoir ajouter d'élément ou en modifier facilement]
* **Bonnes pratiques de sécurité :**  
    * [Vérifier la validité des utilisateurs Deluxe déjà présents sur le site]
    * [Vérifier les autres requêtes concernant les paiements et vérifier que le même problème n'existe pas]

---

## 5. Preuves / Artifacts (Optionnel)

*[![Deluxe screen](<img/DeluxeScreen.png>)]*
*[![BrupsSuite requete deluxe 1 (prise d'un site internet)](<img/RequeteDeluxe1.png>)]*
*[![BrupsSuite requete deluxe 2 (prise d'un site internet)](<img/requeteDeluxe2.png>)]*