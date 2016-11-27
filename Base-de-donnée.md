* Chaîne de connexion à la base **Azure** : **Expire mi-décembre**   mongodb://vtidb:xV1zCzNzwNSuvRYVi2Di33sRF9J8TissXZVPto5y0upA0p5C7c8ifr8hugV5X40h6YAOYqeigpOfXPllR6LLYg==@vtidb.documents.azure.com:10250/?ssl=true 

* Chaîne de connexion à la base **mLab** : **Limité à 500MB**  
mongodb://vti:miage@ds050869.mlab.com:50869/bd_films

* Lien vers la liste des films au format JSON :  
 http://webscope.bdpedia.fr/index.php?ctrl=xml&action=export&option=movies&format=JSON

* Importer le jeu de test (local) :  
mongoimport --db BD_Films --collection film --type json --file C:\Users\eagle\WebstormProjects\ProjetVTI2/movies.json --jsonArray

* Importer le jeu de test (serveur distant **Azure**) : **Expire mi-décembre**  
mongoimport --host vtidb.documents.azure.com --port 10250 -u vtidb -p xV1zCzNzwNSuvRYVi2Di33sRF9J8TissXZVPto5y0upA0p5C7c8ifr8hugV5X40h6YAOYqeigpOfXPllR6LLYg== --ssl --sslAllowInvalidCertificates --db BD_Films --collection film --type json --file C:\Users\eagle\WebstormProjects\ProjetVTI2\movies.json --jsonArray

* Importer le jeu de test (serveur distant **mLab**) : **Limité à 500MB**  
"C:\Program Files\MongoDB\Server\3.2\bin\mongoimport.exe" -h ds050869.mlab.com:50869 -d bd_films -c film -u vti -p miage --file movies.json --jsonArray
