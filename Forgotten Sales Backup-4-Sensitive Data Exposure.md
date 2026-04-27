# [ Forgotten Sales Backup ]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [None]
**Techniques utilisées :** [Injection de Null Byte, forced Browsing]

**Étapes de reproduction :**
1.  [*Découverte du répertoire* -> nous nous sommes rendus dans le dossier /ftp, pour avoir accès à ce fichier nous avons été regarder le fichier Robots.txt qui nous montre le /ftp, également avec le ffuf nous pouvons le trouver ou même encore dans le fichier main.js]
2.  [*Identification de la faille de chemin* -> nous avons essayer d'accéder au fichier qui nous semblait contenir des donnees de vente ``coupons_2013.md.bak`` en utilisant l'injection de Null Byte. Le fichier recherché est coupons_2013.md.bak et nous forçons le serveur à l'interpréter comme la fin du chemin d'accès.]
3.  [*Construction de l'Exploit (Injection de Null Byte)* -> Le serveur gère la requête ``.../ftp/coupons_2013.md.bak%2500.md`` va récupérer notre URL et passer en travers de notre fichier et nous permettre directement de récupérer le fichier ``coupons_2013.md.bak`` en signalant la fin de la chaîne de caractères avec ``%2500`` et faire abstraction du .md ce qui nous permet de le lire]
4.  [*Confirmation de la réussite* -> La lecture du fichier ``coupons_2013.md.bak`` et nous donne accès au package de l'application (voir dossier Fichier -> coupons_2013)]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Injection de Null Byte (Null Byte Injection)]
* **Composant affecté :** [Système de gestion des fichiers et chemins]
* **Niveau de sévérité estimé :** [Élevé]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :**[Perte de confiance, utilisations de coupons obsolètes donc perte d'argent due aux réductions]
* **Risques potentiels :** [Potentiel fuite de stratégie, fuite d'URL interne, également potentiel attaque Null Byte sur tout le système / fichier]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Evaluation stricte de la chaîne de caractères, s'assurer que l'attaque Null Byte soit inefficace et que la gestion de fichiers vérifie le nom complet]
    * [Déplacement de fichiers, migrer les fichiers dans un répertoire non public]
    * [Suppression automatique après X temps]
* **Bonnes pratiques de sécurité :**
    * [Possibilité de chiffrer le fichier ou bien de ne pas le stocker si non nécessaire]

---

## 5. Preuves / Artifacts

*[![alt text](<img/coupon.png>)]*