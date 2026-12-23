# Placa de desarrollo STM32 con USB-C

PCB de 4 capas con un microcontrolador STM32F103C8T6, diseñada en KiCad 10 como prueba durante el Grado en Ingeniería Electrónica Industrial. Por Sergio Quesada, abril de 2026.

**Estado:** diseño completo, sin fabricar ni probar todavía.

![Cara superior de la placa, generada a partir de los gerbers](images/placa.png)

## Características

- **Tamaño:** 51 × 36 mm, con cuatro taladros M2.
- **Microcontrolador:** STM32F103C8T6 (LQFP-48) con cristal de 16 MHz.
- **USB-C:** datos USB 2.0, con protección ESD (USBLC6-2P6).
- **Alimentación:** 3,3 V desde el USB con un regulador AMS1117-3.3.
- **Conectores:** SWD, I2C, SPI, ADC y tres USART.
- **Otros:** selector de arranque (BOOT) y dos LED.

## Capas

| Capa | Uso |
|---|---|
| F.Cu | Señales y componentes |
| In1.Cu | Plano de masa |
| In2.Cu | Alimentación |
| B.Cu | Señales |

## Archivos

- `stm_blackpill.kicad_pro`, `.kicad_sch` y `.kicad_pcb`: proyecto, esquemático y placa. Requieren KiCad 10.
- `ibom.html`: lista de materiales interactiva. Descárgala y ábrela en el navegador.
- `manufacturing/`: gerbers, taladros, lista de materiales y posiciones de los componentes.
- `manufacturing/jlcpcb/`: lista de materiales y posiciones en el formato de JLCPCB.
