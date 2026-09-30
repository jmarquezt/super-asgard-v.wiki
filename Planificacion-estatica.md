# 2.6 Planificación estática

## 2.6.1 Reordenamiento de instrucciones (Scheduling)

Esta técnica de reordenamiento busca minimizar los ciclos de parada (stall). Divide el código en bloques básicos (hasta una instrucción de salto) y analiza, por cada bloque básico, las dependencias de datos (RAW) y las latencias de las unidades para alterar el orden en el programa, haciendo que el procesador las ejecute más rápido sin cambiar el resultado final. El Listado 2.1 presenta un código con posibles optimizaciones y el mismo código optimizado tras aplicar reordenamiento.

```asm
LW      R1, 0(R2)      ; 1. Carga el dato de memoria en R1 (Supongamos que tarda 2 ciclos)
ADD     R3, R1, R4     ; 2. STALL: R1 no está listo. El procesador se detiene 1 ciclo.
LW      R5, 4(R2)      ; 3. Carga otro dato en R5
ADD     R6, R5, R7     ; 4. STALL: R5 no está listo. El procesador se detiene 1 ciclo.

; Optimizado
LW      R1, 0(R2)      ; 1. Inicia la carga de R1
LW      R5, 4(R2)      ; 2. Intercalada: Inicia la carga de R5 (Mientras R1 se procesa)
ADD     R3, R1, R4     ; 3. R1 ya está listo. No hay parada.
ADD     R6, R5, R7     ; 4. R5 ya está listo. No hay parada.
```
*Listado 2.1: Ejemplo de reordenamiento de instrucciones para optimizar un código.*

## 2.6.2 Desenrollado de bucles (Loop unrolling)

Esta técnica consiste en replicar el cuerpo de un bucle N veces. Esto reduce las instrucciones de salto, permitiendo además al planificador encontrar más instrucciones independientes para reordenar. Un factor de cuatro, por ejemplo, replica el cuerpo del bucle cuatro veces y modifica los incrementos de los punteros en cuatro. Esta técnica aumenta el paralelismo a costa de incrementar el tamaño del binario del programa. El Listado 2.2 muestra el código de un bucle optimizado.

```asm
;codigo original
.text
ADDI R1, R0, #10
LOOP: SUBI R1, R1, #1
BNEZ R1, LOOP

; bucle desenrollado
.text
ADDI R1, R0, #10
LOOP: SUBI R1, R1, #8
BNEZ R1, LOOP
```
*Listado 2.2: Ejemplo de desenrollado de bucle con factor 8.*

## 2.6.3 Renombrado estático de registros

Esta técnica trata de eliminar las dependencias WAR y WAW cambiando los registros usados por instrucciones dependientes por otros que estén libres, lo que permite a su vez al planificador mover instrucciones con mayor libertad. El Listado 2.3 muestra la aplicación de esta técnica a un código de ejemplo.

```asm
; Original (Riesgo WAR)
ADD R1, R2, R3
SUB R2, R4, R5   ; R2 se usa antes de escribirse

; Optimizado
ADD R1, R2, R3
SUB R10, R4, R5  ; Usa R10 en lugar de R2 para eliminar la dependencia
```
*Listado 2.3: Ejemplo de renombrado de registros.*

## 2.6.4 Relleno de slot de retardo

Esta técnica depende de que la arquitectura permita la ejecución de `Branch delay slot`. El planificador busca una instrucción útil después de un salto y la mueve a la posición inmediatamente posterior al salto, haciendo que esta instrucción se ejecute siempre independientemente de la resolución del salto. Si no hay una candidata segura, el planificador inserta una instrucción NOP.

---

← [Excepciones](Excepciones) · [Índice](Home) · [Ejemplos de código](Ejemplos-de-codigo) →
