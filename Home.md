Welcome to the Proyecto 2: Evaluación de expresiones matemáticas 
================================================================================================================
## Introducción
Este proyecto se basa en la creación de una pagina web la cual va a contener una calculadora, en esta se podrán ingresar expresiones matemáticas básicas como: sumas, restas, multiplicaciones y divisiones. En este programa se crea un registro de usuario, el cual va a guardar el nombre, la fecha, hora y las operaciones matemáticas que realizan las diferentes personas.
Primeramente se mostrará una pantalla en la cual se deberá colocar un nombre para ser registrado y se deberá presionar el botón registra para proceder a la siguiente pantalla, seguidamente se mostraran los datos ingresados junto con la fecha y hora de ingreso, al presionar el botón siguiente se accederá a la calculadora en la cual se puede realizar la operación que desee.

## Diagrama de Clases
![](https://github.com/VKCB/Proyecto-2-Datos-I/blob/707029bd96a74e4af748bc7b6c4c5b15ae5cd375/Diagrama%20de%20Clases%20proyecto.jpeg)

## Secciones de código importantes 
![](https://github.com/VKCB/Proyecto-2-Datos-I/blob/d8c38d81b506bbd0ce53a78c2d4e68c70dfe5399/Operaciones.jpeg) 


En esta clase lo que se hace es definir la función de los operadores (suma, resta, multiplicación y división).Esta básicamente lo que dice que que al seleccionar uno de los operadores el programa los va a ejecutar según sea su función 


![](https://github.com/VKCB/Proyecto-2-Datos-I/blob/0f7a1bdfef2d65d7f3ae3145d764f51ff4276e35/codigo%20csv.jpeg)


En esta clase se crea la escritura para el archivo csv, para que este se guarde en el documento se copia la ruta del documento en el codigo y es de esta manera en la cual se guardan lo introducido.

## Algoritmos utilizados
![](https://github.com/VKCB/Proyecto-2-Datos-I/blob/89581d26a4e6255ff760c1472f89a946648e393b/Nodo.jpeg)
![](https://github.com/VKCB/Proyecto-2-Datos-I/blob/89581d26a4e6255ff760c1472f89a946648e393b/ConstructorTree.jpeg)
![](https://github.com/VKCB/Proyecto-2-Datos-I/blob/89581d26a4e6255ff760c1472f89a946648e393b/Main.jpeg)


Para la realización de este proyecto, se hizo uso del árbol de búsqueda binario, en este se hizo uso de varios algoritmos más como:


-Infijo a Postfijo: Este algoritmo funciona para ordenar los operadores en la pila y los operandos en la salida, es el que lleva el control del ordenamiento de valores para convertir la expresión a postfijo.


-ConstructTree: Algoritmo que crea el árbol, primero se crean los nodos hoja(Operandos) y luego se crea la raíz(Operador)


-inOrder:Devuelve la expresión en notación infija



## Errores y problemas del trabajo

-Para la construcción del árbol, tuvimos problemas al colocar y leer  la expresión 


-En la implementación de este se tuvieron varios problemas por lo que se acude al material de clases se ve que por medio de los stack se puede resolver.


- No se logra establecer la relacion correcta entre los datos csv con los datos que ingresa el cliente