# [Upload Type]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Gestionnaire de fichiers, terminal]
**Techniques utilisées :** [File Extension Masquerading (renommer)]

**Étapes de reproduction :**
1.  [On crée un fichier ``.txt`` de moins de 100 kB]
2.  [On renomme ce fichier ``file.txt.zip``]
3.  [Nous allons sur la page de plainte et nous déposons le fichier, nous envoyons la plainte]
4.  [Le fichier est lu par le site comme un fichier ``txt`` classique et nous obtenons le flag]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Insufficient File Type Validation]
* **Composant affecté :** [Module d'upload de fichiers (/api/Complaints)]
* **Niveau de sévérité estimé :** [Élevé]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Risques potentiels :** [Le serveur peut être entièrement compromis, ou au moins une partie, car un utilisateur peut transmettre des fichiers comme des `.php` grâce à cela / mise en place de malware]
* **Impact Business :** [Perte d'argent et de client potentiel/ site inaccessible / confusion des utilisateurs qui penseraient télécharger un zip au lieu d'un fichier exécutable]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Verifier les `magics numbers`, les premiers octes qui indique dans un fichier son extension pour verifier si il est bien conforme au format attendus] OU [Vérifier tous les caractères strictement du nom du fichier qu'un utilisateur va uploader, vérifier après le premier `.` Et ne pas accepter si plus de `.` sont présents]
    * [Supprimer tous les f chiers actuellement uploadés sur le site et avertir les utilisateurs, cela retirera les faux fichiers potentiellement dangereux]
* **Bonnes pratiques de sécurité :**
    * [Vérifier que ces problèmes ne soient pas présents autre part sur le site]

---

## 5. Preuves / Artifacts (Optionnel)

*[![Upload Size](<img/sizeUpload.png>)]*