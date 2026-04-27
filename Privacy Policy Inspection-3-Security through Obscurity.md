# [Privacy Policy Inspection]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Navigateur Web, Inspection visuelle (code source)]
**Techniques utilisées :** [Reconnaissance, Navigation forcée (Forced Browsing), analyse code]

**Étapes de reproduction :**
1.  [Nous nous rendons sur la page de politique de confidentialité ``(Account -> Privacy & Security -> Privacy Policy)``]
2.  [Une fois dessus, nous remarquons des ones où le texte est en ``hot``, on cherche donc dans le code de la page toutes les zones en ``hot``]
3.  [Nous prenons toutes les zones ``hot`` et nous obtenons cette phrase ``wemayalsoinstructyoutorefuseallreasonablynecessaryresponsibility``]
4.  [Après plusieurs essais, nous mettons cette phrase dans l'URL de la page et nous obtenons instantanément le flag ``https://ctf.juice.cyber.epitest.eu/wemayalsoinstructyoutorefuseallreasonablynecessaryresponsibility``]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Security through Obscurity (Sécurité par l'obscurité) / Information Disclosure]
* **Composant affecté :** [Frontend (Page de Politique de Confidentialité)]
* **Niveau de sévérité estimé :** [Faible]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Potentielle faux sentiment de sécurité avec une URL cache, sentiment de tromperie léger]
* **Risques potentiels :** [Aucun risque avéré sauf si les développeurs cachent des environnements de test ou autres routes plus critiques de cette manière]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Ne rien cacher côté client, retirer les éléments ``hot`` du HTML]
    * [Contrôle d'accès strict, ne pas autoriser un client sans rôle spécial à accéder à cette URL cache]
* **Bonnes pratiques de sécurité :**
    * [ne pas cacher des url trouvable depuis le code]

---

## 5. Preuves / Artifacts (Optionnel)

*[![Privacy Policy avec Hot effet](<img/PrivacyPolicyHot.png>)]*