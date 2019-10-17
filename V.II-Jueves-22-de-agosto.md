Se realizó el segundo quiz del semestre.

# Análisis de algorítmos

Un algorítmo es un conjunto finito de instrucciones precisas para resolver un problema (Es decir, es efectivo).

Características:
* Preciso
* Finito
* I/O
* Efectivo
* Determinístico (Un único input tiene un solo otuput)

¿Efectivo o eficiente?

-> Efectividad: Lograr hacer un trabajo.

-> Eficiencia: Hacer un trabajo de la manera más optima.

## Representación de un algorítmo

* Lenguaje formal
* Lenguaje natural
* Pseudocódigo
* Diagrama de flujo (el mejor para entender)

## ¿Qué es análisis de algorítmos?

Metodología para estimar el consumo de recursos.

### Nociones tempranas:

Charles Babbage (1860)
![](https://www.azquotes.com/picture-quotes/quote-as-soon-as-an-analytical-engine-exists-it-will-necessarily-guide-the-future-course-of-charles-babbage-65-39-15.jpg)

Alan Turing
![](https://www.thefamouspeople.com/profiles/images/alan-turing-1.jpg)
(Es conveniente tener una medida de la cantidad de trabajo involucrado).

## ¿Por qué analisamos algorítmos?
- Para saber si sirve para ser usado ene otras aplicaciones.
- Se suelen comparar algorítmos para un mismo fin.
- Predecir rendimiento, afinar parámetros, comparar algorítmos.
- Mejorar entendimiento y mejorar el algorítmo.

## Factores que afectan el tiempo de corrida

- Sistema computacional (CPU, Memoria, Disco duro)
- Compilador
- Lenguaje de programación
- OS
- Desarrollador
- Tamaño del input
- Otras aplicaciones ejecutandose

## ¿Cómo determinamos si un algorítmo es "bueno"? ¿cómo comparamos dos algorítmos?

- Tiempo (CPU): ¿Cuánto durará una implementación de un algorítmo en partícular en una PC en particular?
- Espacio (Disco/Memoria) ¿Cuánto consume?
- Perifericos
- Cualquier recurso del PC

### Existen tres modelos
- Empírico: Benchmark
- Simulación: Data simulada/casos de prueba
- Analítico: Modelo matemático (tiempo y espacio)

## Complejidad computacional

- Complejidad en tiempo (Enfoque del curso)
- Complejidad en espacio

## Complejidad en tiempo

- Clasificar la cantidad de tiempo que toma el algorítmo.
- Representa el algorítmo en función del tamaño del input.
- Focus en operaciones primitivas.
- La complejidad en tiempo es estimada mediante el conteo de instrucciones elementales.
- Analiza la taza de crecimiento de la función.