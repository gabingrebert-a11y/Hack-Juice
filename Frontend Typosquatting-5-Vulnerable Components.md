# [Frontend Typosquatting]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur Web, Recherche NPM]
**Techniques utilisées :** [Software Composition Analysis (SCA), OSINT, Comparaison de paquets]

**Étapes de reproduction :**
1.  [Accès au fichier ``3rdpartylicenses.txt``, fichier public généré par Angular, contenant les licences publiques des bibliothèques tierces utilisées par l'application]
2.  [Lecture de tout le fichier à la recherche d'une écriture suspecte]
3.  [Aucune ne saute aux yeux, nous recherchons donc une par une les librairies sur internet, nous arrivons sur ``ngy-cookie``, sur internet une librairie plus populaire se nomme ``ngx-cookie`` et de plus ``ngy-cookie`` est faite par `bkimminich`]
4.  [Nous le signalons donc au site et nous recevons peu après le flag du défi]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.* 

* **Nom de la vulnérabilité :** [Typosquatting]
* **Composant affecté :** [Frontend (Angular) / Gestionnaire de dépendances (package.json)]
* **Niveau de sévérité estimé :** [Élevé voir Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Risques potentiels :** [Vol de session (le package sert à gérer les cookies donc toute session peut être compromise), keylogger ou autres scripts malveillants peuvent être installés depuis ce package]
* **Impact Business :** [Perte de revenu majeur due au vol de sessions, perte potentielle du site et de nombreux clients, fuite de données sur les sessions du site, ...] 

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Supprimmer instantanément le package ``ngy-cookie``]
    * [Remplacer le package ``ngy-cookie`` par celui original ``ngx-cookie``]
    * [Forcer la déconnexion de tous les utilisateurs sur le site, cela forcera les cookies à être régénérés avec le nouveau package qui leur sera sûr]
* **Bonnes pratiques de sécurité :**
    * [Toujours verifier l'origine des installations provenant d'internet et leurs sources]
    * [Vérifier la sévérité de tous les autres packages présents sur le site pour ne pas avoir d'autres cas similaires]

---

## 5. Preuves / Artifacts (Optionnel)

*[![ngy package](<img/ngy.png>)]*
*[![ngx package](<img/ngx.png>)]*
*[![3rdpartylicenses.txt ](<img/3rdpartylicense.png>)]*