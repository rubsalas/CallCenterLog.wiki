# Listas:

## Bases de Datos para BNFs

Para el reconocimiento de las partes de las BNF´s se utilizan unas bases de datos que comprenden determinantes, sustantivos y verbos, todos parte de los sintagmas nominales y verbales. Todos se encuetran dentro de un respectivo hecho que posee una extensa lista de palabras de su tipo. Prolog recorrerá estos hechos para así recorrer las listas y verificar la sintaxis de las oraciones entrantes al programa.

`determinantes([determinante1,determinante2,...,determinanteN]).`

`sustantivos([sustantivo1,sustantivo2,...,sustantivoN]).`

`verbos([verbo1,verbo2,...,verboN]).`


# Listas de Listas:

## Bases de Datos para Entradas y Respuestas

Las listas de listas proporcionan un contenedor ágil para las posibles entradas del usuario y las respuestas de CallCenterLog. Estas poseen keys para que puedan ser identificadas más facilmente al recorrerse. 

Las más básicas serían las de los hechos de input de inicio y fin de una conversación. Contienen solamente una lista que contiene dos listas. Una con el key y la otra con las palabras clave correspondientes.

`entrada([ [key] , [[frase,1],[frase,2],...,[frase,N]] ]). `

Con un key más, las listas de listas que contienen las palabras clave de las preguntas, los problemas de los productos y sus referencias, se empiezan a hacer más extensos.

`entrada([ [key,subkey] , [[frase,1],[frase,2],...,[frase,N]] ]).`

Para las causas y soluciones, las listas de listas se vuelven más especificas por la cantidad de keys y parametros que se necesitan para poder dar con su contenido.

`entrada([ [key,subkey] , [ [ [problema1/causa1] , [ [causa1/solucion,1], [causa2/solucion,2], ..., [causaN/solucion,N] ] ], [ [problema2/causa2] , [...] ], ... ,[ [problemaN/causaN] , [...] ] ] ]).`

Finalmente, las referencias poseen otro formato parecido, ya que en este se guardará un link y la explicación de lo que hay en este para cuando el usuario lo necesite.

`entrada([ [key,subkey] , [ [ [problema,1] , [ [[descripcion,1],[link1]],[[descripcion,2],[link2]],...,[[descripcion,N],[linkN]] ] ], [[problema,2],[...]],...,[[problema,N],[...]] ] ]).`








