# [Bjoern's Favorite Pet]
## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur Web, Moteurs de recherche, Réseaux sociaux (ici X).]
**Techniques utilisées :** [OSINT (Open Source Intelligence), Énumération d'utilisateurs.]

**Étapes de reproduction :**
1. Repérer le compte officiel de l'utilisateur "Bjoern" au sein de l'application ou sur des plateformes externes mentionnées.
2. Analyser les publications, les photos ou les descriptions de profil de Bjoern à la recherche d'informations personnelles.
3. Identifier le nom de son animal de compagnie (un chat) mentionné dans ses partages.
4. Confirmer que le nom du chat est "Zaya". Ce nom peut ensuite être utilisé pour répondre à une question de sécurité "Quel est le nom de votre animal favori ?" afin de réinitialiser son mot de passe.

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Faiblesse des questions de sécurité (Insecure Password Recovery).]
* **Composant affecté :** [Formulaire de réinitialisation de mot de passe / Profil utilisateur.]
* **Niveau de sévérité estimé :** [Critique (peut mener à une prise de contrôle de compte admin).]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Usurpation d'identité d'un employé ou d'un administrateur. Si Bjoern a des privilèges élevés, l'attaquant accède à des données sensibles.]
* **Risques potentiels :** [Accès non autorisé à des comptes privilégiés, Fuite de données internes, Modification non autorisée de la configuration du site.]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * Supprimer les questions de sécurité basées sur des informations pouvant être trouvées publiquement.
    * Implémenter l'authentification à deux facteurs (2FA).
* **Bonnes pratiques de sécurité :**
    * Sensibiliser les utilisateurs aux risques du partage d'informations personnelles sur les réseaux sociaux.
    * Utiliser des liens de réinitialisation de mot de passe envoyés par email avec un jeton (token) unique au lieu de questions de sécurité.

---

## 5. Preuves / Artifacts