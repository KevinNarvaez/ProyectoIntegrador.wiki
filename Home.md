PROYECTO INTEGRADOR O BIMESTRAL


| Nombre de la columna  | Tipo de dato | Proposito  | Observaciones |
| ------------- | ------------- | ------------- | ------------- |
| index: |Int| Identificador unico por cada fila| Es secuencial y de auto incremento|
|budget: |Long|El presupuesto que tiene la pelicula| |
| genres: |String|Todos los generos al que pertenece la pelicula|En esta columna no se enuentra ningun tipo de caracter como separador|
|homepage:| String| Url/link, de la pagina principal de la pelicula| Esta colunma tiene filas vacias|
|id:| Int|Identificador de la pelicula| No se repiten|
| keywords:| String| Palabras claves referente a la pelicula| No tienen ningun caracter separador|
|original_language:| String|Idioma original de la pelicula|  | 
|original_title: |String|Titulo original de la pelicula|  |
|overview: |String|Descripcion de la pelicula|  | 
|popularity: |Double|Popularidad que tiene la pelicila|  |
|production_companies: |String| compa;ias que producieron la pelicula| Esta colunma es json lo cual tendriamos que obtener los datos |
|production_countries:| String|Paises donde se produjo la pelicula| Columna json| 
|release_date:| String|Fecha de lanzamiento o extreno de la pelicula| Se tendria que tratar como un dato tipo feha |
|revenue:| Long| Ganancias obtenidas por la pelicula| |
|runtime:| Double|Duracion de la pelicula| El tiempo esta dado en minutos |
|spoken_languages: |String|Lenguajes disponibles en la pelicula| Columna json |
|status: |String|Estado de la pelicula|  | 
|tagline: |String|Eslogan o frace representativa de la pelicula|Filas vacias|
|title: |String| Titulo de la pelicula| Este titulo puede ser igual o no al original| 
|vote_average:| Double|Promedio de votos obtenidos en la pelicula| EL voto maximo es 10 y minimo 0|
|vote_count:|Int|Total de votos que obtuvo la pelicula|  | 
|cast:| String|Todo el elenco q participo en la produccion de la pelicula| No tiene ningún carácter de separación| 
|crew:| String| Presonal para la produccion de la pelicula| Columna json   |
|director: |String|Director de la pelicula|   | 
  

