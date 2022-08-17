# Welcome to the EstructurasTec22 wiki!
# Algoritmos de JavaScript y Estructuras de Datos
Mientras HTML y CSS controlan el contenido y el estilo de una página, JavaScript se utiliza para hacerlo interactivo. En la certificación Algoritmos de JavaScript y Estructuras de Datos, aprenderás los fundamentos de JavaScript incluyendo variables, arreglos, objetos, bucles y funciones.

Una vez que tengas los fundamentos, aplicarás ese conocimiento creando algoritmos para manipular cadenas, factorizar números e incluso calcular la órbita de la Estación Espacial Internacional.

A lo largo del camino, también aprenderás dos estilos o paradigmas importantes de programación: la Programación Orientada a Objetos (OOP), y la Programación Funcional (FP).

avaScript básico
JavaScript es un lenguaje de scripting que puedes utilizar para hacer que las páginas web sean interactivas. Es una de las principales tecnologías de la web, junto con HTML y CSS, y es soportada por todos los navegadores modernos.

En este curso, aprenderás conceptos fundamentales de programación en JavaScript. Empezarás con estructuras básicas de datos como números y cadenas. Luego aprenderás a trabajar con arreglos, objetos, funciones, bucles, declaraciones if/else y más.

# Declara variables de JavaScript
En informática, los datos son cualquier cosa que tenga sentido para la computadora. JavaScript proporciona ocho tipos de datos diferentes, los cuales son undefined, null, boolean, string, symbol, bigint, number, y object.

Por ejemplo, las computadoras distinguen entre números, como el número 12 y cadenas (strings), tales como "12", "dog", o "123 cats", que son colecciones de caracteres. Las computadoras pueden realizar operaciones matemáticas en un número, pero no en una cadena.

Las variables permiten a los ordenadores almacenar y manipular datos de forma dinámica. Hacen esto usando una "etiqueta" para apuntar a los datos en lugar de usar los datos en sí. Cualquiera de los ocho tipos de datos puede almacenarse en una variable.

Las variables son similares a las variables x, e y que usan en matemáticas, lo que significa que son un nombre simple para representar los datos a los que queremos hacer referencia. Las variables de computadora difieren de las variables matemáticas en que pueden almacenar diferentes valores en diferentes momentos.

Le decimos a JavaScript que cree o declare una variable poniendo la palabra clave var delante de ella, así:

var ourName;
crea una variable llamada ourName. En JavaScript terminamos las sentencias con punto y coma. Los nombres de las variables pueden estar formados por números, letras y $ o _, pero no pueden contener espacios ni empezar con un número.

Utiliza la palabra clave var para crear una variable llamada myName.

# Almacenar valores con el operador de asignación
En JavaScript, puedes almacenar un valor en una variable con el operador de asignación (=).

myVariable = 5;
Esto asigna el valor numérico (Number) 5 a myVariable.

Si hay algunos cálculos a la derecha del operador =, se realizan antes de que el valor se asigne a la variable a la izquierda del operador.

var myVar;
myVar = 5;
Primero, este código crea una variable llamada myVar. Luego, el código asigna 5 a myVar. Ahora, si myVar aparece de nuevo en el código, el programa lo tratará como si fuera 5.

Asigna el valor 7 a la variable a.

# Asigna el valor de una variable a otra variable
Después de asignar un valor a una variable usando el operador de asignación, puedes asignar el valor de esa variable a otra variable usando el mismo operador de asignación.

var myVar;
myVar = 5;
var myNum;
myNum = myVar;
Lo anterior declara una variable myVar sin valor, y luego le asigna el valor 5. A continuación, una variable llamada myNum es declarada, tambien sin valor. Luego, el contenido de myVar (que es 5) se asigna a la variable myNum. Ahora, myNum también tiene el valor de 5.

Asigna el contenido de a a la variable b.

# Inicializa variables con el operador de asignación
Es común inicializar una variable a un valor inicial en la misma línea que es declarada.

var myVar = 0;
Crea una nueva variable llamada myVar y le asigna un valor inicial de 0.

Define una variable a con var e inicialízala con un valor de 9.

Declara variables de cadena
Anteriormente utilizaste el siguiente código para declarar una variable:

var myName;
Pero también puedes declarar una variable de cadena como esta:

var myName = "your name";
"your name" es llamada una cadena literal. Una cadena literal o cadena es una serie de ceros o más caracteres encerrados en comillas simples o dobles.

Crea dos nuevas variables de cadena: myFirstName y myLastName y asígnales los valores de tu nombre y apellido, respectivamente.

# Comprendiendo las variables no inicializadas
Cuando las variables de JavaScript son declaradas, tienen un valor inicial de undefined (indefinido). Si haces una operación matemática en una variable undefined, tu resultado será NaN lo que significa "Not a Number" (no es un número). Si concatenas una cadena con una variable undefined, obtendrás una cadena de undefined.

Inicializa las tres variables a, b, y c con 5, 10 y "I am a" respectivamente para que no sean undefined.
Tests
Aprobado:a debe estar definida y tener un valor final de 6.
Aprobado:b debe estar definido y tener un valor final de 15.
Aprobado:c no debe contener undefined y debe tener un valor final de la cadena I am a String!
Aprobado:No debes cambiar el código debajo del comentario especificado.

# Comprendiendo la sensibilidad de mayúsculas en las variables
En JavaScript todas las variables y nombres de función son sensibles a mayúsculas y minúsculas. Esto significa que la capitalización importa.

MYVAR no es lo mismo que MyVar ni myvar. Es posible tener múltiples variables distintas con el mismo nombre pero diferente capitalización. Se recomienda encarecidamente que por el bien de la claridad, no utilices esta funcionalidad del lenguaje.

Buena Práctica

Escribe los nombres de las variables en JavaScript en camelCase. En camelCase, los nombres de variables de múltiples palabras tienen la primera palabra en minúsculas y la primera letra de cada palabra posterior en mayúsculas.

Ejemplos:

var someVariable;
var anotherVariableName;
var thisVariableNameIsSoLong;
Modifica las declaraciones y asignaciones existentes para que sus nombres usen camelCase.

No crees ninguna variable nueva.

# Explora las diferencias entre las palabras claves var y let
Uno de los mayores problemas con la declaración de variables utilizando la palabra clave var es que tú puedes fácilmente sobrescribir declaraciones de variables:

var camper = "James";
var camper = "David";
console.log(camper);
En el código anterior, la variable camper se declara originalmente como James, y se anula para ser David. La consola después muestra la cadena de texto David.

En una aplicación pequeña, tal vez no te encuentres con este tipo de problema. Pero a medida que tu código base se hace más grande, puedes ser que accidentalmente sobrescribas una variable que no tenías la intención de hacer. Debido a que este comportamiento no causa un error, la búsqueda y corrección de errores se vuelve más difícil.

Una palabra clave llamada let fue introducida en ES6, una actualización importante para JavaScript, para resolver este problema potencial con la palabra clave var. Aprenderás sobre otras características de ES6 en desafíos posteriores.

Si reemplazas var por let en el código anterior, resultará en un error:

let camper = "James";
let camper = "David";
El error se puede ver en tu consola de tu navegador.

Así que a diferencia de var, al usar let, una variable con el mismo nombre solo puede declararse una vez.

Actualiza el código para que solo utilice la palabra clave let.

# Declara una variable de solo lectura con la palabra clave const
La palabra clave let no es la única manera nueva de declarar variables. En ES6, tú también puedes declarar variables usando la palabra clave const.

const tiene todas las características increíbles que tiene let, con el bono añadido de que las variables declaradas usando const son de solo lectura. Son un valor constante, lo que significa que una vez que una variable es asignada con const, no se puede reasignar:

const FAV_PET = "Cats";
FAV_PET = "Dogs";
La consola mostrará un error debido a la reasignación del valor de FAV_PET.

Siempre debes nombrar variables que no quieras reasignar usando la palabra clave const. Esto ayuda cuando intentas reasignar accidentalmente una variable que está destinada a permanecer constante.

Nota: Es común que los desarrolladores usen identificadores de variables en mayúsculas para valores inmutables y minúsculas o camelCase para valores mutables (objetos y arreglos). Aprenderás más sobre objetos, arreglos y valores inmutables y mutables en desafíos posteriores. También en desafíos posteriores, verás ejemplos de identificadores de variables mayúsculas, minúsculas o camelCase.

Cambia el código para que todas las variables se declaren con let o const. Usa let cuando quieras que la variable cambie y const cuando quieras que la variable permanezca constante. Además, renombra variables declaradas con const para adaptarse a las prácticas comunes. No debes cambiar las palabras asignadas a las variables.

# Suma dos números con JavaScript
Number (número) es un tipo de datos en JavaScript que representa datos numéricos.

Ahora intentemos sumar dos números usando JavaScript.

JavaScript utiliza el símbolo + como un operador de adición cuando se coloca entre dos números.

Ejemplo:

const myVar = 5 + 10;
myVar ahora tiene el valor 15.

Cambia el 0 para que la suma sea igual a 20.

# Resta un número de otro con JavaScript
También podemos restar un número de otro.

JavaScript utiliza el símbolo - para restar.

Ejemplo

const myVar = 12 - 6;
myVar tendrá el valor 6.

Cambia el 0 para que la diferencia sea 12.

# Multiplica dos números con JavaScript
También podemos multiplicar un número por otro.

JavaScript utiliza el símbolo * para multiplicar dos números.

Ejemplo

const myVar = 13 * 13;
myVar ahora tendrá el valor 169.

Cambia el 0 para que el producto sea igual a 80.

# Divide un número entre otro con JavaScript
También podemos dividir un número entre otro.

JavaScript utiliza el símbolo / para la división.

Ejemplo

const myVar = 16 / 2;
myVar ahora tiene el valor 8.

Cambia el 0 para que el quotient (cociente) sea igual a 2.

# Incrementa un número con JavaScript
Puedes fácilmente incrementar o sumar uno a una variable con el operador ++.

i++;
es equivalente a

i = i + 1;
Nota: Toda la línea se convierte en i++;, eliminando la necesidad del signo de igualdad.

Cambia el código para usar el operador ++ en myVar.

# Decrementa un número con JavaScript
Puedes fácilmente decrementar o disminuir una variable por uno utilizando el operador --.

i--;
es el equivalente de

i = i - 1;
Nota: La linea se convierte en i--;, eliminando la necesidad del signo igual.

Cambia el código para usar el operador -- en myVar.

# Crea números decimales con JavaScript
También podemos almacenar números decimales en variables. Los números decimales a veces se denominan números de coma flotante o flotantes.

Nota: computadoras representan números con precisión finita. Por eso las operaciones de punto flotante no pueden representar exactamente verdaderas operaciones aritméticas, y esto conduce a muchas situaciones sorprendentes. si te enfrentas con uno de estos problemas, abre el tema en el [foro de freeCodeCamp](https://forum.freecodecamp.org/).

Crea una variable myDecimal y dale un valor decimal con una parte fraccional (por ejemplo, 5.7).

# Multiplica dos números decimales con JavaScript
En JavaScript, también puedes realizar cálculos con números decimales, al igual que con números enteros.

Multipliquemos dos números decimales para obtener su producto.

Cambia el 0.0 para que el producto sea igual a 5.0.

# Divide un decimal entre otro con JavaScript
Ahora dividamos un decimal entre otro.

Cambia el 0.0 para que el cociente (quotient) sea igual a 2.2.

# Encuentra un resto en JavaScript
El operador de resto % entrega el resto de la división entre dos números.

Ejemplo

5 % 2 = 1 porque
Math.floor(5 / 2) = 2 (Cociente)
2 * 2 = 4
5 - 4 = 1 (Resto)
Uso
En matemáticas, un número se puede comprobar para saber si es par o impar revisando el resto de la división del número por 2.

17 % 2 = 1 (17 es impar)
48 % 2 = 0 (48 es par)
Nota: El operador de resto es a veces incorrectamente referido como el operador módulo. Es muy similar al módulo, pero no funciona adecuadamente con números negativos.

Establece remainder igual al resto de 11 dividido entre 3 usando el operador de resto (%).

# Asignación compuesta con adición aumentada
En la programación, es común utilizar asignaciones para modificar el contenido de una variable. Recuerda que todo lo que está a la derecha del signo de igualdad se evalúa primero, así que podemos decir:

myVar = myVar + 5;
para sumar 5 a myVar. Dado que se trata de un patrón tan común, hay operadores que hacen tanto la operación matemática como la asignación en un solo paso.

Uno de estos operadores es el operador +=.

let myVar = 1;
myVar += 5;
console.log(myVar);
Se mostrará un 6 en la consola.

Convierte las asignaciones de a, b y c para que utilicen el operador +=.

# Asignación compuesta con resta aumentada
Al igual que el operador +=, -= resta un número de una variable.

myVar = myVar - 5;
le restara 5 de myVar. Esto se puede reescribir como:

myVar -= 5;
Convierte las tareas de a, b, y c para utilizar el operador -=.

# Asignación compuesta con multiplicación aumentada
El operador *= multiplica una variable por un número.

myVar = myVar * 5;
se multiplicará myVar por 5. Esto se puede reescribir como:

myVar *= 5;
Convierte las tareas de a, b, y c para utilizar el operador *=.

# Asignación compuesta con división aumentada
El operador /= divide una variable entre otro número.

myVar = myVar / 5;
Dividirá myVar por 5. Esto se puede reescribir como:

myVar /= 5;
Convierte las tareas de a, b, y c para utilizar el operador /=.