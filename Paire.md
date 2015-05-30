# Description
Il s'agit de l'association d'une longueur de tronçon, et de sa position dans la liste générale des tronçons. La paire(450, 3) désigne un tronçon de 450mm qui se trouve en troisième position de la liste des demandes de l'utilisateur. Il est nécessaire d'associer aux tronçons des index pour les besoins de l'algorithme de combinatoire. En effet, imaginons que l'utilisateur a demandé 4 tronçons et qu'un maximum de 3 tronçons peut tenir dans une barre, le moteur doit méthodiquement créer les combinaisons suivantes 123, 124, 134 et 234. Il a donc besoin d'une certaine manière, de travailler sous forme d'index, d'où la structure de données [[Paire|Paire]] qui associe un index à chaque tronçon pour pouvoir former des combinaisons.

# Méthodes d'accès
    double Paire::getLongueur();
Renvoie la longueur.

***

    int Paire::getPos();
Renvoie la position