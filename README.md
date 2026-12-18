<div align="center">

# 🏎️ Go-Kart RC — Impresión 3D + ESP32

### Un vehículo RC modular, educativo y hecho para experimentar

![Made with ESP32](https://img.shields.io/badge/Controlador-ESP32-e7352c?style=for-the-badge&logo=espressif&logoColor=white)
![3D Printed](https://img.shields.io/badge/Impresión-3D-blue?style=for-the-badge&logo=cults3d&logoColor=white)
![License](https://img.shields.io/badge/Licencia-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Estado-En%20desarrollo-yellow?style=for-the-badge)

</div>

---

## 🧩 Descripción del modelo 3D

Este proyecto consiste en un **carrito tipo Go-Kart RC** diseñado para ser impreso en 3D, enfocado en el **aprendizaje, la experimentación y el desarrollo de proyectos de robótica y electrónica**.

El vehículo utiliza un **motorreductor DC** para la tracción trasera y un **servomotor SG90** para el sistema de dirección, logrando un control sencillo pero preciso. Todo el sistema es controlado mediante una **ESP32**, lo que permite una gran flexibilidad para implementar control por **Bluetooth, WiFi, aplicaciones móviles o incluso control autónomo**.

El diseño busca un equilibrio entre **simplicidad, funcionalidad y realismo**, evitando piezas innecesarias y facilitando el ensamblaje, mantenimiento y futuras modificaciones.

<div align="center">
<img src="imagenes/gokart_terminado.jpeg" width="600" alt="Go-Karts terminados, verde y rojo">

*Los dos prototipos terminados — chasis verde #1 y chasis rojo — corriendo el mismo firmware.*

</div>

---

## ⚙️ Componentes principales

A continuación, cada pieza clave del proyecto y para qué se usó:

<table>
<tr>
<td width="220"><img src="imagenes/esp32.png" width="200" alt="ESP32 DevKit"></td>
<td>

### 🧠 ESP32 DevKit
El **cerebro del carrito**. Se encarga de crear la red WiFi propia (modo Access Point), servir la página web con el joystick táctil y generar las señales PWM que mueven el motor y el servo. Se eligió por su bajo costo, su WiFi integrado y la cantidad de pines PWM disponibles.

</td>
</tr>
<tr>
<td width="220"><img src="imagenes/driver_motor.png" width="200" alt="Módulo driver doble de motores"></td>
<td>

### 🔀 Módulo driver de motores (doble puente H)
Permite controlar el **sentido de giro y la velocidad** del motorreductor DC a partir de las señales de baja corriente que entrega la ESP32. La ESP32 no puede mover un motor directamente, así que este módulo actúa como intermediario de potencia entre el microcontrolador y el motor.

</td>
</tr>
<tr>
<td width="220"><img src="imagenes/motorreductor_tt.png" width="200" alt="Motorreductor TT amarillo"></td>
<td>

### 🔧 Motorreductor DC (TT)
Es el encargado de la **tracción trasera** del Go-Kart. Su caja reductora entrega el torque necesario para mover el chasis impreso en 3D a una velocidad controlable, en lugar de la velocidad demasiado alta de un motor DC sin reducción.

</td>
</tr>
<tr>
<td width="220"><img src="imagenes/servo_sg90.png" width="200" alt="Servo SG90"></td>
<td>

### 🕹️ Servomotor SG90
Controla la **dirección delantera** del carrito, tipo automóvil (no diferencial). Recibe una señal PWM directamente de la ESP32 y mueve el eje de dirección dentro de un rango limitado (60°–120°) para evitar forzar las piezas impresas.

</td>
</tr>
<tr>
<td width="220"><img src="imagenes/modulo_step_up.png" width="200" alt="Módulo elevador de voltaje"></td>
<td>

### ⚡ Módulo elevador/regulador de voltaje
Adapta el voltaje de la batería a los niveles que necesitan de forma estable la ESP32 y el resto de la electrónica, evitando caídas de tensión cuando el motor exige más corriente (por ejemplo, al arrancar o subir una rampa).

</td>
</tr>
<tr>
<td width="220"><img src="imagenes/bateria_18650.png" width="200" alt="Batería 18650"></td>
<td>

### 🔋 Batería 18650 (Li-ion)
Es la **fuente de energía** de todo el sistema. Se eligió por su buena relación peso/capacidad, ideal para mantener el chasis liviano sin sacrificar autonomía de manejo.

</td>
</tr>
</table>

---

## 🛠️ Características del diseño

- 📦 Diseño **modular y compacto**
- 🖨️ Fácil de imprimir — **sin geometrías complejas**
- 🧵 Ideal para **PLA o PETG**
- 🚗 Dirección **tipo automóvil** (no diferencial)
- 🎓 Enfoque **educativo y DIY**
- 🔧 Compatible con futuras mejoras: **sensores, cámara, encoders**, etc.

---

## 🎯 Objetivo del proyecto

Este modelo está pensado como:

- 📘 Proyecto educativo para aprender robótica y control
- 🧪 Plataforma base para experimentos con ESP32
- 🧑‍🏫 Kit didáctico para estudiantes o makers
- 🏗️ Base para personalización y mejoras mecánicas o electrónicas

---

## 🖨️ Parámetros de impresión 3D

| Parámetro | Valor |
|---|---|
| **Material** | PLA |
| **Altura de capa** | 0.2 mm |

### 🔩 Herrajes necesarios

| Cantidad | Pieza |
|---|---|
| 2 | Cojinetes 608RS |
| 10 | Tornillos M3x10mm |
| 8 | Tornillos M3x6mm |

---

## 🔌 Conexiones eléctricas

> ⚠️ **Regla de oro:** todos los módulos deben compartir el mismo **GND**. Si el motor o el servo no responden, lo primero que hay que revisar es que las tierras estén unidas.

### 📍 Pines de la ESP32

| Función | Pin ESP32 | Se conecta a |
|---|---|---|
| Motor – sentido adelante (`motorAPin`) | **GPIO 18** | Entrada **IN1 / A1** del driver de motores |
| Motor – sentido reversa (`motorBPin`) | **GPIO 19** | Entrada **IN2 / A2** del driver de motores |
| Servo de dirección (`servoPin`) | **GPIO 21** | Cable de **señal** del SG90 (naranja/amarillo) |
| Alimentación | **VIN (5V)** | Salida de 5V del módulo regulador |
| Tierra | **GND** | GND común |

### 🗺️ Diagrama general

```mermaid
flowchart LR
    BAT["🔋 Batería 18650"] --> REG["⚡ Módulo elevador/regulador<br/>(salida 5V)"]
    REG -- "5V" --> ESP["🧠 ESP32<br/>(VIN)"]
    REG -- "5V" --> SERVO["🕹️ Servo SG90<br/>(rojo)"]
    REG -- "5V" --> DRV["🔀 Driver de motores<br/>(alimentación)"]

    ESP -- "GPIO 18" --> DRV
    ESP -- "GPIO 19" --> DRV
    ESP -- "GPIO 21 (señal)" --> SERVO

    DRV -- "OUT1 / OUT2" --> MOTOR["🔧 Motorreductor TT"]
```

### 🔗 Conexión paso a paso

**1️⃣ Alimentación**
- Conecta la **batería 18650** a la entrada (IN+ / IN−) del módulo elevador/regulador.
- Ajusta la salida del módulo a **5V** *antes* de conectar nada más (mídela con un multímetro).
- Desde la salida de 5V, alimenta: el pin **VIN** de la ESP32, el cable **rojo** del servo y la alimentación del **driver de motores**.

**2️⃣ Tierras (GND)**
- Une en un mismo punto: GND de la batería/regulador, GND de la ESP32, GND del driver y cable **marrón/negro** del servo.

**3️⃣ Motor de tracción**
- Conecta los dos cables del motorreductor a las salidas **OUT1 y OUT2** (Motor A) del driver.
- Conecta **GPIO 18 → IN1** y **GPIO 19 → IN2**.
- Si tu módulo tiene pines de habilitación (EN / ENA), déjalos siempre en **HIGH** (puente puesto o conectados a 3.3V/5V), para que el control sea solo por PWM.

**4️⃣ Servo de dirección**
- **Señal** (naranja/amarillo) → **GPIO 21**
- **Rojo** → 5V
- **Marrón/negro** → GND

**5️⃣ Revisión final antes de encender**
- [ ] Ningún cable de 5V toca GND
- [ ] La polaridad de la batería es correcta
- [ ] El regulador está en 5V (no más)
- [ ] Todas las tierras están unidas

> 💡 **Tip:** agrega un capacitor de **470 µF – 1000 µF** entre 5V y GND cerca de la ESP32 y el servo. Evita reinicios de la ESP32 cuando el motor arranca o el servo se mueve de golpe.

> 📝 **Nota:** los nombres de los pines de entrada y salida (IN1/IN2, OUT1/OUT2, VM/VCC) cambian según el módulo de driver que uses. Revisa la serigrafía de tu placa y ajusta la conexión si es necesario.

---

## 💻 Cargar el código a la ESP32

### Requisitos

| Elemento | Detalle |
|---|---|
| **IDE** | Arduino IDE |
| **Núcleo ESP32** | `esp32` by Espressif Systems, versión **3.x** (el código usa `ledcAttach`, que no existe en 2.x) |
| **Placa** | `ESP32 Dev Module` |
| **Librería** | `WebSockets` by Markus Sattler (se instala desde el *Gestor de librerías*) |

`WiFi.h` y `WebServer.h` ya vienen incluidas con el núcleo de la ESP32.

### Pasos

1. Abre `GamePad_Digital_ESP32.ino` en el Arduino IDE.
2. Selecciona la placa **ESP32 Dev Module** y el puerto COM correspondiente.
3. Pulsa **Subir** (si no carga, mantén presionado el botón **BOOT** de la ESP32 mientras aparece *Connecting...*).
4. Abre el **Monitor Serie** a **115200 baudios**. Debe aparecer:

```
Listo!
192.168.4.1
```

---

## 📱 Cómo manejar el carrito

1. Enciende el carrito.
2. Desde tu celular, ve a los ajustes de WiFi y conéctate a la red:

| Dato | Valor |
|---|---|
| **Red (SSID)** | `ESP32-Car` |
| **Contraseña** | `12345678` |

3. Abre el navegador y entra a **`http://192.168.4.1`** (usa `http`, no `https`).
4. Aparecerá un **joystick táctil** en pantalla:

| Movimiento del joystick | Resultado |
|---|---|
| ⬆️ Arriba | Avanza (más arriba = más velocidad) |
| ⬇️ Abajo | Reversa |
| ⬅️ Izquierda / ➡️ Derecha | Dirección (servo entre 60° y 120°) |
| Soltar el joystick | El joystick vuelve al centro y el motor se detiene |

> 🏁 **¿Dos Go-Karts?** Para carreras entre dos carritos, cambia el `ssid` en el código de uno de ellos (por ejemplo `ESP32-Car-1` y `ESP32-Car-2`) y cada celular se conecta al suyo.

---

## 🔧 Ajustes rápidos en el código

| Si quieres... | Cambia esto |
|---|---|
| Cambiar el nombre o la contraseña de la red | `ssid` y `password` (la contraseña debe tener mínimo 8 caracteres) |
| Centrar mejor la dirección | `SERVO_CENTER` (valor por defecto: 90) |
| Más o menos giro de las ruedas | `SERVO_MIN` y `SERVO_MAX` (por defecto: 60 y 120) |
| Usar otros pines | `motorAPin`, `motorBPin`, `servoPin` |

---

## 🩺 Solución de problemas

| Problema | Posible causa y solución |
|---|---|
| No aparece la red `ESP32-Car` | Revisa la alimentación de 5V en la ESP32 y el Monitor Serie; reinicia la placa |
| Me conecto a la red pero la página no abre | Desactiva los datos móviles del celular y entra a `http://192.168.4.1` |
| El joystick se ve pero el carro no responde | Recarga la página; revisa que el WebSocket (puerto 81) esté conectado |
| El carro avanza al revés | Invierte los cables del motor (OUT1/OUT2) o intercambia GPIO 18 y 19 |
| La dirección gira al lado contrario | Invierte la señal del eje X: intercambia `SERVO_MIN` y `SERVO_MAX` en el `map` |
| El servo tiembla o la ESP32 se reinicia | Falta corriente: usa el capacitor recomendado, revisa la batería y las tierras |
| El motor no tiene fuerza | Batería baja o regulador sin capacidad de corriente suficiente |
| Error `ledcAttach was not declared` | Estás usando el núcleo ESP32 2.x; actualiza a la versión 3.x |

---

## 🚧 Mejoras futuras

- 🛑 **Parada de seguridad:** detener el motor automáticamente si se pierde la conexión WebSocket.
- 🔒 Cambiar la contraseña WiFi por defecto.
- 📷 Agregar cámara FPV.
- 📡 Control por Bluetooth o con un control físico (gamepad).
- 🔋 Medición de batería en la interfaz web.

---

<div align="center">

### 🤖 Hecho por makers, para makers

*Si este proyecto te sirvió, considera dejar una ⭐ en el repositorio.*

</div>
