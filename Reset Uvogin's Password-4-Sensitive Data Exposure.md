# [Reset Uvogin's Password]
## 1. Méthodologie
*Description étape par étape de l'approche OSINT utilisée pour résoudre le challenge.*

**Outils utilisés :** [Data donnée par le site, Navigateur web, OSINT]
**Techniques utilisées :** [OSINT, recherche sur X, Déduction à l'aide d'un type d'écriture]

**Étapes de reproduction :**

1. Regarder quelle est la question secrète pour réinitialiser le mot de passe d'Uvogin

2. Chercher sur X un compte avec le même nom d'utilisateur 

3. Déduire quelle est le compte parmis ceux ayant le même nom à l'aide de la manière dont il écrit.

4. Fouiller le compte (Profile, Posts, etc ...)

5. Chercher un nom de film parmis les données collectées.

6. Trouver Silence of the Lambs dans les commentaire sous un de ses postes

7. Enfin réinitialiser le mot de passe d'Uvogin

---

## 2. Analyse de la Vulnérabilité

* **Nom de la vulnérabilité :**  [Récupération basée sur informations publiques / Exposition OSINT]

* **Composant affecté :** [Mécanisme de récupération de mot de passe]

* **Niveau de sévérité estimé :** [Élevé +]
(Cette faille apparaît lorsque des informations personnelles sensibles (centres d’intérêt, réponses à des questions secrètes) sont exposées publiquement sur les réseaux sociaux.)

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Vol du compte d'un utilisateur, Risque d'accès non autorisé à des données sensibles, Atteinte à la crédibilité du système d'authentification]

* **Risques potentiels :** [Accès non autorisé à des données sensibles]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :** [Remplacer les questions secrètes par des liens de récupération sécurisés (e-mail, SMS, MFA), Décourager l’usage d’informations personnelles publiques comme réponses de sécurité.]

* **Bonnes pratiques de sécurité :** [Rendre obligatoire l'authentification multi-facteurs, Sensibiliser les utilisateurs aux risques OSINT liés à leurs publications publiques, Mettre en place de la surveillance et des limitations sur les tentatives de récupération]

---

## 5. Preuves / Artifacts (Optionnel)

*[![alt ByPassLogin](<img/XUvogin.png>)]*
