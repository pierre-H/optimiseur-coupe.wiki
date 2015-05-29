# Description

Il s'agit de la structure qui va recueillir la liste des tronçons que l'utilisateur veut, ainsi que la liste des barres dont il dispose. Cette structure de données est adaptée à ses deux utilisations dans la mesure où une fois une barre ou un tronçon utilisés, il faut pouvoir les retirer de la liste de manière peu coûteuse. La [[List|List]] 120, 895, 525 voudrait dire selon le cas : "L'utilisateur a besoin d'un tronçon de 120 mm, un de 895 et un autre de 425 mm", ou bien "L'utilisateur dispose d'une barre de 120 mm, une de 895 et une autre de 425 mm"

Les fonctionnalités que propose cette structure de données sont également adaptées à cette utilisation : 1. tri de la liste par ordre croissant. 2. Suppression d'un élément par position : supprimer le troisième élément par exemple 3. Suppression d'un élément par valeur : supprimer le premier tronçon qui vaut 125.2 4. Différentes fonctions de test sur la présence d'une valeur dans la liste ou non, sur la longueur de la liste, sur la plus grande valeur, la plus petite etc.

# Création
Utiliser la fonction : 

    [[List|List]] * createSortedList (List * l, double tab []);

Qui renvoie un pointeur sur la [[List|List]] créée. L'argument l est la [[List|List]] à remplir et tab un tableau de double.

# Méthodes
    double getPremier ()const;
Renvoie le premier élément.

Etc...
