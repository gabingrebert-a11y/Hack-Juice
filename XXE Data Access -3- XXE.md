# [XXE Data Access]
## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Burp Suite (Repeater), VSCode.]
**Techniques utilisées :** [XML External Entity (XXE) Injection, LFI (Local File Inclusion).]

**Étapes de reproduction :**
1. [Se rendre sur la page de réclamation (Complaint) de l'application.]
2. [Créer un fichier XML incluant une déclaration de type de document (DTD) qui définit une entité système pointant vers un fichier sensible du serveur (par exemple : /etc/passwd).]
3. [Charger ou envoyer ce fichier XML via le formulaire de réclamation.]

4. [Le parseur XML du serveur traite l'entité &xxe;, récupère le contenu du fichier système et l'affiche dans la réponse, confirmant l'accès aux données.]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Injection d'entités externes XML (XXE).]
* **Composant affecté :** [Analyseur XML du service de traitement des réclamations.]
* **Niveau de sévérité estimé :** [Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Fuite massive d'informations confidentielles. Un attaquant peut lire des fichiers système, des codes sources ou des configurations contenant des identifiants.]
* **Risques potentiels :** [Exfiltration de données : Accès aux fichiers /etc/shadow ou aux fichiers de configuration cloud (ex: métadonnées AWS), SSRF : Utilisation du serveur comme rebond pour attaquer d'autres machines sur le réseau interne.]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
        * Configurer l'analyseur XML pour désactiver totalement la résolution des entités externes et des DTD (Document Type Definitions).
* **Bonnes pratiques de sécurité :**
        * Privilégier des formats d'échange de données plus simples et moins risqués comme JSON.
        * Appliquer le principe du moindre privilège au compte utilisateur qui exécute le serveur web pour limiter l'accès aux fichiers système.

---

## 5. Preuves / Artifacts (Optionnel)

*[![ftp packagelock](<img/FindPasswdXXE.png>)]*