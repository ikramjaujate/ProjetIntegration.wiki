
D'une part on retrouve node.js qui gère l'aspect backend du site web, et qui contient donc les api. Il est constitué de différents fichiers de configurations.

D'autre part, nous utilisons flask, qui permet de s'occuper de la partie python - reconnaissance faciale. Cela nous permet d'intéragir avec le raspberry. Par exemple pour ouvrir et fermer la porte.




    /ProjetIntegration

	    | _ Backend/

	        | _ server.js
            | _ package.json
            | _ package-lock.json

	    | _ Reconaissance/
                | _ app.py
                | _ images/
                     | _ personne1.jpg
                     | _ personne2.jpg
	    | _ frontend/
                | _ public/
                     | _ index.html

                | _ src/
                     | _ component/
                          | _ camera.js
                          | _ navbar.js
                     | _ css/
                          | _ App.css
                     | _ App.js
                     | _ grades.js
                     | _ index.js