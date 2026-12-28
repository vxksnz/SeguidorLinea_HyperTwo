# HyperTwo — Seguidor de línea

Robot seguidor de línea con turbina de succión (EDF), dos motores DC con reducción y una barra curva de 16 sensores infrarrojos. El hardware se compone de dos PCB diseñadas en KiCad y de piezas mecánicas modeladas en 3D.

![Placa principal](docs/img/placa_principal.png)

## Contenido

- [Estructura del repositorio](#estructura-del-repositorio)
- [PCB](#pcb)
  - [Placa principal](#placa-principal-seguidorcazador)
  - [Barra de sensores](#barra-de-sensores-barra_sensores)
  - [Conexión entre placas](#conexión-entre-placas)
  - [Fabricación](#fabricación)
- [3D](#3d)
- [Código](#código)
- [Licencia](#licencia)

## Estructura del repositorio

```text
.
├── 3D/                     Piezas mecánicas (Inventor y STEP)
├── Code/                   Firmware
├── PCB/
│   ├── SeguidorCazador/    Placa principal
│   └── Barra_Sensores/     Barra de sensores
└── docs/img/               Imágenes de este README
```

## PCB

Ambas placas son de 2 capas, FR4 de 1.6 mm con cobre de 35 µm. Los archivos se guardaron con KiCad 10.

### Placa principal (`SeguidorCazador`)

Hace de chasis del robot: aloja la electrónica, la turbina, los motores y los soportes de la barra de sensores. Mide aproximadamente 120 × 90 mm.

| Bloque | Componente | Función |
|---|---|---|
| Microcontrolador | STM32G431K8Tx (U2) | Control general, cristal externo de 16 MHz |
| Motores | 2 × BTN9990LV (IC1, IC2) | Medio puente por motor, con lectura de corriente |
| Turbina | ESC BLHeli_S (U4) | Control del motor brushless de la turbina |
| Regulador de 5 V | AP64501 (U1) | Convertidor buck desde la batería |
| Reguladores de 3.3 V | 2 × AP2112K-3.3 (U3, U6) | Uno para la lógica y otro para la barra de sensores |
| Indicadores | 2 × WS2812B (D1, D2) y 4 LED | LED RGB direccionables y testigos de alimentación |

Cada motor se conecta entre la salida de su medio puente y GND, por lo que **gira en un solo sentido**: el hardware no permite invertir la marcha.

#### Alimentación

```text
Batería (J3, XT30, 11.1 V)
  └─ SW1 ─ VCC ─┬─ IC1, IC2 (motores)
                ├─ U4 (ESC de la turbina)
                └─ U1 (buck) ─ 5 V ─┬─ D1, D2 (WS2812B)
                                    ├─ U3 ─ 3.3 V lógica
                                    └─ U6 ─ 3.3 V sensores
```

#### Conectores e interruptores

| Ref. | Tipo | Uso |
|---|---|---|
| J1 | Pines 1×4, 2.54 mm | Módulo de arranque: 1 `RDY`, 2 `GO`, 3 `GND`, 4 `3.3 V` |
| J2 | Pines 1×4, 2.54 mm | Programación SWD: 1 `GND`, 2 `SWDIO`, 3 `SWCLK`, 4 `SWO` |
| J3 | XT30 | Batería: 1 `GND`, 2 positivo |
| J4 | FFC de 8 vías, 0.5 mm | Barra de sensores |
| J8 | JST PH de 2 vías | Motor 1: 1 salida, 2 `GND` |
| J9 | JST PH de 2 vías | Motor 2: 1 salida, 2 `GND` |
| SW1 | Interruptor deslizante | Encendido general |
| SW2 | Interruptor deslizante | Selección de `BOOT0` (3.3 V o GND) |
| SW3 | Pulsador | Reset |

J5 y J6 son las huellas de montaje de los motores; no llevan señal.

#### Asignación de pines del microcontrolador

| Pin | Señal | Destino |
|---|---|---|
| PA0 | `ADC_MOTOR1` | Corriente del motor 1 |
| PA4 | `ADC_MOTOR2` | Corriente del motor 2 |
| PA8 | `PWM_MOTOR1` | Entrada IN de IC1 |
| PA9 | `PWM_MOTOR2` | Entrada IN de IC2 |
| PA5 | `GPIO_INH_MOTOR1` | Entrada INH de IC1 |
| PA7 | `GPIO_INH_MOTOR2` | Entrada INH de IC2 |
| PA2 | `PWM_TURBINA` | Señal del ESC |
| PA3 | `ADC_SENSORES` | Salida común del multiplexor |
| PA10 | `GPIO_MUX_EN` | Habilitación del multiplexor (activa en bajo) |
| PB4, PB5, PB6, PB7 | `GPIO_SEL_CH_0` a `GPIO_SEL_CH_3` | Selección de canal |
| PA6 | `PWM_NEOPIXEL` | Datos de los WS2812B |
| PA11, PA12 | `GPIO_RDY`, `GPIO_GO` | Módulo de arranque |
| PA13, PA14, PB3 | `SWDIO`, `SWCLK`, `SWO` | Programación y depuración |
| PF0, PF1 | `OSC_IN`, `OSC_OUT` | Cristal de 16 MHz |

### Barra de sensores (`Barra_Sensores`)

![Barra de sensores, cara inferior](docs/img/barra_sensores.png)

Placa curva de aproximadamente 118 × 31 mm con 16 sensores reflectivos QRE1113GR (U1 a U16) en la cara inferior, repartidos en arco sobre unos 97 mm. Un multiplexor CD74HC4067 (U17) los lleva a una sola línea.

- El sensor `Un` corresponde al canal `n − 1` del multiplexor: U1 es el canal 0 y U16 el canal 15.
- Cada LED infrarrojo lleva una resistencia de 100 Ω a 3.3 V, así que están siempre encendidos.
- Cada fototransistor tiene un condensador de 10 nF entre colector y 3.3 V, y 220 Ω en serie hacia el multiplexor. No hay resistencia de pull-up: es una topología de tipo RC, en la que se mide el tiempo de carga o descarga.
- Las ranuras de los extremos (J2, J3) coinciden con las de la placa principal (Z1, Z2) y permiten ajustar la posición.

### Conexión entre placas

Se unen con un cable plano FFC de 8 vías y paso de 0.5 mm. La numeración de los conectores está **invertida** entre placas: el pin 1 de una va al pin 8 de la otra.

| Señal | Placa principal (J4) | Barra (J1) |
|---|:---:|:---:|
| `ADC_SENSORES` | 1 | 8 |
| `GPIO_SEL_CH_3` | 2 | 7 |
| `GPIO_SEL_CH_2` | 3 | 6 |
| `GPIO_SEL_CH_1` | 4 | 5 |
| `GPIO_SEL_CH_0` | 5 | 4 |
| `GPIO_MUX_EN` | 6 | 3 |
| `3.3 V` | 7 | 2 |
| `GND` | 8 | 1 |

Antes de alimentar, comprueba con un multímetro que `GND` y `3.3 V` llegan a los pines correctos con el cable elegido.

### Fabricación

Cada proyecto tiene una carpeta `production/` con estos archivos:

| Archivo | Contenido |
|---|---|
| `<proyecto>.zip` | Gerbers y taladros |
| `bom.csv` | Lista de materiales |
| `positions.csv` | Posiciones para el montaje |
| `designators.csv` | Recuento de referencias |
| `netlist.ipc` | Netlist para prueba eléctrica |

La columna `LCSC Part #` del BOM está vacía; hay que completarla para pedir el montaje en JLCPCB.

Las huellas y los símbolos propios están en `PCB/SeguidorCazador/KicadLibraries/` y `PCB/Barra_Sensores/KiCadLibrary.pretty/`.

## 3D

Los archivos `.ipt` y `.iam` son de Autodesk Inventor 2026; los `.step` se abren en cualquier CAD.

| Archivo | Descripción |
|---|---|
| `3D/soporte turbina.iam` | Ensamble del soporte de la turbina |
| `3D/BaseTurbina.ipt` | Base del soporte |
| `3D/baseSuperior.ipt` | Parte superior del soporte |
| `3D/MoldeLLantas/CentroMoldeLlantas.step` | Molde de llantas: pieza central |
| `3D/MoldeLLantas/tapainfllantas.step` | Molde de llantas: tapa inferior |
| `3D/MoldeLLantas/tapasup.step` | Molde de llantas: tapa superior |
| `3D/Motores/MotorPlanetario5kRPM.step` | Motor con reductora planetaria |
| `3D/Motores/MotorConBase.step` | Motor con su base de montaje |
| `3D/OldVersions/` | Versiones anteriores del soporte |

El soporte se fija a la placa principal con tres tornillos alrededor del hueco de la turbina. En `PCB/SeguidorCazador/KicadLibraries/3d/` hay una copia en STEP del soporte (`soporte turbina.stp`) y el modelo de la turbina (`EDF64.step`).

## Código

Las pruebas (`Code/Pruebas/`) se hacen con una placa NUCLEO-F446RE, no con el STM32G431K8 de la placa principal.

<!-- Pendiente -->

## Licencia

Copyright © 2026 vxksnz. El hardware y el código tienen licencias distintas:

| Parte | Licencia | Texto completo |
|---|---|---|
| Hardware (`PCB/` y `3D/`) | `CERN-OHL-S-2.0` | [LICENSE](LICENSE) |
| Código (`Code/`) | `GPL-3.0-only` | [Code/LICENSE](Code/LICENSE) |

### Hardware

El diseño de hardware (`PCB/` y `3D/`) se publica bajo la licencia **CERN Open Hardware Licence Version 2 – Strongly Reciprocal** (`CERN-OHL-S-2.0`).

Puedes usar, modificar, fabricar y vender el diseño. Si distribuyes versiones modificadas o placas fabricadas, debes conservar los avisos y ofrecer el diseño completo bajo la misma licencia. Se entrega sin garantía.

Fuente del diseño: <https://github.com/vxksnz/SeguidorLinea_HyperTwo>

### Código

El código propio de `Code/` se publica bajo la **GNU General Public License v3.0**. Puedes usarlo, modificarlo y venderlo; si lo distribuyes, modificado o no, debes ofrecer el código fuente bajo la misma licencia. Se entrega sin garantía.

### Material de terceros

Estas licencias no cubren los modelos, bibliotecas y logotipos de terceros, que conservan sus propias condiciones. Esto incluye las bibliotecas HAL y CMSIS (carpetas `Drivers/`) y los archivos generados por STM32CubeMX, que mantienen los avisos de STMicroelectronics y Arm.
