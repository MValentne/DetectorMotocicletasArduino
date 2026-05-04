# Contexto del Proyecto Arduino

## Descripción general
<!-- Qué hace el proyecto y para qué sirve -->
Este proyecto consiste en...

## Objetivo principal
<!-- Una sola oración clara y específica -->
Lograr que...

---

## Hardware

### Microcontrolador
- **Modelo:** Arduino Uno R3 / Nano / Mega / ESP32 (especificar)
- **Cantidad:** 1

### Componentes
| Componente         | Modelo / Especificación | Cantidad |
|--------------------|-------------------------|----------|
| Sensor de X        | HC-SR04 / PIR / DHT11   | 1        |
| Actuador de Y      | Servo SG90 / Relé 5V    | 1        |
| Indicadores        | LED rojo, verde, azul   | 3        |
| Pantalla           | LCD 16x2 I2C            | 1        |

### Pines ocupados
| Pin | Uso actual       |
|-----|------------------|
| D2  | Sensor PIR       |
| D9  | Servo PWM        |
| A0  | Potenciómetro    |

### Alimentación
- Fuente: USB / Batería 9V / Fuente externa (especificar)

---

## Entorno de desarrollo

- **IDE:** Arduino IDE 2.x / PlatformIO + VS Code
- **Sistema operativo:** Linux Mint / Windows / macOS
- **Librerías instaladas:**
  - `Servo.h`
  - `LiquidCrystal_I2C`
  - _(agregar las que correspondan)_

---

## Estado actual del proyecto

- [ ] Código base inexistente (partir de cero)
- [ ] Lectura del sensor funcionando
- [ ] Lógica principal pendiente
- [ ] Error específico: _(pegar mensaje del compilador o del monitor serie acá)_

```cpp
// Pegar acá el código actual si existe
void loop() {

}
```

---

## Restricciones y consideraciones

- **Memoria:** Cuidar el uso de RAM (Uno tiene 2KB)
- **Tiempo real:** El sistema debe responder en menos de X ms
- **Pines limitados:** No usar D0 y D1 (reservados para Serial)
- **Otros:** _(agregar lo que aplique)_

---

## Mi nivel de experiencia

- Manejo básico/intermedio/avanzado de C/C++
- Familiarizado con: punteros, structs, interrupciones, I2C, SPI _(marcar lo que aplica)_
- No manejo aún: _(lo que querés que te expliquen con más detalle)_

---

## Lo que necesito como output

- [ ] Código completo y funcional
- [ ] Solo la función específica de X
- [ ] Explicación del concepto antes del código
- [ ] Revisión y corrección de mi código
- [ ] Diagrama de conexiones en texto/ASCII
- [ ] Otro: _(especificar)_

---

## Notas adicionales
<!-- Cualquier cosa relevante que no entre en las categorías anteriores -->
