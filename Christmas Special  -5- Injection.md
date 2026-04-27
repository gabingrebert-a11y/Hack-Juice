# [Christmas Special]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** Burp Suite (Proxy), Navigateur Web.
**Techniques utilisées :** IDOR (Insecure Direct Object Reference), Parameter Tampering.

**Étapes de reproduction :**
1. [Consultation de la base de données pour identifier l'ID unique du produit "Christmas Special" (non accessible via l'interface standard) via cette url : https://ctf.juice.cyber.epitest.eu/rest/products/search?q=qwert%27))%20UNION%20SELECT%20id,name,description,price,deluxePrice,6,7,8,9%20FROM%20Products%20--%20- .]

2. Sélection d'un produit standard disponible sur le site et clic sur "Ajouter au panier".

3. Interception de la requête HTTP (POST/GET) via un proxy (ex: Burp Suite) avant qu'elle n'atteigne le serveur. Remplacement de l'ID du produit standard par l'ID du "Christmas Special" récupéré à l'étape 1.

4. Envoi de la requête modifiée. Vérification dans le panier que l'objet "Christmas Special" a bien été ajouté malgré son indisponibilité publique.

---

# 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [IDOR (Insecure Direct Object Reference) / Parameter Tampering]
* **Composant affecté :** [Fonctionnalité "Ajout au panier" (Shopping Cart) et validation des commandes.]
* **Niveau de sévérité estimé :** [Élevé]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :**  [Perte financière (achat de produits à des prix erronés ou non destinés à la vente), problème de gestion des stocks, et accès à des produits confidentiels ou en pré-lancement.]
* **Risques potentiels :** [Un attaquant pourrait automatiser ce processus pour vider le stock de produits rares ou acheter des articles à prix nul si la validation du prix dépend aussi de l'ID envoyé.]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :** [Validation côté serveur : Ne jamais faire confiance aux ID envoyés par le client. À la réception de la requête, le serveur doit vérifier si l'utilisateur a le droit d'ajouter cet ID spécifique au panier (vérification de disponibilité, de statut "public").]
* **Bonnes pratiques de sécurité :**  [Utilisation d'ID indirects : Utiliser des références indirectes (Map/Hash) pour la session utilisateur au lieu des ID directs de base de données, rendant la devinette d'ID plus difficile, Intégrité des transactions : Revérifier le prix et la disponibilité au moment du paiement, et pas seulement à l'ajout au panier.]