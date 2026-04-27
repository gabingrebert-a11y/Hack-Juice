# [Vulnerable Library]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur Web, Éditeur de texte, Moteur de recherche]
**Techniques utilisées :** [Poison Null Byte, Software Composition Analysis]

**Étapes de reproduction :**
1.  [Exfiltration de fichier : Récupération du fichier package.json.bak via la vulnérabilité "Poison Null Byte" (exploitée via ``/ftp/packages-lock.json.bak%2500.md`` (voir /Fichier/packages_lock), pour plus d'informations se référer à la faille expliquée dans le fichier ``Poison Null Byte-4-Improper Input Validation``)]
2.  [Une fois le fichier téléchargé, nous cherchons dans les librairies de notre fichier, l'objectif est de repérer une librairie potentiellement malveillante]
3.  [Nous trouvons une librairie ``sanitize-html``, après plusieurs investigations et recherches internet, nous trouvons la librairie sur internet mais son nom est différent, il ne comprend pas le ``-html``]
4.  [Nous prenons donc son nom ainsi que sa version (1.4.2), et nous faisons dans l'onglet feedback un retour avec ses informations]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Library exploitation]
* **Composant affecté :** [Librairie du site web, protection XSS (car la librairie sert normalement à s'en protéger)]
* **Niveau de sévérité estimé :** [Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Vol de données, vol de session, perte de confiance ; majeur, possibilité de destruction du site et de la reconfigurer due au XSS]
* **Risques potentiels :** [Cross-Site Scripting (XSS) du code malveillant peut être injecté]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Installer la bonne et dernière version de la librairie ``sanitize``]
    * [Vérifier l'origine et la validité de toutes les librairies installées sur le Backend et Frontend]
    * [Vérifier si des injections n'ont pas déjà été effectuées]
* **Bonnes pratiques de sécurité :**
    * [Vigilence sur les librairies utilisées]
    * [Utilisation d'outil comme ``npm audit`` permettant de vérifier si un package/librairie n'a pas de vulnérabilité]

---

## 5. Preuves / Artifacts (Optionnel)

*[![ftp packagelock](<img/packagejson_lock.png>)]*
*[![ftp librairie vulnerable](<img/Packge_json.png)]*