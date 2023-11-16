**Consulta Programación Funcional y Reactiva**

Objetivos:

- Aplicar los conocimientos sobre funciones de orden superior.

- Enviar una función como parámetro


Uno de los métodos de integración numérica se denomina como Simpson 1/3.En análisis numérico, la regla o método de Simpson (nombrada así en honor de Thomas Simpson) y a veces llamada regla de Kepler es un método de integración numérica que se utiliza para obtener la aproximación de la integral. El método establece lo siguiente: 

<p>$$ \int_{a}^{b} f(x) \, dx \approx \frac{b - a}{6} \left[f(a) + 4f(\bar{x}) + f(b)\right] $$</p>


**1. f(x) es llamado el integrando**

**2. a = es el límite inferior de integración**

**3. b = es el límite superior de integración**

En donde **<p>x = (a + b)/2</p>**

Un claro ejemplo seria:

**∫<sub>3</sub> <sup>5</sup> (-x<sup>2</sup> + 8x - 12)dx ≈ 7.33</p>**

Sabiendo todo esto, el trabajo a desarrollar seria el siguiente:

Crear una función con nombre (integral) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:

1. El tipo de dato que devolverá la función integración

2. ¿Cuáles son los parámetros que recibe la función?

**PARTE 1: CREACION DE LAS FUNCIONES**

```scala
// Funcion integral(por metodo Simpson)
def integral(f: Double => Double, a: Double, b: Double): Double = {
  (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
}

// Función para calcular el error
def calcularError(x: Double, y: Double): Double = {
  math.abs(x - y)
}
```


**PARTE 2: RESOLUCION DE EJERCICIOS**

**EJERCICIO 1**

```scala
// Ejercicio 1:
val f: Double => Double = x => -(x * x) + 8 * x - 12
val resultado = integral(f, 3, 5)
val error = calcularError(7.33, resultado)
```

**EJERCICIO 2**

```scala
//Ejercicio 2:
val f2: Double => Double = x => 3 * (x * x)
val resultado2 = integral(f2, 0, 2)
val error2 = calcularError(8.0, resultado2)
```

**EJERCICIO 3**

```scala
//Ejercicio 3:
val f3: Double => Double = x => x + 2 * (x * x) - (x * x * x) + 5 * (x * x * x * x)
val resultado3 = integral(f3, -1.0, 1.0)
val error3 = calcularError(3.333, resultado3)
```

**EJERCICIO 4**

```scala
//Ejercicio 4:
val f4: Double => Double = x => (2 * x + 1) / (x * x + x)
val resultado4 = integral(f4, 1.0, 2.0)
val error4 = calcularError(1.09861, resultado4)
```

**EJERCICIO 5**

```scala
//Ejercicio 5:
val fExponencial: Double => Double = x => math.pow(math.E,x)
val resultado5 = integral(fExponencial, 0.0, 1.0)
val errorExponencial = calcularError(1.71828, resultado5)
```

**EJERCICIO 6**

```scala
//Ejercicio 6:
import scala.math.sqrt
val f6: Double => Double = x => 1.0 / (sqrt(x) - 1)
val resultado6 = integral(f6, 2.0,3.0)
val error6 = calcularError(0.828427, resultado6)
```

**EJERCICIO 7**

```scala
//Ejercicio 7:
val f7: Double => Double = x => 1.0 / (1 + x * x)
val resultado7 = integral(f7, 0.0, 1.0)
val error7 = calcularError(0.785398, resultado7)
```