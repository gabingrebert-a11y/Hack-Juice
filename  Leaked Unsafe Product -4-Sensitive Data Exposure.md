# [Leaked Unsafe Product]

## 1. Méthodologie
*Description étape par étape de l'attaque.*

**Outils utilisés :** [navigateur web]
**Techniques utilisées :** [OSINT, injection SQL]

**Étapes de reproduction :**
1.  [**injection d'un payload SQL* dans l'API de recherche pour afficher les produits, le payload est une injection permettant de récupérer un accès visuel à la base de données en faisant ``qwert')) UNION SELECT id,name,description,deletedAt,5,6,7,8,9 FROM Products -- -``. Le payload est injecte dans l'url ``https://ctf.juice.cyber.epitest.eu/rest/products/search?q=``]
2.  [**Identification* d'un produit retirer de la vente ``Ripley's Fruit Paste``]
3.  [**Recherche OSINT* : Recherche du nom du produit et de ses références sur Internet. On découvre donc un article sur ``[listverse.com ("Top 20 fruits you probably don't know")](https://listverse.com/2011/07/08/top-20-fruits-you-probably-dont-know/)``]
4.  [**Extraction des données sensibles* : Analyse des commentaires sur le ite trouve, dans les commentaire on trouve un lien pastbin, dessus on y trouve la liste des ingredients et informations sur leur dangereusite. On trouve ``Hueteroneel`` et ``Eurogium Edule``]
5. [*On envoie donc dans le feedback le nom des deux ingrédients]

---

## 2. Analyse de la Vulnérabilité
*Détails techniques sur la faille exploitée.*

* **Nom de la vulnérabilité :** [Injection SQL et Sensitive Data Exposure]
* **Composant affecté :** [Endpoint (API) ainsi que la Base de données]
* **Niveau de sévérité estimé :** [Élevé]

---

## 3. Risques et Impact
*Pourquoi cette faille est-elle dangereuse pour le business ?*

* **Impact Business :** [Réputation diminue (perte de confiance), vol de données personnelles possible]
* **Risques potentiels :** [L'injection SQL utilisée pour trouver le produit permettrait potentiellement de dumper toute la base de données (clients, mots de passe, et bien d'autres).]

--- 

## 4. Actions et Remédiations
*Comment corriger et prévenir cette faille.*

* **Correctifs suggérés :**
    * [Sécurise absolument les requêtes paramètres dans le backend pour empêcher l'injection SQL dans le paramètre de recherche q]
    * [Ne pas retourner les produits avec un DeleteAt, sauf si voulu mais cette fois avec une autorisation de contrôle]
* **Bonnes pratiques de sécurité :**
    * [MSurveillance de l'empreinte numérique (OSINT) pour s'assurer que des employés ne divulguent pas d'informations sensibles (ingrédients secrets) sur des forums publics ou Pastebin.]

---

## 5. Preuves / Artifacts

*[![Leake Product DB](<img/DangerouProductLeak.png>)]*
*[![Page 20 Fruits](<img/PastbinFrut.png>)]*
*[![Past Bin](<img/ImgPastbinFruits.png>)]*