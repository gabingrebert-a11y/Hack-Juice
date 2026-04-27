# [Leaked Access Logs]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Moteur de recherche, StackOverflow, Pastebin]
**Techniques utilisées :** [OSINT, analyse de log]

**Étapes de reproduction :**
1.  [Recherche d'informations sur les développeurs de l'application ou sur des problèmes techniques liés au site. Après recherche sur internet avec les noms du flag, aucun résultat. On essaye donc avec son nom prénom et on trouve un utilisateur ``bkimminich``. Sur StackOverflow, on ouvre un post concernant la configuration des logs (Expressjs/morgan) -> ``https://stackoverflow.com/questions/57061271/less-verbose-access-logs-using-expressjs-morgan``]
2.  [Le post StackOverflow contient un lien vers un Pastebin montrant un exemple de logs "trop verbeux". Lien Pastebin : ``https://pastebin.com/4U1V1UjU``]
3.  [Lecture du fichier de logs pour trouver des anomalies. Repérage d'une requête GET sur l'endpoint /rest/user/change-password]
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