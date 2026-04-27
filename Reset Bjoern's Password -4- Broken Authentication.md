# [Reset Bjoern's Password]
## 1. Méthodologie
*Description étape par étape de l'approche OSINT utilisée pour résoudre le challenge.*

**Outils utilisés :** [Navigateur Web, Google Search, Twitter (X), GitHub, Facebook, Archives historiques des codes postaux allemands.]
**Techniques utilisées :** [OSINT (Open Source Intelligence), Recherche historique.]

**Étapes de reproduction :**
1. Repérer l'utilisateur "Bjoern" (bjoern@juice-sh.op) et sa question de sécurité : "What is your zip code of your primary school?".

2. Consulter son profil Twitter (@bkimminich) pour trouver le lien vers son GitHub.

3. Depuis GitHub, accéder à son site personnel (bkimminich.github.io).

4. Suivre le lien vers son compte Facebook (en cliquant sur l'icone).

5. Sur Facebook, identifier le nom de son école primaire.

6. Rechercher l'adresse de l'école et son code postal actuel (25436 Uetersen).

7. Constater que le code postal actuel ne fonctionne pas. Rechercher le code postal de cette même zone tel qu'il existait avant la chute du mur de Berlin (système de codes postaux de l'ancienne Allemagne de l'Ouest ou de l'Est selon la localisation).

8. Saisir l'ancien code postal pour réinitialiser le mot de passe (West-2082).

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Récupération de mot de passe non sécurisée via des questions de sécurité basées sur des données publiques.]

* **Composant affecté :** [Formulaire de réinitialisation de mot de passe.]

* **Niveau de sévérité estimé :** [Élevé (permet une prise de contrôle de compte après une recherche ciblée).]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Usurpation d'identité d'un administrateur.]

* **Risques potentiels :** [Accès frauduleux aux données personnelles du compte, Possibilité de modifier les paramètres de sécurité pour verrouiller l'utilisateur légitime, Utilisation du compte compromis pour mener d'autres attaques internes.]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :** [Désactiver les questions de sécurité au profit de l'envoi de tokens de réinitialisation par email ou SMS.]

* **Bonnes pratiques de sécurité :** [Obliger l'authentification multi-facteurs (MFA), Limiter le nombre de tentatives sur la réponse à la question de sécurité (Rate Limiting).]

---

## 5. Preuves / Artifacts

* Note historique : Le système de codes postaux allemands a été totalement refondu en 1993 après la réunification. Les anciens codes ne comportaient que 4 chiffres au lieu de 5 actuellement.

*[![alt ByPassLogin](<img/Bjoern's Twitter.png>)]*
*[![alt ByPassLogin](<img/Bjoern's GIthub.png>)]*
*[![alt ByPassLogin](<img/Bjoern's Facebook.png>)]*
*[![alt ByPassLogin](<img/Bjoern's Elementary School.png>)]*