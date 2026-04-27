# [Reset Bender's Password]
## 1. Méthodologie
*Description étape par étape de l'approche OSINT utilisée pour résoudre le challenge.*

**Outils utilisés :** [Navigateur Web, Google Search, Wiki Futurama.]
**Techniques utilisées :** [OSINT (Open Source Intelligence), Ingénierie sociale, Brute-force manuel de variantes de texte.]

**Étapes de reproduction :**
1. Repérer l'utilisateur "Bender" (bender@juice-sh.op) et sa question de sécurité : "In which company did you work before?".

2. Identifier via Google que le nom "Bender" fait référence au personnage de la série Futurama.

3. Rechercher l'historique professionnel du personnage sur les wikis dédiés. Identifier la "Suicide Booth" (cabine de suicide) que Bender a aidé à construire.

4. Trouver le nom de l'entreprise associée : Stop'n'Drop.

5. Tester différentes variations typographiques (stopndrop, StopnDrop, etc.). La réponse correcte acceptée par le système est "Stop'n'Drop", ce qui permet de définir un nouveau mot de passe.

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Récupération de mot de passe non sécurisée (Insecure Password Recovery) / Question de sécurité prévisible.]

* **Composant affecté :** [Formulaire de réinitialisation de mot de passe utilisateur.]

* **Niveau de sévérité estimé :** [Élevé (permet une prise de contrôle totale du compte).]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Compromission de comptes utilisateurs. Si l'utilisateur possède des droits administratifs ou des données sensibles, l'impact est critique.]
* **Risques potentiels :** [Vol d'identité, Accès aux informations personnelles et bancaires enregistrées sur le compte, Modification malveillante des paramètres du compte.]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :** [Remplacer les questions de sécurité par des méthodes de récupération plus robustes (envoi d'un lien unique par email ou SMS), Si les questions de sécurité sont maintenues, s'assurer qu'elles concernent des faits privés et non des informations de culture populaire ou publiques.]
* **Bonnes pratiques de sécurité :** [Mettre en place un mécanisme de verrouillage du compte (lockout) après plusieurs tentatives infructueuses sur la question de sécurité pour éviter le "guessing", Encourager l'utilisation de l'authentification multi-facteurs (MFA).]

## 5. Preuves / Artifacts (Optionnel)