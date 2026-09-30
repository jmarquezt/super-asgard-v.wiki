# 3.9 Llamadas al sistema

En esta sección se listan las operaciones especiales del sistema, el manejo de excepciones y el control de entrada/salida.

## IAR — registro especial implícito

El IAR (Interrupt Address Register) es un registro especial de 32 bits que escribe automáticamente el procesador. Al producirse una excepción guarda la dirección de la instrucción que la ha provocado, y es la dirección que utiliza RFE para continuar la ejecución. Al ejecutar un TRAP guarda la dirección de la instrucción siguiente al TRAP (PC+4).

El Listado 3.92 presenta un ejemplo de uso del registro especial `IAR`.

```asm
DIV R3, R1, R2   ; si R2 = 0: IAR <- PC de esta DIV
                 ; y salta al manejador __divzero_handler
```

*Listado 3.92: IAR*

**Notas:** El IAR se muestra en el panel de registros (banco de enteros, al final). Ninguna instrucción de usuario puede escribirlo. Se reinicia a 0 cuando el procesador se reinicia.

## RFE

`RFE`

Retorna de un manejador de excepciones. Carga en el PC la dirección guardada en el IAR más 4 (PC ← IAR + 4), borra el registro de causa de la excepción y vacía las instrucciones captadas especulativamente tras RFE. Como el IAR contiene la dirección de la instrucción que provocó la excepción, la ejecución continúa en la instrucción siguiente a ella.

El Listado 3.93 presenta un ejemplo de construcción de la instrucción `RFE`.

```asm
__divzero_handler:   ; se llega aqui si una DIV divide por 0
ADDI R3, R0, #0      ; tratamiento: deja el resultado a 0
RFE                  ; PC <- IAR+4: continua tras la DIV
```

*Listado 3.93: RFE*

**Notas:** RFE es una instrucción de tipo J sin operandos. La instrucción que provocó la excepción no se vuelve a ejecutar. Los TRAP no pasan por ningún manejador (el simulador los ejecuta directamente), por lo que no es necesario usar RFE tras un TRAP.

## TRAP 0 — exit

Finaliza la ejecución del programa. El simulador detiene el pipeline y marca la ejecución como terminada.

El Listado 3.94 presenta un ejemplo de construcción de la instrucción `TRAP 0`.

```asm
TRAP 0
```

*Listado 3.94: TRAP 0*

## TRAP 1 — open

Apertura de fichero (no soportada en este simulador). Devuelve siempre −1 en R1.

El Listado 3.95 presenta un ejemplo de construcción de la instrucción `TRAP 1`.

```asm
TRAP 1
```

*Listado 3.95: TRAP 1*

**Notas:** No implementada. Devuelve −1 para indicar error.

## TRAP 2 — close

Cierre de fichero (no soportado en este simulador). Devuelve siempre −1 en R1.

El Listado 3.96 presenta un ejemplo de construcción de la instrucción `TRAP 2`.

```asm
TRAP 2
```

*Listado 3.96: TRAP 2*

## TRAP 3 — read

Lee una línea de texto desde la entrada estándar (stdin). R14 debe apuntar a un bloque de parámetros: MEM[R14+0] (word) descriptor de fichero (0=stdin); MEM[R14+4] (word) dirección del buffer destino; MEM[R14+8] (word) tamaño del buffer en bytes. La línea leída incluye el salto de línea final y se termina con un byte nulo, por lo que se guardan como máximo (tamaño − 1) caracteres; si la línea es más larga, se trunca. Al terminar, R1 contiene el número de caracteres guardados (sin contar el nulo). Solo se admite el descriptor 0 (stdin); con cualquier otro valor, R1 recibe −1.

**Operandos:** R14: Dirección del bloque de parámetros en memoria de datos.

El Listado 3.97 presenta un ejemplo de construcción de la instrucción `TRAP 3`.

```asm
.data
LeerBuf: .space 80
LeerPar: .word 0, LeerBuf, 80
.text
ADDI R14, R0, LeerPar
TRAP 3
```

*Listado 3.97: TRAP 3*

**Notas:** La ejecución se pausa hasta que el usuario introduce texto en la consola. El simulador muestra un aviso de entrada en la propia consola.

## TRAP 4 — write

Escribe bytes en stdout o stderr. Bloque de parámetros: MEM[R14+0] descriptor (1=stdout, 2=stderr); MEM[R14+4] dirección del buffer origen; MEM[R14+8] número de bytes a escribir. Escribe exactamente ese número de bytes, sin detenerse en un byte nulo, por lo que en una cadena `.asciiz` hay que indicar su longitud sin contar el nulo. Al terminar, R1 contiene el número de bytes escritos (−1 si el descriptor no es válido).

**Operandos:** R14: Dirección del bloque de parámetros en memoria de datos.

El Listado 3.98 presenta un ejemplo de construcción de la instrucción `TRAP 4`.

```asm
.data
Msg:     .asciiz "Hola"
.align 2
EscrPar: .word 1, Msg, 4   ; 4 = longitud de "Hola"
.text
ADDI R14, R0, EscrPar
TRAP 4
```

*Listado 3.98: TRAP 4*

## TRAP 5 — printf

Imprime en stdout con formato estilo printf. Bloque de parámetros: MEM[R14+0] dirección de la cadena de formato (`.asciiz`); MEM[R14+4], MEM[R14+8]… argumentos según especificador (`%d`/`%i` entero con signo, `%u` sin signo, `%x`/`%X` hexadecimal, `%f`/`%g`/`%e` double, `%s` cadena, `%c` carácter y `%%` para escribir el símbolo %). Al terminar, R1 contiene el número de caracteres escritos.

**Operandos:** R14: Dirección del bloque de parámetros en memoria de datos.

El Listado 3.99 presenta un ejemplo de construcción de la instrucción `TRAP 5`.

```asm
.data
Fmt:  .asciiz "Factorial = %g"
.align 2
Par:  .word Fmt
Val:  .space 8
.text
SD Val, F2
ADDI R14, R0, Par
TRAP 5
```

*Listado 3.99: TRAP 5*

**Notas:** Los argumentos float/double (%f, %g, %e) deben guardarse como double (8 bytes, alineados a 4). Los enteros como word (4 bytes). Las cadenas como dirección word.

## TRAP 6 — parada inmediata

Detiene inmediatamente la ejecución del programa, descartando las instrucciones posteriores y sin modificar R1 ni ningún otro registro, de forma que el estado de la máquina queda tal y como estaba al llegar al TRAP. Es la instrucción que contiene el manejador por defecto (`__default_handler`, en la dirección 0x60), al que saltan todas las excepciones para las que el usuario no ha definido un manejador propio.

El Listado 3.100 presenta un ejemplo de construcción de la instrucción `TRAP 6`.

```asm
TRAP 6           ; detiene el procesador de inmediato
```

*Listado 3.100: TRAP 6*

**Notas:** A diferencia de TRAP 0, que finaliza el programa de forma ordenada, TRAP 6 es una parada de emergencia. No escribe nada en la consola: el motivo de la parada se muestra en el “Log de eventos”. Los códigos de TRAP válidos son del 0 al 6.

---

← [3.8 Directivas](Catalogo-Directivas) · [Índice](Home)
