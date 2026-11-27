# Robot bailarín · Práctica S11 de Informática Gráfica

**Autora:** Beatriz Chaves
**Asignatura:** Informática Gráfica, Grado en Ingeniería Informática (ULPGC), curso 2026/2027

Prototipo en three.js de un robot articulado que baila siguiendo una coreografía sincronizada con el ritmo de la música. Es la tarea de la semana 11 (animación) y reúne contenidos de las prácticas anteriores.

**Vídeo de demostración:** [enlace al vídeo](https://youtube.com/shorts/3Wub1CZugRo?feature=share)
**Código en CodeSandbox:** [enlace al sandbox](https://codesandbox.io/p/sandbox/d7stz8)

![Captura del robot bailarín](captura_robot.webm)

---

## Cómo usarlo

1. Abre el sandbox.
2. **Haz clic** en la pantalla para empezar el baile y la música.
3. Pulsa **r** para empezar a grabar y otra vez **r** para terminar. El vídeo se descarga en formato `.webm`.

Los parámetros principales están al principio de `index.js`:

| Parámetro | Para qué sirve |
|---|---|
| `AUTOR` | Texto del cartel de autoría que aparece en la escena |
| `AUDIO_FILE` | Ruta de la canción. Con `null`, el robot baila sin música |
| `BPM` | Tempo de la canción. Marca la duración de cada paso |
| `OFFSET_MS` | Retardo inicial, por si la canción tiene introducción |

---

## Descripción del trabajo

### La escena

- **Cámara fija** en vista 3/4 elevada, de modo que el baile se ve siempre desde el mismo ángulo.
- **Fondo** en degradado de melocotón a lavanda, pintado con un shader sobre una esfera que envuelve la escena.
- **Pista de baile** circular que se funde con el fondo en el borde. En cada pulso sale desde el centro una onda suave.
- **Iluminación** suave: luz de cielo (`HemisphereLight`), una luz principal cálida que proyecta sombras y una luz de relleno fría.
- **Cartel de autor** dentro de la propia escena, para que aparezca en el vídeo grabado.

### El robot

El robot es una **estructura articulada jerárquica** formada con pivotes (`Object3D`), igual que el brazo del `script_46` del guion. Cada articulación es un pivote del que cuelgan las piezas visibles:

```
raíz (cadera)
├── torso
│   ├── cabeza
│   ├── hombro izq. ── codo izq.
│   └── hombro der. ── codo der.
├── cadera izq. ── rodilla izq.
└── cadera der. ── rodilla der.
```

Así, al girar un hombro se mueve todo el brazo, y al girar el codo solo el antebrazo. Las piezas son esferas y cápsulas con colores pastel y acabado mate (`roughness: 0.9`). Los ojos y el piloto del pecho usan un shader propio que cambia lentamente de turquesa a rosa y late con el ritmo.

### La coreografía

La coreografía se construye con **tween.js**:

1. Cada **pose** es un objeto con los ángulos de las articulaciones (por ejemplo, `ARRIBA` sube los dos brazos).
2. Cada **paso** indica a qué pose ir, cuántos pulsos dura y con qué *easing*.
3. Para cada paso se crea un tween que interpola el estado actual del robot hasta la pose objetivo. Los tweens se encadenan con `.chain()` y el último enlaza con el primero, de modo que el baile se repite en bucle.

La duración de cada paso se calcula a partir de los BPM (`BEAT = 60000 / BPM`), así el robot se mueve al ritmo de la canción.

Pasos incluidos (32 pulsos, 16 s a 120 BPM):

- **Introducción**: reposo, brazos arriba, reposo.
- **El baile del robot**: brazos en "cactus", bajar un antebrazo y luego el otro, brazos al frente girando el cuerpo y golpes de cabeza. Usa el *easing* `Exponential.Out`, que arranca rápido y frena, para dar un aspecto mecánico.
- **Brazos en cruz**.
- **Disco**: brazo arriba e inclinación alternando lados, con *easing* `Back.Out`.
- **Sentadilla** con *easing* `Bounce.Out`. Al medir muslo y espinilla una unidad cada uno, al doblar 0,6 rad la cadera baja `2 − 2·cos(0,6) ≈ 0,35` y los pies se mantienen en el suelo.
- **Final**: brazos arriba con *easing* `Elastic.Out` y vuelta al reposo.

Además, en el bucle de animación la cabeza hace un pequeño cabeceo en cada pulso y el piloto del pecho se agranda con el golpe.

---

## Fuentes

- Guion de prácticas de Informática Gráfica (semanas 6 a 11), de Modesto Castrillón Santana: <https://github.com/otsedom/otsedom.github.io/tree/main/IG>. Se tomaron como base sobre todo `script_43_tween_record.js`, `script_44_tween_record_audio.js` y `script_46_articulada.js`.
- Documentación de three.js: <https://threejs.org/docs/>
- Guía de usuario de tween.js: <https://github.com/tweenjs/tween.js/blob/main/docs/user_guide.md>

---

## Uso de herramientas de IA

Para este trabajo he usado **Claude** (Anthropic) como asistente para:

- Proponer ideas de tarea que combinaran los contenidos de las semanas anteriores.
- Depurar el código: la estructura articulada, la coreografía con tween.js, los shaders y la iluminación.
- Resolver errores.
- Ajustar el aspecto visual (paleta, materiales mate e intensidad de las luces).
