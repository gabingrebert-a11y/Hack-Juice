# [Retrieve Blueprint]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur Web, Devtool]
**Techniques utilisées :** [Extension Guessing, manipulation d'URL]

**Étapes de reproduction :**
1.  [Le défi se nomme Blueprint, on sait qu'en impression 3D les fichiers imprimables sont des fichiers STL, or aucun n'est présent dans la db. on cherche dans la barre de recherche un fichier 3D et on trouve ``Logo boutique OWASP Juice Shop (impression 3D).``]
2.  [Dans le F12, nous observons l'URL des images comme ``../assets/public/images/products/3d_keychain.jpg``, on en déduit donc qu'il faut trouver le nom du fichier avec l'extension .stl]
3.  [On peut télécharger l'image ``3d_keychain.jpg``, dans les méta données nous trouvons une URL ``https://imgur.com/a/GeHQP``, cette URL nous ramène sur un site avec l'image mais également vers un site internet ``https://openscad.org/index.html`` qui est un logiciel de création 3D. Sur ces deux sites, nous n'apprenons pas grand-chose, sauf une norme qui consiste à nommer les fichiers uniques par le nom de base du site web]
4.  [Nous testons donc plusieurs possibilités dans l'URL avec Hack&Juice et nous finissons par trouver ``.../assets/public/images/products/JuiceShop_Logo.stl``, après ceci un fichier .stl est téléchargé]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Broken Access Control, Data Exposure]
* **Composant affecté :** [Stockage de fichier statique du site]
* **Niveau de sévérité estimé :** [FMoyen +]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Vol de propriété intellectuelle (ici une image mais cela pourrait être des fichiers/ design non public), décredibilisation auprès du public / perte de confiance]
* **Risques potentiels :** [Possibilité de récupérer d'autres fichiers non publics et potentiellement des fichiers utilisateurs comme leurs photos de profil, et tout autre document téléversé sur le site]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Configurer le serveur web pour interdire l'accès direct aux fichiers .stl (ou autres extensions sensibles) sans authentification ou autorisation spécifique]
    * [Stocker les fichiers sources en dehors du dossier /assets qui est accessible par tous]
* **Bonnes pratiques de sécurité :**
    * [Désactiver le listing de répertoires]
    * [Changer les noms des fichiers pour éviter de deviner, le logo du site porte le même nom en .png. Cela rendra plus difficile le téléchargement]
    * [Éfface les métadonnées des images sur le site ou bien les renomme pour qu'elles soient illisibles]

---

## 5. Preuves / Artifacts (Optionnel)

*[![3D in juice shop img](<img/3Dfile.png>)]*
*[![3D Meta Data](<img/3DMetadata.png>)]*
*[![3D Website](<img//3DWebsite.png>)]*
*[![3D img internet](<img/3DWebsite2.png>)]*