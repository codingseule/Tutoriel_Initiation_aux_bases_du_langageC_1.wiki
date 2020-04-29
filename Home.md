### Coding Seule   
***
                    

# Initiation au base du langage C

Premier tutoriel du langage C : Compréhension des notions de base du langage























Avant-propos    
                                                           


Coding seule

	Coding seule est une plateforme informatique et internet qui dispense les tutoriels informatique en ligne a toute personne passionné de la programmation informatique. L’équipe de coding seule propose aussi la conception, le développement et la gestion des sites web.


Objectif du tutoriel

	Ce tutoriel vous propose les bases de programmation du langage C avec la compréhension des concepts d’algorithmiques de base. 
Ce tutoriel est conçu sous forme d’un résumé du cours, des exemples écrit dans un éditeur de texte, des Quiz et des exercices traité chez vous qui sera corrigé ensemble avec d’autre participants.

Plan de ce tutoriel 

	Chapitre 1 : Bref historique du langage, l’utilité du langage et l’environnement du développement
	Chapitre 2 : Notion de base du langage C
	Chapitre 3 : Opérateurs et expressions 
	Chapitre 4 : Instructions de contrôle
	Présentation et utilisation d’éditeur CodeBlock
	Exercices







															  Équipe Coding seule
																	                      




Chapitre 1 : Bref historique du langage et environnement de développement    
                                                                         

Un peu d’histoire sur le langage

	Le langage C est un langage de programmation informatique compilé impératif, il a été inventé en 1972, c’est l’un des langage de programmation le plus utilisé.
Dennis Ritchie et Ken Thompson sont les pères fondateur du, Ken Thompson avant de s’associer avec Dennis avait développé le langage B et Dennis a fait évoluer ce langage dans une autre version en ajoutant les types pour que l’on appel le langage C.
le langage a été popularisé par Brian Kernighan en 1978 par son livre intitulé The C Programming Language que je vous conseil de lire la version française pour votre culture sur le C.
après l’apparition de l’ouvrage de Brian Kernighan en 1983 le succès a conduit a la normalisation par ANSI ( Institut National Américain de Normalisation).

Environnement de développement encore appelé IDE (Integrated development envoronment)  

	Un environnement de développement c’est l’ensemble des outils qui vous permet d’augmenter la productivité des programmeur qui développe. Il comporte un éditeur de texte. 

	Où écrire le code du langage C ?

Avant de continuer vous allez tout d’abord installer un éditeur de développement ce tutoriel est pratique non théorique alors pour se faire nous allez installer les outils qu’ils faut pour travailler, je suppose que vous avaient un ordinateur en parlant de l’informatique la première de chose qu’on vois c’est d’abord un ordinateur.
Le code du langage est écrit dans un éditeur de texte, parmi les éditeurs de texte nous avons :
Sublim Text
Notepad++
CoffeeCup - TheHTML
TextMate
Vim
Visual Studio Code
CodeShare.
Personnellement j’utilise Sublim Text comme IDE, si vous n’avait pas assez de notion de programmation je vous conseil d’utiliser CodeBlocks qui est un environnement de développement integret libre et multiplate-forme, il est orienté en C et C++, pour ceux qui vont faire le C++, pour l’installation allez sur google tapez ce lien www.codeblocks.org/downloads l’installation est facile si vous avait des problèmes d’installation je vais vous indiquer les tutoriels YouTube a suivre.
                                                                                        




Chapitre 2 : Éléments de base du langage C  

                                                           

2.1. Structure générale du programme

	La structure d’un programme en C est définit par les lignes de directive  de processeur commençant par dièse (#) nous verrons a la suite que ces lignes sont indispensable pour pour la programmation, la déclaration de types et structures, la déclaration des variables et fonctions.
Le programme C commence par la fonction main(), est une fonction comme comme tout autre fonction, les variables de cette fonction sont dites locales. Nous reviendrons sur un chapitre uniquement sur les fonctions pour bien comprendre la notion des fonction en C.
a la fin de chaque ligne de code d’instruction on met  “ ; ”  
Voici la structure du premier programme en C


Après l’exécution un message de Hello les coding qui doit être affiché comme résultat de l’exécution du programme

voici ce que retourne le programme comme résultat. Ce programme est compilé sous Linux en ligne de commande.

Qu’est-ce que s’est Linux ?

 	Linux est un système d’exploitation d’un ordinateur comme Windows, Mac Os (Pour ces notions du système d’exploitation je vous recommande de lire notre tutoriel sur les commandes de base en console Linux et le tutoriel sur Internet et ses environnement).

Sous Windows vous allez écrire ce code dans votre IDE CodeBlocks son interface graphique permet de compiler directement sans passé en ligne de commande. Je vous mettrait un exemple de compilation sous CodeBlocks dans un exemple pour le moment comprenez d’abord comment ça marche exactement.

2.2. Types du langage C

    • Nombres entiers (integer en anglais)
      type int compris entre 2 ou 4 octets.
      Exemple : int 4 ; int 10, 4 ;
    • Nombres flottants 
      type float, nombre a virgule flottante.
    • Chaîne de caractère
      type string
    • Boolean : pas de type booléen en langage C 

2.3. Notion de variable et la déclaration en C

	Variable est considérée comme une boite dans laquelle on stocke les données. On peut aussi affecté une valeur a la variable.
Exemple int a : déclaration d’un type entier et un variable a
         a = 10 : affectation a la variable a la valeur 10
sur notre premier exemple précédent nous allons déclarer un types et sa variable ensuite l’afficher a l’écran 



Résultat de l’exécution 



2.4. Entrés-sorties conventionnelles

    • Fonction print
      Elle permet d’afficher un message a l’écran, elle est puissante puisqu’elle nous permet aussi d’afficher tout ce l’on souhaite voir sur l’écran (si ce que on lui demande d’exécuté est bien correcte)



    • Fonction scanf 
      Elle permet de rechercher les informations selon un format précisé dans le fichier courant des entrées 
      
    • Fonction puchar
      Elle permet d’envoyer les caractères en paramètre de fichier courant de sortie.
      
    • Fonction getchar 
      Elle permet d’obtenir le caractère suivant du ficher courant des entrées
Toute ces fonctions se trouve dans la bibliothèque <stdio.h> (rappeler vous sur les directive de préprocesseur que nous avons évoquer précédemment). Nous reviendront sur ces fonctions dans les exemples pour bien comprendre leurs utilités 

exemple d’exécution de la fonction printf et scanf 


	Résultat d’exécution 













Chapitre 3 : Opérateurs et expressions    
                                                                         


	le tableau ci-dessous résume tout les opérateur utilisé en C


Nous reviendrons dans les détail de chaque opérateur dans les exemples comment les utiliser. Dans notre premier exemple sur les opérateur nous allons faire quelque calcul avec les opérateurs de base comme +, -, *, / et % (addition, soustraction, multiplication, la division et le modulo (reste de la division entière) ).


 


Résultat de compilation


Compréhension du code 

Dans cet exemple un avons déclaré trois types entier de variable a, b, et résultat que nous avons initialisé ou encore affecté les valeur 10 pour a et 5 pour b la variable résultat nous l’avons initialisé a l’opération de chaque opérateur qui nous affiche le résultat avec la fonction printf( ) qui prend le format de chaque type

Rappel : syntaxe de la fonction printf(" <format> ", variable)
          format :%d pour le type entier,%f pour le type réel (flottant),%s pour le type caractère.
Raccourcis d’incrémentation et de décrémentation (++, –)

Retenir 
Incrémentation permet d’ajouter une valeur sur une variable et la décrémentation permet d’enlever une valeur dans une variable .
On déclare une variable c de type entier, c est initialisé a 1

illustration 
 int c ;
 c = 1 ;
 c++, incrémentation l’ajout de la valeur 1 sur la variable c
 c = c + 1
 on aura alors c = 2 vu que C est affecter a 1 alors c prend au final 2 comme résultat. De même pour la décrémentation on soustrait 1 dans c
c-- 
c = c – 1 ;
c = 0 ( 1 – 1).
Dans d’autre ouvra vous verrait l’incrémentation et la décrémentation dans ce format ++c, --c, les deux format ça marche bien. 
On peut avoir aussi les raccourcis avec les opérateurs *, / et %
exemple :
c = 2 déclaration et affectation de la variable C de type entier a 2
------------
c++
c = c + 2
c = 4
--------------
c-- 
c = c – 2 (2 - 2)
c = 0
--------------
c* = 2 
c = c * 2 ( 2 *2)
c = 4
-------------
c/ = 2
c = c / 2 (2 / 2)
c = 1


    • Opérateurs de comparaison
      






















Chapitre 4 : Instructions de contrôle     
                                                                         

	Les instructions de contrôles en langage de programmation sont exécuter dans l’ordre  où elle apparaissent.
La puissance et le comportement intelligent d’un programme informatique proviennent essentiellement dans :
    • la possibilité d’effectuer des choix avec les instructions : if, else, et switch 
    • la possibilité d’effectuer les boucles qui permet de répéter plusieurs fois un ensemble de données d’instruction avec do...while, while, et for 
    • les instructions de branchement inconditionnel avec goto, break, et continue.

Bloc d’instruction avec if...else
	le bloc d’instruction est placé entre { }, if...else (si..sinon en français) est placé entre ce le bloc d’instruction. 
Prenons un exemple simple pour comprendre l’instruction de contrôle si..sinon
 si(je code){
	alors je comprend ce tuto
 }
sinon {
	je passe mon temps sans rien comprendre
}

Nous pouvons prendre plusieurs exemple pour comprendre cet instruction de contrôle.
Prenons un exemple concret qui teste deux valeurs entier x et y est affiche laquelle de deux valeurs est supérieur ou inférieur a l’autre.



Résultat de la compilation


Nous reviendrons avec cet instruction dans les exercices.

Instruction de contrôle switch
	cet instruction permet d’imbriquer plusieurs if...else en un seul instruction switch
Prenons cet exemple qui demande l’age d’une personne et qui le classe par catégorie d’age mineur, majeur, et adulte







Résultat de la compilation


	
Cette exemple peut être imbrique sur un seul instruction switch voila ce que ça donne avec switch :










Résultat de la compilation


Boucle d’instruction do...while, while et for (faire...tant que, tant que et pour en français)

    • do...while
      Répéter l’instruction qu’elle contient tant que la condition est vraie 
      Syntaxe : 
                  do   instruction
                    
                   while (expression
   notre exemple demande a un utilisateur de saisir un nombre entier supérieur a 1 tant que le nombre entrer n’est pas supérieur a 1 la boucle va se répété jusqu’à ce que le nombre soit supérieur a 1.



Résultat de la compilation 


                  
    • while
      Elle répeter l’instruction tant que la condition est fausse 
      l’exemple ci-dessous demande a un utilisateur de donner un nombre entier égal a 0 tant que le nombre est différent de 0 la boucle va répéter la condition jusqu’à l’infinie 

      



Résultat de compilation 




    • for
      la boucle for est très utilisées en programmation, c’est une autre façon de faire la boucle while. Reprenons l’exemple de la boucle do...while avec for 
	Elle permet de réaliser unes suite d’instruction tant qu’une ou plusieurs conditions sont remplies.







Résultat de la compilation









			Partie 1 des Exercices sur la compréhension des notions développé sur ce tutoriel a compiler chez vous et a corriger ensemble 

Exercice 1 : fonction printf( ) et scanf( )
	
	Écrire un programme qui demande a l’utilisateur de saisir ses identifiants : nom, prénom, age. Pour nom et prénom vous allez utiliser le type chaîne de caractère (char) pour définir la variable.

Exercice 2 : Calcul

Écrire un programme qui demande a l’utilisateur de saisir une variable entière et réelle et le signe de l’opérateur +, -, *, / et % pour effectuer le calcul et afficher le résultat du calcul.

Exercice 3 : Instruction de contrôle if...else, switch

1. Écrire un programme qui renseigne la catégorie d’age de la personne entre mineur, majeur, ou adulte le programme demande l’age de la personne et affiche sa catégorie de 0 a 17 mineur, de 18 a 20 majeur et supérieur a 20 et inférieur ou égal a 70 adulte, programme affiche erreur si l’age de la personne ne correspond pas a celle que l’utilisateur a saisi en utilisant l’instruction de contrôle if...else.
2. Reprendre la question 1) en utilisant l’instruction de contrôle switch



















						Memento 

print( ) : fonction d’affichage 
scanf( ) : fonction stockage d’information, elle est utilisé de cette façon scanf(" format", &variable)
char : type caractère, on a le format %c
int : type entier, on a le format %d
float : type réel, on a le format %f
double : type double, on a le format %df

\n : allez sur une nouvelle ligne
\t : tabulation
\b : espace-arrière
\r : retour-chariot
\f : saut de la page

// : commentaire sur une seule ligne
/*  */ commentaire sur plusieurs lignes













