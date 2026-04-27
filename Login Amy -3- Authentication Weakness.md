# [Login Amy]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur web, Site d’analyse de mots de passe (GRC, https://www.grc.com/haystack.htm?id), Logiciel de brute force]
**Techniques utilisées :** [OSINT, Brute Force logique (pattern-based)]

**Étapes de reproduction :**
1. Identification du compte cible (Amy) via le contexte du challenge.

2. Recherche d’un exemple de mot de passe sur le site https://www.grc.com/haystack.htm?id.

3. Déduction d’un schéma de mot de passe basé sur une structure trouvée (D0g.....................).

4. Validation de l’accès après découverte d’une combinaison valide.

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Authentification faible / Brute Force facilité]
* **Composant affecté :** [Système de login utilisateur]
* **Niveau de sévérité estimé :**  [Élevé]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Compromission de comptes utilisateurs, Accès non autorisé à des données sensibles, Dégradation de la confiance et de l’image de marque]

* **Risques potentiels :** [Possibilité d’attaques à grande échelle, Réutilisation des accès compromis sur d’autres services]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :** [Imposer des mots de passe longs et complexes, Bloquer ou ralentir les tentatives multiples de connexion]

* **Bonnes pratiques de sécurité :** [Mise en place d’une politique de mot de passe robuste, Activation d’un mécanisme de verrouillage de compte, Obligation de l'utilisation de l’authentification multi-facteurs]

---

## 5. Preuves / Artifacts (Optionnel)

*[![package json](<img/TypeDeMdp.png>)]*
*[![package json](<img/AccAmy.png>)]*