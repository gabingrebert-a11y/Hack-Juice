# [Nom du Challenge]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [ex: Burp Suite, SQLmap, F12 DevTools, Script Python...]
**Techniques utilisées :** [ex: OSINT, Injection SQL, Brute Force, Enumeration...]

**Étapes de reproduction :**
1.  [Décrire la première étape : reconnaissance, scan ou point d'entrée]
2.  [Décrire l'action malveillante ou la manipulation effectuée]
3.  [Décrire comment le payload a été injecté ou la configuration exploitée]
4.  [Confirmation de la réussite : obtention du flag, accès admin, etc.]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [ex: Cross-Site Scripting (XSS), Injection SQL, IDOR, CWE-502...]
* **Composant affecté :** [ex: Formulaire de login, Base de données, Système de notation, Panier...]
* **Niveau de sévérité estimé :** [Faible / Moyen / Élevé / Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [ex: Vol de données clients, perte de réputation, perte financière, prise de contrôle totale du serveur...]
* **Risques potentiels :** [Décrire ce qu'un attaquant pourrait faire d'autre avec cette faille]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [ex: Mettre en place des Prepared Statements pour le SQL]
    * [ex: Sanitizer les entrées utilisateurs]
* **Bonnes pratiques de sécurité :**
    * [ex: Principe de moindre privilège]
    * [ex: Validation stricte des types de données]

---

## 5. Preuves / Artifacts (Optionnel)

*[![alt text](<img/Forgotten_dev_Backup.png>)]*


{
  "email": "test@juice-sh.op",
  "password": "qwerty123",
  "passwordRepeat": "qwerty123",
  "securityQuestion": {
    "id": 1,
    "answer": "test"
  },
  "role": "admin"
}