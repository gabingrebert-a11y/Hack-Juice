# [Reset Jim's Password]

## 1. Méthodologie
*Description étape par étape de l'approche OSINT utilisée pour résoudre le challenge.*

**Outils utilisés :** [Injection SQL, Data donnée par le site, Navigateur web]
**Techniques utilisées :** [OSINT, Recherche internet]

**Étapes de reproduction :**

1. Regarder quelle est la question secrète pour réinitialiser le mot de passe de Jim.

2. Connection au compte de Jim à l'aide d'une injection SQL.

3. Collecte de Data données directement sur le site OWASP (Lieux de livraison enregistrés).

4. Recherche google pour les prénoms les plus courant ayant comme diminutifs Sam.

5. Se déconnecter et reset le mot de passe de Jim en essayant les différents prénom possible.

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Injection SQL, OSINT Leakage].

* **Composant affecté :** Données sauvegardées (Diminutif du prénom du frère de Jim).

* **Niveau de sévérité estimé :** [Critique +].
(Ici la faille majeure est la possibilité de se connecter à n'importe quel compte avec une simple injection SQL puisque je n'aurais pas pu trouver 
le nom du frère de Jim si je n'avais pas eu la possibilité de me connecter à son compte.)

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Vol de n'importe quel compte du site y compris ceux des admins, vol de données confidentielles (comme la localisation des utilisateurs).]

* **Risques potentiels :** [Localisation d’employés ou d'utilisateurs via les lieux de livraison enregistrés, destruction via connection aux comptes admins.]

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :** [Empêcher la connection aux comptes via une faille SQL, Remplacer les questions secrètes par des liens de récupération sécurisés (e-mail, SMS, MFA), anonymiser le nom des utilisateurs dans les lieux de livraison enregistrés.]

* **Bonnes pratiques de sécurité :** [Anonymiser le nom des utilisateurs des enregistrés et mettre en place une page login sans faille SQL.]

---

## 5. Preuves / Artifacts (Optionnel)

*[![alt ByPassLogin](<img/FailleSQLJim.png>)]*
*[![alt SavedPlace](<img/LieuxEnregistres.png>)]*