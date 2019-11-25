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

