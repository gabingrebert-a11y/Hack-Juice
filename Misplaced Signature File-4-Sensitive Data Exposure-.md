# [Misplaced Signature File]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [navigateur web, manipulation d'URL]
**Techniques utilisées :** [Poison Null Byte Injection (Bypass de filtre de fichier)]

**Étapes de reproduction :**
1.  [Identification du répertoire /ftp contenant divers fichiers, identifications par plusieurs moyens comme citée dans d'autres rapports, par le fichier Robots.txt, un FUZZ ou encore l'analyse du fichier main.js]
2.  [Nous reprenons le fichier voulu ``suspicious_errors.yml``, le téléchargement direct est bloqué car l'extension .yml n'est pas autorisée par le serveur (seuls .md et .pdf sont permis), (voir Fichier ``suspicious_errors`` pour le contenu)]
3.  [Injection d'un Null Byte encodé (%2500) suivi d'une extension autorisée (.md) pour contourner la restriction comme citée dans d'autres rapports (Easter egg .md), nous avons donc ``Injection d'un Null Byte encodé (%2500) suivi d'une extension autorisée (.md) pour contourner la restriction``]
4.  [Le serveur valide l'extension .md, mais le système de fichiers lit suspicious_errors.yml, révélant le contenu du fichier]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Poison Null Byte Injection]
* **Composant affecté :** [Gestionnaire de fichiers du ftp]
* **Niveau de sévérité estimé :** [Moyen]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Perte potentielle de confiance mais aucun risque réel dans le business, mais risque potentiel (voir ligne d'après)]
* **Risques potentiels :** [En connaissant les messages d'erreur exacts qui déclenchent une alerte (ex : "Infinite loop detected"), un attaquant peut adapter ses attaques pour éviter de déclencher ces erreurs et rester invisible. L'attaquant sait maintenant ce que le serveur  surveille en priorité]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Validation stricte des caractères, ne pas juste regarder la chaîne de caractères elle-même pour éviter l'injection Null Byte]
    * [Vérifier l'extension réelle du fichier sur le disque et non l'extension fournie dans l'URL]
* **Bonnes pratiques de sécurité :**
    * [Stocker les informations sensibles en dehors de la racine WEB (Ftp) dans un endroit inaccessible par l'attaquant]
    * [Potentiel chiffrement de certains fichiers si trop sensibles]

---

## 5. Preuves / Artifacts (Optionnel)

*[![suspitious error](<img/SUspitiousError.png>)]*