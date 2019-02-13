## Cas d'utilisation

![usecase](https://user-images.githubusercontent.com/38936332/52520233-b5829b80-2c67-11e9-9490-da803919794a.jpeg)

## Description des cas d'utilisation

**Use case :** S’inscrire<br/>
**Level :** Subfonction<br/>
**Primary actors :** chercheur<br/>
**Intention in context :** L’intention de l’utilisateur est de s’inscrire pour avoir un compte sur lequel il travaillera après.<br/>
**Pré-condition:** Un utilisateur déjà inscrit ne peut pas se réinscrire une deuxième fois.<br/>
**Post-condition:** l'utilisateur créer un compte avec succès.
**Main success senario :**<br/>
     1. L’utilisateur remplit les champs (Nom, Prénom, Mail, Mot de passe, Profession) en respectant les contraintes( Login non utilisé, le mot de passe doit contenir au moins 6 caractères; des chiffres et des lettres, l'adresse mail doit être valable)<br/>
     2. Le système attribue un compte à l'utilisateur.<br/>
**Extention:**<br/>
     1a. L’utilisateur quitte la page d’inscription<br/>
     1b. L’utilisateur annule son inscription<br/>
     1c. L’utilisateur rentre des informations invalide<br/>
     2a. Le système refuse d’attribuer un compte <br/>


**Use case:** Se connecter<br/>
**Level:** Subfonction<br/>
****Primary actors :**** Chercheur<br/>
**Intention in context:** L’intention de chercheur est d’accéder à son compte afin de pouvoir importer ou exporter des corpus et corriger ou valider voire supprimer des lignes. <br/>
**Pré-condition:** L’utilisateur doit être inscrit<br/>
**Post-condition:** L'utilisateur se connecte à son espace personnel.<br/>
**Main success senario:**<br/>
     1. L’utilisateur rentre ses identifiants de connexion: Mail et Mot de passe.<br/>
     2. Le système valide les identifiants<br/>
**Extention:**<br/>
     1a. L’utilisateur ne se souvient plus de ses identifiants<br/>
	1a.1. L’utilisateur oublie son mot de passe<br/>
	1a.2. L’utilisateur oublie son mail<br/>
     2a. Le système rejette la connexion<br/>



**Use case:** Importer<br/>
**Level:** Summary<br/>
**Primary actors:** Chercheur<br/>
**Intention in context:** L’intention  de l’utilisateur est d’importer un corpus pour le corriger et le valider  <br/>
**Pre-condition:** L’utilisateur doit être connecté<br/>
**Post-condition:** Le corpus est importé sur l'interface de validation.<br/>
**Main success senario:** <br/>
     1. L’utilisateur importe avec succès le corpus.<br/>
     2. Le système affiche le corpus.      
**Extention:** <br/>
     1a. Le format du corpus n’est pas supporté par le système<br/>
     2a. Le système n’affiche pas le corpus <br/>




**Use case:**  Exporter corpus<br/>
**Level:** Summary<br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est d’exporter le corpus modifié au format CSV (Comma-Separated values) sur son disque dur.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus<br/>
**Post-condition:** Le corpus est exporté sur le disque dur.<br/>
**Main success senario:** <br/>
     1. L’utilisateur réussi à exporter le corpus sur son disque dur.<br/>
**Extention:**<br/>
     1a. Manque d’espace sur le disque dur.<br/>
     1b. Le fichier CSV n'est pas exporté.<br/>




**Use case:** Valider ligne<br/>
**Level:** User goal<br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est de valider la ligne une fois qu’il est sûr de sa correction.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus<br/>
**Post-condition:** <br/>
**Main success senario :**<br/>
     1. L'utilisateur clique sur le checkbox "validate".<br/>
     2. Le système affiche le signe de validation devant la ligne.<br/>
     


**Use case:** Corriger ligne<br/>
**Level:** Subfonction<br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est de corrigé la ligne en corrigeant les mots s’ils ne sont pas écrits correctement en maya yucatèque ou en espagnol.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus et cliquer sur le checkbox "ToCorrect".<br/>
**Post-condition:** Ligne mis à jour sur le corpus.<br/>
**Main success senario:** <br/>
     1. L’utilisateur détecte l’erreur.<br/>
     2. Un champs texte s'affiche pour offrir à l'utilisateur la possibilité d’écrire la correction de la ligne.<br/>
     3. L’utilisateur corrige l’erreur<br/>
**Extention:**<br/>
     1a. L’utilisateur ne détecte pas l‘erreur<br/>


**Use case:** Ajouter<br/> 
**Level:** Subfonction <br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est d’ajouter une nouvelle ligne dans le  corpus.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus<br/>
**Post-condition:** corpus mis à jour avec la nouvelle ligne.<br/>
**Main success senario:**<br/>
     1. L'utilisateur clique sur le checkbox "Add".
     2. Un champs texte s'affiche pour offrir à l'utilisateur la possibilité d’écrire la nouvelle ligne.<br/>
     3. L’utilisateur ajoute sa nouvelle ligne avec succès.<br/>
**Extention:** <br/>
     3a. L'utilisateur annule l'ajout de la ligne en cliquant sur le checkbox "Delete" pour supprimer le champs texte ajouté.<br/>
     3b. Aucune ligne ajoutée.<br/>




**Use case:** Supprimer <br/>
**Level:** Subfonction <br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est de supprimer une ligne fausse du corpus ou une ligne qui ne correspond pas à la bonne traduction.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus<br/>
**Main success senario:**<br/>
     1. L'utilisateur clique sur le checkbox "Delete". <br/>
     2. Le système affiche une fenêtre pop-up qui demander la confirmation de l'utilisateur pour supprimer la ligne.<br/>
     3. L'utilisateur clique sur "Yes" cour confirmer la suppression.<br/>
     4. ligne supprimée avec succès. <br/>
**Extention:**<br/>
     3a. L'utilisateur clique sur "No" cour annuler la suppression.<br/>
     4a. Ligne conservée dans le corpus. <br/>




**Use case:** Sauvegarder<br/> 
**Level:** subfonction<br/>
**Primary actor:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est de sauvegarder le corpus importé ligne par ligne dans la base de données. <br/>
**Pre-condition:** L’utilisateur doit être connecté, avoir réussi à importer un corpus et valider toutes les lignes du corpus <br/>
**Main success senario:**<br/>
     1. L'utilisateur clique sur le bouton"Save". <br/>
     2. Le système vérifie la non existence des lignes du corpus dans la base de données.<br/>
     3. Le système confirme la sauvegarde en affichant un message de confirmation.<br/>
**Extention:**<br/>
     2a. Certaines lignes du corpus existent déjà dans la base de données.<br/>
     3a. Le système refuse la sauvegarde de ce corpus et demande des modifications (suppression des lignes déjà existantes dans la bdd).<br/>

