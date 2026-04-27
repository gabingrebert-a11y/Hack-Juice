# [Change Bender's Password]
## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Burp Suite (Proxy & Repeater), Outils de développement du navigateur (F12).]
**Techniques utilisées :** [Manipulation de paramètres (Parameter Tampering), Contournement de logique métier (Logic Bypass).]

**Étapes de reproduction :**

1. [Se connecter au compte de Bender (en utilisant la faille SQL).]

2. [Se rendre sur la page pour changer le mot de passe.]

3. [Remplir le formulaire avec un "Mot de passe actuel" erroné et un nouveau mot de passe, puis intercepter la requête.]

4. [Dans le corps de la requête, modifier la valeur associée au mot de passe actuel pour la laisser vide ("") ou supprimer totalement le paramètre.]

5. [Envoyer la requête modifiée. Le serveur valide le changement sans vérifier l'ancien mot de passe, confirmant la réussite.]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Contournement de l'authentification / Validation insuffisante du flux de modification.]
* **Composant affecté :** [API de gestion des utilisateurs.]
* **Niveau de sévérité estimé :** [Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Rupture de la confiance utilisateur. Si un attaquant accède momentanément à une session (via un ordinateur resté ouvert ou une faille XSS), il peut verrouiller définitivement l'utilisateur légitime hors de son propre compte.]
* **Risques potentiels :** [Prise de contrôle persistante d'un compte (Account Takeover), Élévation de privilèges si la faille affecte également des comptes administrateurs.]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**

        * Appliquer une vérification stricte côté serveur : la requête doit être rejetée si le champ "current password" est vide, nul ou absent.

        * Re-vérifier systématiquement le mot de passe actuel en base de données avant d'autoriser l'écriture du nouveau mot de passe.

* **Bonnes pratiques de sécurité :** 

        * Défense en profondeur : Ne jamais se fier uniquement aux validations effectuées côté client (JavaScript).

        * Envoyer une notification par email à l'utilisateur dès que son mot de passe est modifié.

##  5. Preuves / Artifacts