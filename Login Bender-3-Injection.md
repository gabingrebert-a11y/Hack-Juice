# [Login Bender]

## 1. Méthodologie
*Description étape par étape de l'approche OSINT utilisée pour résoudre le challenge.*

**Outils utilisés :** [Injection SQL]
**Techniques utilisées :** [Injection SQL]

**Étapes de reproduction :**

1. Connection au compte de Bender à l'aide d'une injection SQL.

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Injection SQL].

* **Composant affecté :** Page login.

* **Niveau de sévérité estimé :** [Critique +].
(Ici la faille majeure est la possibilité de se connecter à n'importe quel compte avec une simple injection SQL.)

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Vol de n'importe quel compte du site y compris ceux des admins, vol de données confidentielles (comme la localisation des utilisateurs).]

* **Risques potentiels :** [Localisation d’employés ou d'utilisateurs via les lieux de livraison enregistrés, destruction via connection aux comptes admins.]

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :** [Empêcher la connection aux comptes via une faille SQL.]

* **Bonnes pratiques de sécurité :** [Mettre en place une page login sans faille SQL.]

---

## 5. Preuves / Artifacts (Optionnel)

*[![alt ByPassLogin](<img/FailleSQLBender.png>)]*
