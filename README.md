# 🎮 Gravity Game

Gravity Game es un juego para dispositivos Android desarrollado en **Kotlin**, donde el jugador controla una bola utilizando el acelerómetro del teléfono. El objetivo es recoger los objetivos evitando los obstáculos para obtener la mayor puntuación posible.

## 📱 Características

- 🎯 Control mediante el acelerómetro del dispositivo.
- 🔵 Movimiento fluido de la bola.
- 🚧 Obstáculos distribuidos en el escenario.
- ⭐ Objetivos coleccionables.
- 🏆 Sistema de puntaje.
- 📍 Visualización de coordenadas X/Y del acelerómetro.
- 📖 Pantalla de inicio con instrucciones.
- 📳 Vibración al producirse colisiones.

---

## 📸 Capturas

Agrega aquí las imágenes del juego.

```text
screenshots/
│── inicio.png
│── juego.png
│── gameover.png
```

Ejemplo:

```md
## Pantalla de inicio

![Inicio](screenshots/inicio.png)

## Juego

![Juego](screenshots/juego.png)

## Game Over

![GameOver](screenshots/gameover.png)
```

---

## 🛠 Tecnologías utilizadas

- Kotlin
- Android SDK
- Android Studio
- Canvas API
- SensorManager
- Accelerometer
- View personalizada (Custom View)

---

## 📂 Estructura del proyecto

```
app/
│
├── MainActivity.kt
├── StartActivity.kt
├── GameView.kt
├── Ball.kt
├── Obstacle.kt
├── Target.kt
└── AndroidManifest.xml
```

---

## 🎮 Cómo jugar

1. Inicia la aplicación.
2. Presiona el botón **Jugar**.
3. Inclina el teléfono para mover la bola.
4. Recoge los objetivos verdes.
5. Evita los obstáculos.
6. Obtén la mayor puntuación posible.

---

## ▶ Requisitos

- Android 7.0 (API 24) o superior.
- Dispositivo con acelerómetro.
- Android Studio Hedgehog o superior.

---

## 🚀 Instalación

1. Clonar el repositorio.

```bash
git clone https://github.com/usuario/GravityGame.git
```

2. Abrir el proyecto con Android Studio.

3. Sincronizar Gradle.

4. Ejecutar la aplicación en un dispositivo físico con acelerómetro.

---

## 📖 Funcionalidades implementadas

### Nivel básico

- ✔ Cambio de color de la bola.
- ✔ Cambio de tamaño de la bola.
- ✔ Texto con instrucciones.
- ✔ Visualización de coordenadas X/Y.

### Nivel intermedio

- ✔ Obstáculos.
- ✔ Sistema de puntaje.
- ✔ Detección de colisiones.
- ✔ Pantalla de inicio.

---

## 👨‍💻 Autor

**Gabriel Escobar**

Escuela Politécnica Nacional

---
