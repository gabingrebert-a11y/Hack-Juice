# [Payback Time]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Burp Suite (Proxy & Repeater).]
**Techniques utilisées :** [Manipulation de paramètres (Parameter Tampering), Business Logic Error.]

**Étapes de reproduction :**
1. Se connecter à l'application avec les identifiants accountant@juice-sh.op.

2. Ajouter un article au panier tout en interceptant la requête sortante (généralement une requête POST vers /api/BasketItems/ ou /rest/basket/X/item).

3. Dans le corps de la requête (JSON), modifier la valeur de la quantité ou du prix (si présent) pour insérer une valeur négative (ex: -100).

4. Envoyer la requête modifiée. En consultant le panier, le montant total devient négatif, validant ainsi le challenge.

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Erreur de Logique Métier (Business Logic Error) / Validation d'entrée insuffisante.]
* **Composant affecté :** [Système de gestion du panier et API de commande.]
* **Niveau de sévérité estimé :** [Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Perte financière directe. Un attaquant peut "acheter" des produits et voir son solde créditeur augmenter au lieu de payer l'entreprise.]
* **Risques potentiels :** [Un attaquant pourrait vider les stocks sans dépenser d'argent, ou même générer des avoirs illicites sur son compte client si le système de remboursement automatique se base sur ces données.]

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
        * [Implémenter une validation côté serveur (Server-side validation) pour vérifier que la quantité et le prix sont toujours des entiers positifs (>0).]
        * [Ne jamais faire confiance aux données de prix provenant du client ; le prix doit être récupéré directement dans la base de données via l'ID du produit lors de la transaction.]
* **Bonnes pratiques de sécurité :**
        * [Validation stricte des types de données : Utiliser des schémas de validation (comme Joi ou Express-validator) pour rejeter les nombres négatifs.]

        * [Audit des processus métier : Vérifier que chaque étape du tunnel d'achat recalcule les totaux de manière sécurisée.]