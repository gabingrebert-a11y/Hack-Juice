# [Admin Registration]
    
## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [Burp Suite / inspecteur réseau]
**Techniques utilisées :** [API Parameter Tampering (modifiction de requête)]

**Étapes de reproduction :**
1.  [Accès à la page d'inscription ``/register`` et remplissage du formulaire avec des données valides (email et mot de passe).]
2.  [Interception de la requête HTTP POST envoyée au serveur lors du clic sur le bouton "Register" (avant qu'elle n'atteigne le backend)]
3.  [Nous modifions donc le corps de la requête (JSON), ajout manuel du paramètre``"role": "admin"`` à la liste des données envoyées
    Payload originale : {"email":"test@test.com","password":"..."}
    Payload modifiée : {"email":"test@test.com","password":"...","role":"admin"}]
4.  [Nous renvoiyons la requete au site web]
5.  [Pour valider le flag, il suffit de se connecter au compte que nous venons de créer, il sera alors administrateur sur le site]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Mass Assignment (Improper Input Validation)]
* **Composant affecté :** [Endpoint API de création d'utilisateur (POST /api/Users)]
* **Niveau de sévérité estimé :** [Critique]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Perte potentielle de tout le site internet ainsi que ses données (utilisateurs et autres), perte de confiance et de revenus    potentiellement irréversible]
* **Risques potentiels :** [Persistance dans le système (création de backdoors), Sabotage complet de la boutique et des data, et plus généralement une prise de contrôle totale (Account Takeover) sur tout le site]

---

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Instaure un `DTO (Data Transfer Objects)`, pour ne permettre que certains champs et ne pas avoir des champs ajoutés par un pirate comme ``role``, se renseigner pour également instaurer un `ORM (Object-Relational Mapping)` peut être une sécurité supplémentaire appréciable]
    * [Inspecter entierement la Base de donees pour verifier lamcertification de tout les compte administrateur du site, et supprmer les compte malveillant]
* **Bonnes pratiques de sécurité :**
    * [Forcer le rôle ``customer`` lors de la création de compte, le compte administrateur serait attribué extérieurement au site et permettrait de rajouter une couche de sécurité]
    * [Système de Super Admin extérieur à la base de données interne du site web, permettant de gérer les actions les plus sensibles, tout en sachant qu'un seul super Admin peut exister]

---

## 5. Preuves / Artifacts (Optionnel)

*[![Demo requete role admin](<img/Demo_Role_Admin.png>)]*
*[![Preuve Admin role co](<img/PreuveAdminRole.png>)]*