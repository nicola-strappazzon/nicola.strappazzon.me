+++
aliases = ["/electronic/integrated-circuit/digital-electronics/"]
draft = true
title = 'Circuitos Integrados para la electrónica digital'
+++

## Registros

Se usan para almacenar temporalmente datos en paralelo o en serie.
	•	74HC595 → Registro de desplazamiento serie a paralelo (muy popular para controlar LEDs, displays).
	•	74HC165 → Registro de desplazamiento paralelo a serie.
	•	74HC173 / 74HC574 → Registros latch de 4 u 8 bits.

## Contadores

Generan secuencias de conteo binario o decimal.
	•	74HC161 / 74HC163 → Contadores binarios síncronos de 4 bits.
	•	74HC393 → Contador binario de 8 bits (dos de 4 bits en cascada).
	•	74HC4017 (CD4017 en CMOS) → Contador Johnson de década (muy usado en efectos de LEDs).

## Multiplexores / Demultiplexores

Permiten seleccionar o distribuir señales.
	•	74HC157 → Multiplexor 4 a 1 de 2 entradas.
	•	74HC153 → Multiplexor dual 4 a 1.
	•	74HC138 → Demultiplexor / decodificador 3 a 8.
	•	74HC139 → Demux 2 a 4 dual.

Los 74HC son mux/demux digitales (solo niveles lógicos).
Los 405x son mux/demux analógicos, dejan pasar señales continuas.

CD4051
CD4052
CD4053

## Flip-Flops

Elementos básicos de memoria de 1 bit.
	•	74HC74 → Flip-flop tipo D doble.
	•	74HC112 → Flip-flop tipo JK doble.
	•	74HC279 → Flip-flop tipo RS.

## Puertas lógicas

Los ladrillos más básicos.
	•	74HC00 → 4 compuertas NAND de 2 entradas.
	•	74HC04 → 6 inversores.
	•	74HC08 → 4 compuertas AND.
	•	74HC32 → 4 compuertas OR.
	•	74HC86 → 4 compuertas XOR.
