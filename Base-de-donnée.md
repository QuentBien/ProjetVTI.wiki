* Chaîne de connexion de la base : mongodb://vtidb:xV1zCzNzwNSuvRYVi2Di33sRF9J8TissXZVPto5y0upA0p5C7c8ifr8hugV5X40h6YAOYqeigpOfXPllR6LLYg==@vtidb.documents.azure.com:10250/?ssl=true 


* Lien vers la liste des films au format JSON : http://webscope.bdpedia.fr/index.php?ctrl=xml&action=export&option=movies&format=JSON

* Importer le jeu de test

mongoimport --db BD_Films --collection film --type json --file C:\Users\eagle\WebstormProjects\ProjetVTI2/movies.json --jsonArray