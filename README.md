<p align="center"><img src="docs/img/banner.svg" width="100%" alt="MIPS Processor with UART on FPGA"></p>

<p align="center"><img src="https://img.shields.io/badge/Year-2025-555"> <img src="https://img.shields.io/badge/VHDL-RTL-5e35b1"> <img src="https://img.shields.io/badge/Vivado-Zybo%20(xc7z010)-d32f2f"> <img src="https://img.shields.io/badge/MIPS-assembly-1f6feb"> <img src="https://img.shields.io/badge/PSoC-5LP%20bridge-orange"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

### Overview
This project adds a custom memory-mapped UART to a course-provided MIPS processor running on a Digilent Zybo board (Xilinx `xc7z010clg400-1`). The UART was designed from scratch in VHDL with a parametrizable baud-rate generator, receiver and transmitter finite-state machines, circular FIFOs in both directions, a transmit bridge and a flags register. The processor accesses it through memory-mapped registers at `0xFFFFC000`-`0xFFFFC003`. A MIPS assembly program echoes received characters in upper case. A PSoC 5LP provides a 3.3 V-safe USB-serial bridge to a PC terminal.


<p align="center"><img src="docs/img/uart-block-diagram.png" width="760" alt="Block diagram of the UART peripheral with FIFOs, control register and flags register"><br><sub>Block diagram of the UART peripheral with FIFOs, control register and flags register</sub></p>

### Highlights
- Custom UART in VHDL, 8N1 framing (1 start bit, 8 data bits, 1 stop bit, no parity), with independent transmit and receive paths.
- Circular FIFOs (8 registers, 7 usable entries) on TX and RX, with `full`/`empty` flags exposed to software; an eighth received byte is discarded rather than overwriting.
- Programmable baud rate through a 6-bit divisor plus a fixed 7-bit stage (divide by 128): roughly 6103.52 to 390625 bps from a 50 MHz clock. 9600 bps uses `FinalValue = 40` (about 9527 bps real, about 0.76 % theoretical error).
- Divisor updates are only accepted while both transmitter and receiver are idle; rising edges of the control bits are converted to one-cycle pulses so software can drive the peripheral with plain load/store instructions.
- MIPS integration: address decoder (`csUART`), read multiplexer, write process and a Clock Wizard (50 MHz) whose `locked` signal gates a global reset.
- Dedicated testbenches (divider, receiver, transmitter, FIFO, full UART, echo, MIPS + UART) and a PSoC 5LP USB-serial bridge for the PC link.

### System architecture
```mermaid
flowchart LR
  PC[PC terminal] <-->|USB| PSOC[PSoC 5LP bridge<br/>2 UART components]
  PSOC <-->|3.3 V, open-drain TX + pull-up| PINS[rx1 / tx1 pins]
  subgraph FPGA[Zybo FPGA]
    PINS <--> UART[UART peripheral<br/>FIFO TX / FIFO RX / baud divider / flags]
    CPU[MIPS core<br/>ROM + RAM + ALU] <-->|memory-mapped<br/>0xFFFFC000-3| UART
    CPU --> LED[LEDs 0xFFFF8000]
    SW[Switches / buttons 0xFFFFD000] --> CPU
    CLK[Clock Wizard 50 MHz] --> CPU
    CLK --> UART
  end
```

### Hardware
| Component | Role |
|---|---|
| Digilent Zybo (Zynq-7010, `xc7z010clg400-1`) | FPGA target; 125 MHz system clock input (8 ns constraint) |
| Clock Wizard IP (`clk_wiz_0`) | Generates the 50 MHz system clock and the `locked` signal used in the global reset |
| PSoC 5LP | USB-serial bridge between PC and FPGA (TX configured open-drain, drives low, with pull-up to 3.3 V) |
| Board LEDs, switches, buttons | MIPS parallel output (4 LEDs) and parallel input (4 switches + 4 buttons) |

UART register map (as used by `software/uart_echo_uppercase.asm`):

| Address | Access | Content |
|---|---|---|
| `0xFFFFC000` | write | control: bit 0 = TX write enable, bit 1 = RX read enable, bits 7:2 = baud `FinalValue` |
| `0xFFFFC001` | read | received byte |
| `0xFFFFC002` | write | byte to transmit |
| `0xFFFFC003` | read | flags (bit 0 = RX empty, bit 3 = TX full, plus FIFO status) |

### Repository layout
```
mips-uart/
  rtl/mips/         MIPS datapath, control, memories, I/O decoder (md_io.vhd, decodificador.vhd, mips.vhd modified for the UART)
  rtl/uart/         UART: frecDivisor, Reciever, Transmitter, FIFO, Transmitter_FIFO (bridge), Reciever_FIFO, UART, utilities
  rtl/ip/           clk_wiz_0.xci (Clock Wizard configuration)
  sim/              tb_mips_uart.vhd testbench
  constraints/      ZYBO_Master.xdc (Zybo pin and clock constraints)
  software/         uart_echo_uppercase.asm (MARS source) and programa.txt (machine code loaded into the ROM at synthesis)
uart-core/          standalone UART: RTL, testbenches, demo circuits (echo, LED), constraints
tools/psoc-usb-serial-bridge/   PSoC Creator project for the USB-serial bridge (main.c, TopDesign, project files)
docs/img/           block diagram, receiver and transmitter flow diagrams, bridge diagram
```

### Getting started
1. In Vivado, create a project for the Zybo board (`xc7z010clg400-1`).
2. Add all `.vhd` files in `mips-uart/rtl/mips` and `mips-uart/rtl/uart` as design sources, `mips-uart/rtl/ip/clk_wiz_0.xci` as IP, `mips-uart/constraints/ZYBO_Master.xdc` as constraints and `mips-uart/sim/tb_mips_uart.vhd` as simulation source. Top module: `mips`.
3. Keep `mips-uart/software/programa.txt` in the same folder as the sources (the ROM is initialized from it at synthesis; the file name is defined in `general.vhd`). Re-synthesize after changing the program.
4. To change the software, edit `uart_echo_uppercase.asm` in MARS (MIPS simulator), export the hexadecimal text and replace `programa.txt` (one instruction per line, no trailing blank line).
5. For the standalone UART, use `uart-core/` the same way (for example `UART`, `UART_echo` or `UART_led` as top level).
6. For the PC link, open `tools/psoc-usb-serial-bridge/PruebaUART.cydsn/PruebaUART.cyprj` in PSoC Creator 4.x, program the PSoC 5LP and use a serial terminal (e.g. PuTTY) on its USB-serial port.

### Results
<table>
<tr><td align="center" width="50%"><a href="docs/img/uart-rx-state-machine.png"><img src="docs/img/uart-rx-state-machine.png" width="440" alt="Receiver state machine: wait, start, data, stop"></a><br><sub>Receiver state machine: wait, start, data, stop</sub></td><td align="center" width="50%"><a href="docs/img/uart-tx-state-machine.png"><img src="docs/img/uart-tx-state-machine.png" width="440" alt="Transmitter state machine"></a><br><sub>Transmitter state machine</sub></td></tr>
<tr><td align="center" width="50%"><a href="docs/img/uart-block-diagram-final.png"><img src="docs/img/uart-block-diagram-final.png" width="440" alt="Final UART block diagram with control register and edge detectors"></a><br><sub>Final UART block diagram with control register and edge detectors</sub></td><td align="center" width="50%"><a href="docs/img/uart-frame-timing.png"><img src="docs/img/uart-frame-timing.png" width="440" alt="8-bit UART frame: start, data and stop bits"></a><br><sub>8-bit UART frame: start, data and stop bits</sub></td></tr>
<tr><td align="center" width="50%"><a href="docs/img/uart-baud-divisor.png"><img src="docs/img/uart-baud-divisor.png" width="440" alt="Baud-rate divisor: Final_Value per baud rate and error"></a><br><sub>Baud-rate divisor: Final_Value per baud rate and error</sub></td><td align="center" width="50%"><a href="docs/img/uart-tx-fifo-bridge.png"><img src="docs/img/uart-tx-fifo-bridge.png" width="260" alt="Transmitter–FIFO bridge logic"></a><br><sub>Transmitter–FIFO bridge logic</sub></td></tr>
</table>
<p align="center"><i>Receiver and transmitter state machines. The receiver waits for a falling edge, samples at mid-bit and shifts in 8 bits; the transmitter emits a start bit, 8 data bits LSB first and a stop bit.</i></p>
<p align="center"><img src="docs/img/mips-uart-integration-simulation.png" width="760" alt="End-to-end MIPS and UART integration simulation"></p>
<p align="center"><i>End-to-end MIPS/UART simulation showing the receive path, FIFO contents, baud divisor, receiver/transmitter states, and the echoed <code>0x55</code> byte.</i></p>
<p align="center"><img src="docs/img/usb-serial-bridge.png" width="520" alt="PC to PSoC to Zybo UART link"></p>
<p align="center"><i>USB-serial bridge: PC terminal, PSoC 5LP with two UART components, Zybo UART with a 3.3 V pull-up.</i></p>

The demo program configures 9600 bps, waits for a received byte, shows it on the LEDs, converts lowercase letters to uppercase (subtracting 32), waits until the TX FIFO is not full and sends the byte back; on a carriage return it also sends a line feed. The PSoC LED toggles on every transfer forwarded in either direction.

### Hardware photos
<table><tr>
<td align="center" width="33%"><img src="docs/img/photos/01-fpga-board-wired.jpg" width="280" alt="FPGA board"><br><sub>FPGA board</sub></td><td align="center" width="33%"><img src="docs/img/photos/03-scope-digital-pulses.jpg" width="280" alt="UART frames on the oscilloscope"><br><sub>UART frames on the oscilloscope</sub></td>
</tr></table>

### Team & credits
- UART design and implementation, MIPS integration, assembly software and PSoC bridge: Elías David Álvarez Martínez, Electronics Engineering, Universidad Católica "Nuestra Señora de la Asunción" (Paraguay), 2025.
- In an earlier course project, Elías Álvarez implemented a separate MIPS processor in VHDL. The files in this repository document the later UART integration project.
- Base MIPS core (datapath, control unit, memory and I/O modules, `ZYBO_Master.xdc`) was provided by Eng. Vicente González, PhD (as credited in the file headers), who supervised the work. The UART, the decoder extension, the `md_io.vhd` / `mips.vhd` integration changes, the assembly program and the PSoC project are the author's work.
- Reference video series used for the UART structure: Anas Salah Eddin, "UART Construction" (YouTube).

### License
MIT, see [LICENSE](LICENSE). Diagrams and figures are shared for reference.

---

## Español

### Descripción general
Este proyecto integra comunicación serie en un procesador MIPS descrito en VHDL que corre en una placa Digilent Zybo (Xilinx `xc7z010clg400-1`). El UART fue diseñado desde cero con un generador de baudios parametrizable, máquinas de estados del receptor y del transmisor, FIFOs circulares en ambos sentidos, un bridge de transmisión y un registro de banderas. El procesador accede a él mediante registros mapeados en memoria en `0xFFFFC000`-`0xFFFFC003`. Un programa en ensamblador MIPS devuelve en mayúsculas los caracteres recibidos. Un PSoC 5LP proporciona un puente USB-serie seguro a 3,3 V hacia una terminal en la PC.

<p align="center"><img src="docs/img/uart-block-diagram.png" width="760" alt="Diagrama de bloques del periférico UART con FIFOs, registro de control y registro de banderas"><br><sub>Diagrama de bloques del periférico UART con FIFOs, registro de control y registro de banderas</sub></p>

### Puntos destacados
- UART propio en VHDL, trama 8N1 (1 bit de inicio, 8 de datos, 1 de parada, sin paridad), con transmisión y recepción independientes.
- FIFOs circulares (8 registros, 7 útiles) en TX y RX, con banderas `full`/`empty` accesibles desde software; un octavo dato recibido se descarta en lugar de sobrescribir.
- Baudios programables con un divisor de 6 bits más una etapa fija de 7 bits (división por 128): aproximadamente 6103,52 a 390625 bps con reloj de 50 MHz. Para 9600 bps se usa `FinalValue = 40` (unos 9527 bps reales, error teórico cercano a 0,76 %).
- El divisor solo se actualiza con transmisor y receptor inactivos; los flancos de subida de los bits de control se convierten en pulsos de un ciclo para manejar el periférico con instrucciones load/store comunes.
- Integración con el MIPS: decodificador de direcciones (`csUART`), multiplexor de lectura, proceso de escritura y Clock Wizard (50 MHz) cuya señal `locked` controla un reset global.
- Testbenches dedicados (divisor, receptor, transmisor, FIFO, UART completo, eco, MIPS + UART) y un puente USB-serie con PSoC 5LP para el enlace con la PC.

### Arquitectura del sistema
```mermaid
flowchart LR
  PC[Terminal de PC] <-->|USB| PSOC[Puente PSoC 5LP<br/>2 componentes UART]
  PSOC <-->|3,3 V, TX open-drain + pull-up| PINS[Pines rx1 / tx1]
  subgraph FPGA[FPGA Zybo]
    PINS <--> UART[Periférico UART<br/>FIFO TX / FIFO RX / divisor de baudios / banderas]
    CPU[Núcleo MIPS<br/>ROM + RAM + ALU] <-->|mapeado en memoria<br/>0xFFFFC000-3| UART
    CPU --> LED[LEDs 0xFFFF8000]
    SW[Llaves / pulsadores 0xFFFFD000] --> CPU
    CLK[Clock Wizard 50 MHz] --> CPU
    CLK --> UART
  end
```

### Hardware
| Componente | Función |
|---|---|
| Digilent Zybo (Zynq-7010, `xc7z010clg400-1`) | FPGA de destino; entrada de reloj del sistema de 125 MHz (restricción de 8 ns) |
| IP Clock Wizard (`clk_wiz_0`) | Genera el reloj de 50 MHz y la señal `locked` del reset global |
| PSoC 5LP | Puente USB-serie entre PC y FPGA (TX en modo open-drain con pull-up a 3,3 V) |
| LEDs, llaves y pulsadores | Salida paralela (4 LEDs) y entrada paralela (4 llaves + 4 pulsadores) del MIPS |

Mapa de registros del UART (como se usa en `software/uart_echo_uppercase.asm`):

| Dirección | Acceso | Contenido |
|---|---|---|
| `0xFFFFC000` | escritura | control: bit 0 = habilitación de escritura TX, bit 1 = habilitación de lectura RX, bits 7:2 = `FinalValue` de baudios |
| `0xFFFFC001` | lectura | byte recibido |
| `0xFFFFC002` | escritura | byte a transmitir |
| `0xFFFFC003` | lectura | banderas (bit 0 = RX vacío, bit 3 = TX lleno, más el estado de las FIFOs) |

### Estructura del repositorio
```
mips-uart/
  rtl/mips/         Camino de datos, control, memorias y decodificador de E/S MIPS (md_io.vhd, decodificador.vhd, mips.vhd modificados para el UART)
  rtl/uart/         UART: frecDivisor, Reciever, Transmitter, FIFO, Transmitter_FIFO (puente), Reciever_FIFO, UART, utilidades
  rtl/ip/           clk_wiz_0.xci (configuración de Clock Wizard)
  sim/              Testbench tb_mips_uart.vhd
  constraints/      ZYBO_Master.xdc (restricciones de pines y reloj de Zybo)
  software/         uart_echo_uppercase.asm (fuente MARS) y programa.txt (código máquina cargado en la ROM durante la síntesis)
uart-core/          UART independiente: RTL, testbenches, circuitos de demostración (eco, LED), restricciones
tools/psoc-usb-serial-bridge/   Proyecto PSoC Creator para el puente USB-serie (main.c, TopDesign, archivos del proyecto)
docs/img/           Diagrama de bloques, diagramas de flujo del receptor y transmisor, diagrama del puente
```

### Primeros pasos
1. Crear un proyecto en Vivado para la Zybo (`xc7z010clg400-1`).
2. Agregar todos los archivos `.vhd` de `mips-uart/rtl/mips` y `mips-uart/rtl/uart` como fuentes de diseño, `mips-uart/rtl/ip/clk_wiz_0.xci` como IP, `mips-uart/constraints/ZYBO_Master.xdc` como restricciones y `mips-uart/sim/tb_mips_uart.vhd` como fuente de simulación. Módulo superior: `mips`.
3. Mantener `mips-uart/software/programa.txt` en la misma carpeta que las fuentes (la ROM se inicializa con él durante la síntesis; el nombre del archivo se define en `general.vhd`). Volver a sintetizar después de cambiar el programa.
4. Para modificar el software, editar `uart_echo_uppercase.asm` en MARS (simulador MIPS), exportar el texto hexadecimal y reemplazar `programa.txt` (una instrucción por línea, sin línea en blanco final).
5. Para el UART independiente, usar `uart-core/` de la misma manera (por ejemplo, `UART`, `UART_echo` o `UART_led` como nivel superior).
6. Para el enlace con la PC, abrir `tools/psoc-usb-serial-bridge/PruebaUART.cydsn/PruebaUART.cyprj` en PSoC Creator 4.x, programar el PSoC 5LP y usar una terminal serie (por ejemplo, PuTTY) en su puerto USB-serie.

### Resultados
<table>
<tr><td align="center" width="50%"><a href="docs/img/uart-rx-state-machine.png"><img src="docs/img/uart-rx-state-machine.png" width="440" alt="Máquina de estados del receptor: espera, inicio, datos, parada"></a><br><sub>Máquina de estados del receptor: espera, inicio, datos, parada</sub></td><td align="center" width="50%"><a href="docs/img/uart-tx-state-machine.png"><img src="docs/img/uart-tx-state-machine.png" width="440" alt="Máquina de estados del transmisor"></a><br><sub>Máquina de estados del transmisor</sub></td></tr>
<tr><td align="center" width="50%"><a href="docs/img/uart-block-diagram-final.png"><img src="docs/img/uart-block-diagram-final.png" width="440" alt="Diagrama de bloques final del UART con registro de control y detectores de flanco"></a><br><sub>Diagrama de bloques final del UART con registro de control y detectores de flanco</sub></td><td align="center" width="50%"><a href="docs/img/uart-frame-timing.png"><img src="docs/img/uart-frame-timing.png" width="440" alt="Trama UART de 8 bits: bits de inicio, datos y parada"></a><br><sub>Trama UART de 8 bits: bits de inicio, datos y parada</sub></td></tr>
<tr><td align="center" width="50%"><a href="docs/img/uart-baud-divisor.png"><img src="docs/img/uart-baud-divisor.png" width="440" alt="Divisor de baudios: Final_Value por velocidad y error"></a><br><sub>Divisor de baudios: Final_Value por velocidad y error</sub></td><td align="center" width="50%"><a href="docs/img/uart-tx-fifo-bridge.png"><img src="docs/img/uart-tx-fifo-bridge.png" width="260" alt="Lógica del puente transmisor-FIFO"></a><br><sub>Lógica del puente transmisor-FIFO</sub></td></tr>
</table>
<p align="center"><i>Máquinas de estados del receptor y transmisor. El receptor espera un flanco descendente, muestrea en la mitad del bit y desplaza 8 bits; el transmisor emite un bit de inicio, 8 bits de datos con LSB primero y un bit de parada.</i></p>
<p align="center"><img src="docs/img/mips-uart-integration-simulation.png" width="760" alt="Simulación integral de la integración MIPS y UART"></p>
<p align="center"><i>Simulación integral MIPS/UART que muestra la ruta de recepción, el contenido de la FIFO, el divisor de baudios, los estados del receptor/transmisor y el byte <code>0x55</code> devuelto por eco.</i></p>
<p align="center"><img src="docs/img/usb-serial-bridge.png" width="520" alt="Enlace UART PC a PSoC a Zybo"></p>
<p align="center"><i>Puente USB-serie: terminal de PC, PSoC 5LP con dos componentes UART y UART de Zybo con pull-up de 3,3 V.</i></p>

El programa de demostración configura 9600 bps, espera un byte recibido, lo muestra en los LED, convierte letras minúsculas en mayúsculas (restando 32), espera hasta que la FIFO TX no esté llena y devuelve el byte; ante un retorno de carro, también envía un salto de línea. El LED del PSoC cambia de estado con cada transferencia reenviada en cualquiera de los dos sentidos.

### Fotos del hardware
<table><tr>
<td align="center" width="33%"><img src="docs/img/photos/01-fpga-board-wired.jpg" width="280" alt="Placa FPGA"><br><sub>Placa FPGA</sub></td><td align="center" width="33%"><img src="docs/img/photos/03-scope-digital-pulses.jpg" width="280" alt="Tramas UART en el osciloscopio"><br><sub>Tramas UART en el osciloscopio</sub></td>
</tr></table>

### Equipo y créditos
- Diseño e implementación del UART, integración con el MIPS, software ensamblador y puente PSoC: Elías David Álvarez Martínez, Ingeniería Electrónica, Universidad Católica "Nuestra Señora de la Asunción" (Paraguay), 2025.
- En un trabajo anterior de la materia, Elías Álvarez implementó otro procesador MIPS en VHDL. Los archivos de este repositorio documentan la integración posterior del UART.
- El núcleo MIPS base (camino de datos, unidad de control, memoria y módulos de E/S, `ZYBO_Master.xdc`) fue provisto por el Ing. Vicente González, PhD (según los créditos de los encabezados de los archivos), quien supervisó el trabajo. El UART, la extensión del decodificador, los cambios de integración en `md_io.vhd` / `mips.vhd`, el programa ensamblador y el proyecto PSoC son trabajo del autor.
- Serie de videos de referencia para la estructura del UART: Anas Salah Eddin, "UART Construction" (YouTube).

### Licencia
MIT, ver [LICENSE](LICENSE). Los diagramas y figuras se comparten como referencia.
