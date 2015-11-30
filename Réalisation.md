Une solution correcte serait testable et dont les tests peuvent suivre et documenter le processus de développement. 
De plus la réalisation doit être modulable. 
Il serait correct de passer par une table de correspondance organisée en deux filtres : 
* par langage;
* par élément. 

La réalisation doit avoir une séparation des concepts d’intérprétation : 
* transformation d’un langage donné en un format interne de l’application;
* transformation depuis le format interne vers un langage donné. 

La separation des concepts permet:
* tester un élément de l’application de manière indépendante;
* livrer des solutions plus fréquentes; 
* n’avoir aucune limite de formats d’entrée et de sortie. 
