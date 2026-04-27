# [Poison Null Byte]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur Web, Encodage d'URL]
**Techniques utilisées :** [Poison Null Byte Injection (Double URL Encoding)]

**Étapes de reproduction :**
1.  [Acces du répertoire /ftp contenant divers fichiers, identifications du répertoire par plusieurs moyens comme citée dans d'autres rapports, par le fichier Robots.txt, un FUZZ ou encore l'analyse du fichier main.js]
2.  [Pour télécharger un fichier et pouvoir le visionner, il nous faut effectuer une injection Null Byte, on va rajouter à la fin de l'URL ``%2500.md``]
3.  [Une fois l'URL modifiée, le fichier se télécharge automatiquement et le flag est donné car le serveur va vérifier que notre injection se finit par une extension valide, ici (.md)]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Poison Null Byte Injection]
* **Composant affecté :** [Module de téléchargement de fichiers]
* **Niveau de sévérité estimé :** [Élevé voir Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Perte de confiance, vol de fichiers potentiellement confidentiels, Divulgation d'informations sensibles (Confidentiel) et fuite de propriété intellectuelle]
* **Risques potentiels :** [Fuite de tout fichier présent dans le dossier public ``/ftp``, téléchargement de fichier et également possibilité d'upload des fichiers]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Evaluation stricte de la chaîne de caractères, s'assurer que l'attaque Null Byte soit inefficace et que la gestion de fichiers vérifie le nom complet]
    * [Mettre à jour les dernières versions du Frontend pour limiter les failles dues au manque d'update]
* **Bonnes pratiques de sécurité :**
    * [Ne pas laisser de fichier potentiellement dangereux/confidentiel dans la racine publique du site qui est cible par tous]

---

## 5. Preuves / Artifacts (Optionnel)

*[![Poison Null Byte](<img/PisonNummByte.png>)]*