
---

#  Proyecto: Cs50 Nim (IA que aprende a jugar a Nim)

##  Descripción

Este proyecto implementa una **Inteligencia Artificial que aprende a jugar al juego Nim** utilizando **aprendizaje por refuerzo (Q‑learning)**.  
La IA juega miles de partidas contra sí misma, ajustando sus valores Q para aprender qué acciones conducen a ganar.  
Después del entrenamiento, el usuario puede jugar contra la IA y comprobar cómo ha aprendido una estrategia óptima.

---

##  ¿Qué es Nim?

Nim es un juego matemático donde:

- Hay varias pilas de objetos.
- En cada turno, un jugador elige **una pila** y **retira uno o más objetos**.
- El jugador que retira el **último objeto** gana.

---

##  ¿Cómo aprende la IA?

La IA utiliza **Q-learning**, un método de aprendizaje por refuerzo donde:

- Cada estado del juego (las pilas) se representa como una tupla.
- Cada acción posible (quitar j objetos de la pila i) tiene un valor Q.
- La IA actualiza sus valores Q según:
  - Recompensas inmediatas (ganar o perder)
  - Recompensas futuras estimadas

La fórmula usada es:

\[
Q(s,a) \leftarrow Q(s,a) + \alpha \left[ (r + \max_{a'} Q(s',a')) - Q(s,a) \right]
\]

---

##  Estructura del proyecto

```
nim/
│── nim.py        # Lógica del juego y la IA
│── play.py       # Entrenamiento y partida contra la IA
│── README.md     # Documentación del proyecto
```

---

##  Cómo ejecutar el proyecto

### 1. Entrenar la IA y jugar
En la terminal:

```
python3 play.py
```

El programa:

1. Entrena la IA jugando 10.000 partidas contra sí misma.
2. Muestra “Done training”.
3. Comienza una partida contra el usuario.

---

##  Ejemplo de ejecución

```
Playing training game 10000
Done training

Piles:
Pile 0: 1
Pile 1: 3
Pile 2: 5
Pile 3: 7

AI's Turn
AI chose to take 1 from pile 2.

Your Turn
Choose Pile:
```

El usuario introduce:

- Número de pila
- Cantidad a retirar

---

##  Parámetros de aprendizaje

- **alpha = 0.5** → tasa de aprendizaje  
- **epsilon = 0.1** → probabilidad de explorar acciones aleatorias  
- **n = 10000** → número de partidas de entrenamiento  

Puedes modificar estos valores en `play.py`.

---

##  Resultados

Tras suficiente entrenamiento, la IA:

- Aprende a jugar de forma óptima.
- Toma decisiones basadas en valores Q aprendidos.
- Es capaz de ganar consistentemente si el usuario comete errores.

---

##  Resultados de Evaluación

El proyecto fue verificado utilizando las herramientas oficiales de CS50:

check50: 14/14  
Todos los casos de prueba fueron superados correctamente, confirmando que la implementación del juego Nim, la IA basada en Q‑learning y la interacción con el usuario funcionan según lo esperado.

style50: 1.00  
El código cumple completamente con las normas de estilo de CS50, demostrando claridad, buena organización y consistencia en la estructura del programa.

---

##  Autor

Proyecto realizado por **Zene** para **CS50’s Introduction to Artificial Intelligence with Python**.

---

