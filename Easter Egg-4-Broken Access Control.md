# [Easter Egg]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [navigateur web, manipulation d'URL]
**Techniques utilisées :** [Poison Null Byte Injection (Bypass de filtre de fichier)]

**Étapes de reproduction :**
1.  [Identification du répertoire /ftp contenant divers fichiers, identifications par plusieurs moyens comme citée dans d'autres rapports, par le fichier Robots.txt, un FUZZ ou encore l'analyse du fichier main.js]
2.  [Tentative de téléchargement du fichier eastere.gg. L'accès est refusé car l'application n'autorise que le téléchargement de fichiers avec extensions spécifiques (.md ou .pdf)]
3.  [Tentative de modification de le RUl avec une attaque Null Byte ``%00``, échec dû à la sécurité, nous avons donc basculé sur un ``Null Byte`` encodé (%2500) suivi d'une extension valide (.md) pour tromper le filtre de sécurité. En resume nous avons fait ``https://ctf.juice.cyber.epitest.eu/ftp/eastere.gg%2500.md`` *(contenu dans le dossier Fichier -> Easter_gg)*]
4.  [Le serveur valide l'extension .md (située après le Null Byte), mais le système de fichiers s'arrête au Null Byte et nous fait téléchargé le fichier eastere.gg]

--- 

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Poison Null Byte Injection]
* **Composant affecté :** [Gestionnaire de téléchargement de fichiers du ftp]
* **Niveau de sévérité estimé :** [Élevé]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Fuite d'informations (fichiers de sauvegardes/informations sensibles laissées ici/, perte de confiance / réputation), publication potentielle de code source]
* **Risques potentiels :** [Contournement des filtres d'upload, possibilité de faire passer un fichier malveillant pour un fichier légitime, et inversement d'accéder à des fichiers non accessibles qui sont exécutés par le serveur]  

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Validation stricte des caractères, ne pas juste regarder la chaîne de caractères elle-même pour éviter l'injection Null Byte]
    * [Utilisation de gestion de manipulation plus modernes non sensibles au Null Byte, comme dans les dernières versions de node.js, donc mettre à jour les versions du serveur Backend et FFrontend]
* **Bonnes pratiques de sécurité :**
    * [Stocker les informations sensible en dehors de la racine WEB (Ftp)]
    * [Potentiel chiffrement de certains fichiers si trop sensibles]

---

## 5. Preuves / Artifacts (Optionnel)

*[![Easter_GG](<img/Easter_gg.png>)]*