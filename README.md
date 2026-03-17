# Práctica 3C - Bluetooth Low Energy (BLE) con ESP32

**Asignatura**: Microprocesadores y Sistemas Digitales  
**Universitat Politècnica de Catalunya (UPC)**  
**Curso académico**: 2025-2026

Proyecto realizado siguiendo la metodología de **desarrollo asistido por IA** (Claude.ai / similares), generación automática del informe técnico y evaluación iterativa por IA.

## Descripción del proyecto

Implementación de un **servidor BLE** en ESP32 que incluye:

- Lectura del valor ADC (GPIO36)
- Control del LED integrado (GPIO2) mediante escritura
- Notificaciones automáticas del valor ADC cada 1 segundo (con descriptor 0x2902)
- Característica de lectura con respuesta en formato **JSON**  
  (`{"adc":valor, "led":true/false, "uptime":segundos}`)

El desarrollo se ha realizado de forma iterativa utilizando inteligencia artificial para:

- Generación y depuración de código
- Redacción del informe técnico
- Evaluación académica del trabajo (nota iterativa)

## Características BLE implementadas

| Servicio UUID                              | Tipo          | Características                                                                 | Propiedades                     | UUID corta (ejemplo) |
|:-------------------------------------------|:--------------|:--------------------------------------------------------------------------------|:--------------------------------|:---------------------|
| 4fafc201-1fb5-459e-8fcc-c5c9c331914b      | Custom Service| ADC Value                                                                       | Read / Notify                   | —                    |
|                                            |               | LED Control                                                                     | Write                           | —                    |
|                                            |               | Sensor Data (JSON)                                                              | Read                            | —                    |

## Requisitos

### Hardware

- Placa ESP32 (cualquier variante con soporte BLE)
- Cable USB
- (Opcional) LED externo + resistencia 220 Ω

### Software

- **Arduino IDE** ≥ 2.x
- **ESP32 board support** instalado (versión recomendada: 2.0.17 o superior)
- **Librerías** utilizadas (incluidas en el core ESP32):
  - `BLEDevice.h`
  - `BLEServer.h`
  - `BLEUtils.h`
  - `BLE2902.h`
- Aplicación móvil para testing BLE:
  - **nRF Connect** (Nordic Semiconductor) — recomendada
  - Alternativas: LightBlue, BLE Scanner, nRF Toolbox

## Instrucciones de compilación y carga

1. Abrir **Arduino IDE**
2. Seleccionar la placa correcta:  
   `Herramientas → Placa → ESP32 Arduino → ESP32 Dev Module` (o la variante que uses)
3. Seleccionar el puerto serie correspondiente
4. Abrir el archivo:  
   `src/practica3C_BLE.ino`
5. Compilar (✓) y subir al ESP32 (→)
6. Abrir el **Monitor Serie** (115200 baudios) para ver mensajes de conexión/desconexión

## Cómo probar el servidor BLE

1. Encender la ESP32 → debería aparecer en la app como **ESP32-BLE-Lab3**
2. Conectar desde nRF Connect
3. Explorar el servicio custom
4. Leer la característica **ADC** (valor 0–4095)
5. Escribir `0x01` o `0x00` en la característica **LED**
6. Activar notificaciones en la característica ADC (debería recibir valores cada ~1 s)
7. Leer la característica **JSON** para obtener el paquete completo

## Estructura del repositorio

```text
practica3C-BLE-ESP32/
├── README.md
├── src/
│   └── practica3C_BLE.ino           # Código fuente final comentado
├── informe/
│   └── informe_vX.pdf               # Informe generado por IA (versión final)
├── capturas/
│   ├── nrf_connect_*.png            # Capturas de conexión, lectura y escritura
│   └── monitor_serie_*.png          # Mensajes de conexión/desconexión
└── prompts/
    └── prompts_usados.md            # Registro de prompts enviados a la IA
