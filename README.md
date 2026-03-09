# Programmation Dynamique en Java – Injection de Dépendances

## Description:

Ce projet Java illustre le principe de programmation dynamique en utilisant la réflexion (Reflection API) pour instancier des classes au moment de l’exécution.

L’application charge dynamiquement les classes DAO et Métier à partir d’un fichier de configuration (config.txt) puis réalise un calcul basé sur la valeur retournée par la couche DAO.

L’objectif principal est de découpler les différentes couches de l’application et permettre de changer l’implémentation sans modifier le code source.

## Architecture du Projet:

Le projet est structuré en trois couches principales :

### - Couche DAO (Accès aux données):

Contient l’interface et les implémentations pour récupérer une valeur.

IDao : interface DAO

DaoImpl : retourne la valeur 99

DaoImpl2 : retourne la valeur 199

### - Couche Métier:

Contient la logique de calcul de l'application.

IMetier : interface métier

MetierImpl : multiplie la valeur DAO par 3

MetierImpl2 : multiplie la valeur DAO par 4

### -Couche Présentation:

Responsable de l’exécution du programme.

Presentation2 :

lit le fichier config.txt

charge dynamiquement les classes avec Reflection

injecte la dépendance DAO dans la classe métier

affiche le résultat

## Fonctionnement:

1️- L'application lit les classes depuis config.txt

2️- Les classes sont chargées dynamiquement avec :*Class.forName()*

3️- Une instance est créée avec : *getDeclaredConstructor().newInstance()*

4️- L’injection de dépendance est réalisée avec :*setDao()*

5️- Le résultat du calcul est affiché dans la console.

## Exemple d’Exécution:

<img width="437" height="138" alt="image" src="https://github.com/user-attachments/assets/a02b2e58-7653-4e74-a0a1-d4b30566cfbc" />


## Technologies utilisées:

Java

Reflection API

IntelliJ IDEA

Programmation orientée objet (POO)


## Conclusion :

Ce projet a permis de mettre en pratique les concepts fondamentaux de la programmation orientée objet en Java ainsi que l’utilisation de la réflexion 
(Reflection API) pour créer des objets dynamiquement au moment de l’exécution. Grâce à l’utilisation d’un fichier de configuration (config.txt), les différentes
implémentations peuvent être modifiées sans changer le code source, ce qui rend l’application plus flexible et évolutive.
