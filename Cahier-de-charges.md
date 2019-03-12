# Table of contents
1. [Contexte](#Contexte)
2. [Objectifs](#Objectifs)
    1. [Besoins prioritaires](#besoinsPrioritaires)
    2. [Besoins non prioritaires](#besoinsNonPrioritaires)
3. [Analyse des besoins](#analyseDesBesoins)
    1. [Système de validation d’un corpus comparable](#systemeValidaton)
    2. [Captation de ressources linguistiques par OCR](#captation)
    3. [Traducteur (optionnel)](#Traducteur)
4. [Restriction](#Restriction)
5. [Priorités](#priorites)
    1. [Système de validation d'un corpus comparable](#cylia)
    2. [Captation de ressources linguistiques par OCR](#captationRessourcesA)
    3. [Traducteur (optionnel)](#traducteurA)
6. [Equipes](#Equipes)
7. [Répartition des Tâches](#repartitionTache)
   1. [Système de validation d'un corpus comparable](#systemeValidationB)
   2. [Captation de ressources](#captationRessourcesB)
8. [Contraintes / Difficultés](#contraintes)
# Cahier de charges

## Contexte
Le Maya Yucatèque est une langue amérindienne parlée par une minorité de Mexicain (734 000 locuteurs). Ces communautés, généralement pauvres et analphabètes, ne peuvent s'exprimer, défendre leurs droits ni profiter des services publics. Des chercheurs du LIPN, experts en cette langue, ont exprimé leur volonté à aider pour le développement d'un traducteur qui leur faciliterait la vie.

Dans le cadre du module "Gestion de projet", nous sommes 5 étudiantes en M1 informatique :  Cylia OURTIRANE, Hafsa ALIK, Heba KADDOUH, Maroi LABIODH et Nouha GHOURABI encadrées par Monsieur Garcia Flores et nous allons travailler sur le développement des ressources informatiques pour la traduction Maya/Espagnol.

## Objectifs
L’objectif de ce projet est de développer des ressources pour la traduction automatique de la langue Maya Yucatèque.

Cela se décline sous trois étapes :

**1. Développement d'une application de validation d’un corpus comparable :** cette dernière permettra aux chercheurs du LIPN d'importer/valider/corriger des corpus comparables existants dans cette langue, qui permettra d'alimenter notre BDD.

**2. Mise en marche d’un module déjà développé (mais incomplet) d’OCR** (optical character recognition): il permettra d'exploiter des photos (prises ou importées) contenants du texte

**3. Adaptation du traducteur Wixarika au Maya Yucatèque:** traducteur Wixarika/Espagnol existant auquel on souhaite ajouter une version Maya/Espagnol avec les ressources rapatriées par OCR. 

### <a name="besoinsPrioritaires">Besoin prioritaire </a>

* Développement de l'application de validation et de sa base de données

### <a name="besoinsNonPrioritaires"> Besoin non prioritaire </a>

Ces étapes sont des options dans notre projet :

* Développement de l’OCR
* Adaptation du traducteur Wixarika en maya


## <a name="analyseDesBesoins"> Analyse des besoins </a>

### <a name="systemeValidaton"> Système de validation d’un corpus comparable </a>
Ce module sera déployé sur le Cloud pour garantir son accessibilité. 

**Front-End (F)**

1. Page d'accueil: description de l'application.
2. Interface multi-langue (espagnol, anglais)
3. Page d'authentification : permet l'accès à l'interface de validation
4. Permettre aux personnes concernées de demander l'effacement de ses données personnelles de notre base
5. Interface de validation :
   * a. L’utilisateur peut importer deux types de corpus (parallèle & simple)  
   * b. L’utilisateur peut supprimer une ligne
   * c. L’utilisateur peut valider la ligne
   * d. L’utilisateur peut corriger les erreurs si la ligne n’est pas validée
   * e. L’utilisateur peut enregistrer le corpus dans la BDD
   * f. L'utilisateur peut exporter le corpus sur son disque dur
   * g. L'utilisateur peut ajouter une ligne 

6. Rajouter un pied de page avec les responsables du site et une mention légale

**Back-End (B)**

1. Développement de la base de données
2. Supprimer des données
3. Insertion de données


### <a name="captation"> Captation de ressources linguistiques par OCR (C)  </a>

1. Analyser et comprendre comment fonctionne l’OCR : Un module existe https://github.com/rcln/pamparios-
2. Captation du texte à partir de l’image de la page du livre
3. Récupérer les fichiers textes

### <a name="traducteurA"> Traducteur ((T) optionnel) </a>

1. L’utilisateur peut choisir le sens de la traduction (espagnol vers maya yucatèque soit maya yucatèque vers espagnol)
2. L’utilisateur peut rédiger un texte en maya yucatèque ou en espagnol
3. Le système traduit la phrase grâce à l’IA


## <a name="restriction"> Restriction (R) </a>

1. Nous ne devons pas gérer l’alignement des phrases du corpus comparable

## <a name="priorites"> Priorités </a>

### <a name="cylia"> Système de validation d’un corpus comparable</a>

* **Haute priorité** : F3, F4, F5, B1
* **Basse priorité** : F1, F2, F6

### <a name="captationRessourcesA"> Captation de ressources linguistiques par OCR </a>

* **Haute priorité** : C1, C2, C3

### Traducteur 

* **Haute priorité** : T1, T2, T3

## Equipes

**Chef de projet** : Heba KADDOUH
 
## <a name="repartitionTache"> Répartition des tâches  </a>

### <a name="systemeValidationB"> Système de validation d’un corpus comparable </a>

* **Interface** : Heba KADDOUH & Nouha GHOURABI
* **Traitement du corpus & gestion de la base de données** : Cylia OURTIRANE, Maroi LABIODH & Hafsa ALIK


### <a name="captationRessourcesB"> Captation de ressources linguistiques par OCR </a>

Chacune se documente sur Flask et essaye de comprendre le code existant.
Suite à cela, une concertation aura lieu pour discuter des éventuelles solutions aux problèmes rencontrés.

## <a name="contraintes">  Contraintes / Difficultés </a>
 
|Contraintes                   | Description                                                                          |
|:----------------------------:|:------------------------------------------------------------------------------------:|
|Coût	                       | 0 euros / faite 100% par les membres du groupe (5 membres)                           |
|Temps	                       |3 mois                                                                                |
|Logiciels                     |Sublime Text, Atom, gedit, MySQL                                                        |
|Langages                      | vue.js, vuetify.js, SQL, Node.js, express.js, html, Flask                                  |
|Technique                     | Difficulté de traiter et d'enregistrer ligne par ligne un corpus importé. Compréhension d'un code déjà existant, repérer les anomalies pour les corriger       |
|Sécurité	               | Contrôler l’accès à l’interface de validation. Seuls les chercheurs peuvent y accéder|  



