# [Legacy Typosquatting ]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur Web, Éditeur de texte, Moteur de recherche]
**Techniques utilisées :** [Poison Null Byte, Software Composition Analysis]

**Étapes de reproduction :**
1.  [Exfiltration de fichier : Récupération du fichier package.json.bak via la vulnérabilité "Poison Null Byte" (exploitée via ``/ftp/package.json.bak%2500.md``, pour plus d'informations se référer à la faille expliquée dans le fichier ``Poison Null Byte-4-Improper Input Validation``)]
2.  [Analyse des dépendances : Lecture du code source pour lister les librairies utilisées par l'application, on cherche une librairie suspecte]
3.  [Nous trouvons ``epilogue-js``, sur internet nous voyons que la librairie ne porte pas le même nom, donc elle est potentiellement dangereuse]
4.  [On fait une réclamation sur le site Hack&Juice avec le nom de la librairie malveillante, et nous obtenons le flag]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Typosquatting]
* **Composant affecté :** [Gestionnaire de paquets (package.json) et dépendances backend.]
* **Niveau de sévérité estimé :** [Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Possibilité de perdre toutes les données, tout document ou projet, perte de confiance totale et perte financière lourde]
* **Risques potentiels :** [Compromission totale de l'infrastructure si le script preinstall du paquet malveillant s'exécute avec des droits élevés]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Nettoyer les librairies en retirant la librairie malveillante]
    * [Vérifier l'origine et la validité de toutes les librairies installées sur le Backend et Frontend]
* **Bonnes pratiques de sécurité :**
    * [Vigilence sur les librairies utilisées]
    * [Potentiellement retirer des librairies obsolètes ou inutiles et mettre à jour les descente]

---

## 5. Preuves / Artifacts (Optionnel)

*[![package json](<img/Packge_json.png>)]*