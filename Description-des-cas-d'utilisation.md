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
**Main success senario:**<br/>
     1. L’utilisateur rentre ses identifiants de connexion<br/>
     2. Le système valide les identifiants<br/>
**Extention:**<br/>
     1a. L’utilisateur ne se souvient plus de ses identifiants<br/>
	1a.1. L’utilisateur oublie son mot de passe<br/>
	1a.2. L’utilisateur oublie son login<br/>
     2a. Le système rejette la connexion<br/>



**Use case:** Importer<br/>
**Level:** Summary<br/>
**Primary actors:** Chercheur<br/>
**Intention in context:** L’intention  de l’utilisateur est d’importer un corpus pour le corriger et le valider  <br/>
**Pre-condition:** L’utilisateur doit être connecté<br/>
**Main success senario:** <br/>
     1. L’utilisateur importe avec succès le corpus<br/>
     2. Le système affiche le corpus <br/>       
**Extention:**<br/>
     1.a. Le format du corpus n’est pas supporté par le système<br/>
     2.a. Le système n’affiche pas le corpus <br/>




**Use case:**  Exporter corpus<br/>
**Level:** Summary<br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est d’exporter le corpus modifié<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus<br/>
**Main success senario:** <br/>
     1. existence d’un corpus à exporter <br/>
     2. L’utilisateur réussi à exporter le corpus sur son disque dur.<br/>
**Extention:**<br/>
     1a. Absence d’un corpus<br/>
     2a. Connexion échouée <br/>
     2b. Manque d’espace sur le disque dur  <br/>




**Use case:** Valider ligne<br/>
**Level:** User goal<br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est de valider la ligne une fois qu’il est sûr de sa correction.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus<br/>
Main success senario :<br/>
     1. l’utilisateur valide la ligne.<br/>
**Extention:**<br/>
     1a. Le système n’offre pas la possibilité de valider une ligne au chercheur.<br/>



**Use case:** Corriger ligne<br/>
**Level:** Subfonction<br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est de corrigé la ligne en corrigeant les mots s’ils ne sont pas écrits correctement en maya yucatèque ou en espagnol.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus.<br/>
**Main success senario:** <br/>
     1. L’utilisateur détecte l’erreur.<br/>
     2.Le système offre la possibilité d’écrire la correction de la ligne.<br/>
     3.L’utilisateur corrige l’erreur<br/>
**Extention:**<br/>
     1a. L’utilisateur ne détecte pas l‘erreur<br/>
     2a. Le Système ne permet pas de corriger l’erreur<br/>



**Use case:** Ajouter<br/> 
**Level:** Subfonction <br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est d’ajouter une nouvelle ligne dans le  corpus.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus<br/>
**Main success senario:**<br/>
     1. Le système offre à l‘utilisateur la possibilité d’ajouter une ligne (champs pour écrire la nouvelle ligne).<br/> 
     2. L’utilisateur ajoute sa nouvelle ligne avec succès.<br/>
**Extention:** <br/>
     1a. Aucun champs texte n’est disponible pour écrire la nouvelle ligne.<br/>
     2a. Aucune ligne ajoutée. <br/>




**Use case:** Supprimer <br/>
**Level:** Subfonction <br/>
**Primary actors:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est de supprimer une ligne fausse du corpus ou ligne qui ne correspond pas à la bonne traduction.<br/>
**Pre-condition:** L’utilisateur doit être connecté et avoir réussi à importer un corpus<br/>
**Main success senario:**<br/>
     1. Le système offre à l‘utilisateur la possibilité de supprimer une ligne. <br/>
     2. L’utilisateur réussit à supprimer la ligne.<br/>
**Extention:**<br/>
     1a. Le système n’offre pas la possibilité de supprimer une ligne (bug).<br/>
     2a. L’utilisateur ne réussit pas à supprimer la ligne. <br/>




**Use case:** Sauvegarder<br/> 
**Level:** subfonction<br/>
**Primary actor:** Chercheur<br/>
**Intention in contest:** L’intention de l’utilisateur est de sauvegarder le corpus importé ligne par ligne dans la base de données. <br/>
**Main success senario:**<br/>
     1. Le système offre à l‘utilisateur la possibilité de sauvegarder une ligne. <br/> 
     2. la ligne n’existe pas sur la base de données et peut être sauvegardée.<br/>
**Extention:**<br/>
     1a.Le système n’offre pas la possibilité de sauvegarder une ligne (bug) .<br/>
     2a. La ligne existe déjà dans la base de données et ne peut pas être sauvegardée une deuxième fois.<br/>

