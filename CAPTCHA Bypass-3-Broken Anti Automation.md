# [CAPTCHA Bypass]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Burp Suite/Inspecteur requête réseau]
**Techniques utilisées :** [Replay Attack (Attaque par rejeu),]

**Étapes de reproduction :**
1.  [Accès au formulaire ``(Customer feedback)``, on écrit un commentaire et on résout le CAPTCHA manuellement, puis on envoie ``(Submit)``]
2.  [On intercepte la requête valide à l'aide de BrupSuite ou de l'inspecteur réseau]
3.  [Nous analysons la requête, elle contient le message, le résultat du Captcha, ... ]
4.  [Nous envoyons un grand nombre de fois cette même requête en un court laps de temps, le serveur n'imprimant pas le Captcha nous ignorons le système de feedback et nous obtenons le flag]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Broken Anti-Automation, Insufficient CAPTCHA Validation, Bypass]
* **Composant affecté :** [Endpoint de Feedback (POST /api/Feedbacks)]
* **Niveau de sévérité estimé :** [Moyen]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Risques potentiels :** [Spam et Pollution de données -> le site peut recevoir de nombreuses requetes simultanes/une attque Dos est egalement possible menacent possiblement la base de donnees/ egalement si le captcha est utilise autre part sur le site comme pour le login des brutes force sont possibles]
* **Impact Business :** [latence sur le site côté client, donc perte de revenus et de clientèle, voire fermeture temporaire du site (car inaccessible)]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Invalidité du captcha après utilisation, de ce fait le spam sur le réseau devient impossible car la requête ne devient plus valide après une utilisation]
    * [Mettre en place une limite de requêtes simultanées possible par adresse IP, cela permet de ne pas avoir submergé le serveur (couche supplémentaire en plus du captcha)]
* **Bonnes pratiques de sécurité :**
    * [Vérifier si les autres Captcha n'ont pas le même problème]
    * [Retirer la réponse au calcul du Captcha dans les requêtes, actuellement la réponse est donnée avant la complétion du Captcha]

---

## 5. Preuves / Artifacts (Optionnel)

*[![Captcha Bypass img all](<img//CaptchaBypass.png>)]*
