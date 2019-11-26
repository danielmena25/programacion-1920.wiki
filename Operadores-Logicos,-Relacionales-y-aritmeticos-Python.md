# Operadores Lógicos
# Tipo Booleanos.
Una expresión booleana es una expresión lógica que se evalúa como verdadera o falsa, en lenguaje de programación como true o false. 

La palabra reservada "not" puede ser utilizada para invertir un valor booleano.
>>not True 

>>false 

En python todo objeto tiene un valor booleano, los siguientes elementos se evalúan como False:
* None
* False
* 0 (Sea un entero o un número de coma flotante)
* Colecciones vacías (cadenas, tuplas, listas y diccionarios - "",(),[])
* Instancias de clases que contengan un método especial nonzero().
* Instancias de clases que implementen len() para retornar False o cero.

# Operadores de comparación.
Los operadores <, <=, >, >=, == y != comparan el valor de dos objetos y retornan True o False.

La comparación depende del tipo de los objetos.
# Evaluación de las operaciones lógicas.
La evaluación de una expresión al utilizar los operadores "and" u "or" sigue las reglas siguientes:

* "and" y "or" evalúan una expresión de izquierda a derecha.
* La operación "and" retorna el último en ser evaluado si el valor es "True" en caso de ser "False" va primero.
* "or" retorna el primer valor que sea "True". Si todos son "False", retorna el último.

# Operadores de Pertenencia.
"in" se evalúa como "True" se se encuentra un objeto en una determinada colección, "False" en caso contrario.

"not in" es la negación del concepto anterior.

# Operadores de identidad.
"is" se evalúa como "True" si las referencias en ambos lados del operador apuntan al mismo objeto; "False" en caso contrario.

"is not" es la negación de lo anterior.

# Operadores Binarios.
Los operadores binarios son empleados para comparar números enteros en su representación binaria.

![Operaciones binarios ](https://raw.githubusercontent.com/danielmena25/programacion-1920/master/operadores_binarios_java.png)
# Orden de evaluación.
Muestra el orden de evaluación de los operadores desde los primeros en evaluarse hasta los últimos.
# Operadores Relacionales.
Los valores booleanos son el resultado de expresiones que utilizan operadores relacionales (Comparación entre valores).
# Operador ==
El operador == evalúa que los valores sean iguales para varios tipos de datos. Ejemplo:

8 == 7

False

2 == 2

True
# Operador !=
El operador != evalúa si los valores son distintos. Ejemplo:

4 != 5

True

1 != 1

False
# Operador <
El operador < evalúa si el valor del lado izquierdo es menor que el valor del lado derecho. Ejemplo:

7 < 8

True
# Operador >
El operador > evalúa si el valor del lado izquierdo es mayor que el valor del lado derecho. Ejemplo:

5 > 9

False
# Operador <=
El operador <= evalúa si el valor del lado izquierdo es menor o igual que el valor del lado derecho. Ejemplo:

7 <= 3

False
# Operador >=
El operador >= evalúa si el valor del lado izquierdo es mayor o igual que el valor del lado derecho. Ejemplo:

4 >= 4

True
# Operadores Aritméticos.
Las cuatro operaciones fundamentales de la aritmética son la suma, la resta, la división y la multiplicación.

Al hacer operaciones en las que intervienen números enteros y decimales, el resultado es siempre decimal. En el caso de que el resultado no tenga parte decimal, Python escribe 0 como parte decimal para indicar que el resultado es un número decimal:

>> 6.2 * 4 = 24.8 4.2 * 4 = 16.8

Al sumar, restar o multiplicar números enteros, su resultado sera de igual forma un número entero.

>> 5 + 5 = 10 7 - 2 = 5 4 * 5 = 20

Al dividir números enteros, el resultado es siempre decimal, aunque sea un número entero. Cuando Python escribe un número decimal, lo escribe siempre con parte decimal, aunque se anula.

>> 10 / 5 = 2.0

>> 12 / 5 = 2.4

Dividir por cero genera un error:

>> 7 / 0

Traceback (most recent call last):

File "<pyshell#22>", line 1, in

Cuando aparecen varia operaciones en una sola ecuación, Python aplica la regla de prioridad de operaciones, primero realiza las multiplicaciones, luego las divisiones, seguido las sumas y finalmente las restas.

>> 4 + 2 * 6 + 3 = 19 10 + 8 / 4 - 7 = 5

