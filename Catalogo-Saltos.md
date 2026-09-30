# 3.6 Saltos y bifurcaciones

En esta sección se listan las operaciones de salto condicionales (bifurcaciones) e incondicionales.

## BEQZ

`BEQZ Rs, label`

Salta a la etiqueta si Rs es igual a 0 (Branch if Equal to Zero).

**Operandos:**

- `Rs`: Registro a comparar con 0.
- `label`: etiqueta destino, solo de `.text` (no se permiten etiquetas de `.data`).

El Listado 3.59 presenta un ejemplo de construcción de la instrucción `BEQZ`.

```asm
BEQZ R1, fin     ; si R1 == 0, salta a la etiqueta "fin"
```

*Listado 3.59: BEQZ*

**Notas:** La etiqueta debe estar definida en la sección `.text`. El ensamblador la resuelve a la dirección absoluta de la instrucción destino, codificada como número de palabra (dirección / 4) en el campo de 16 bits; no es un desplazamiento relativo al PC. Lo mismo se aplica al resto de saltos condicionales.

## BNEZ

`BNEZ Rs, label`

Salta si Rs es distinto de 0 (Branch if Not Equal to Zero).

**Operandos:**

- `Rs`: Registro a comparar con 0.
- `label`: Etiqueta destino, solo de `.text`.

El Listado 3.60 presenta un ejemplo de construcción de la instrucción `BNEZ`.

```asm
BNEZ R1, bucle
```

*Listado 3.60: BNEZ*

**Notas:** Solo se permiten etiquetas de la sección de código (`.text`).

## BGTZ

`BGTZ Rs, label`

Salta si Rs es mayor que 0, con signo (Branch if Greater Than Zero).

**Operandos:**

- `Rs`: Registro a comparar con 0.
- `label`: Etiqueta destino, solo de `.text`.

El Listado 3.61 presenta un ejemplo de construcción de la instrucción `BGTZ`.

```asm
BGTZ R2, positivo
```

*Listado 3.61: BGTZ*

**Notas:** Solo se permiten etiquetas de `.text`.

## BLTZ

`BLTZ Rs, label`

Salta si Rs es menor que 0, con signo (Branch if Less Than Zero).

**Operandos:**

- `Rs`: Registro a comparar con 0.
- `label`: Etiqueta destino, solo de `.text`.

El Listado 3.62 presenta un ejemplo de construcción de la instrucción `BLTZ`.

```asm
BLTZ R2, negativo
```

*Listado 3.62: BLTZ*

**Notas:** Solo se permiten etiquetas de `.text`.

## BFPT

`BFPT label`

Salta si el bit de condición de punto flotante (`fpConditionBit`) es 1. El bit lo fijan las instrucciones de comparación float (EQF, LTD, etc.).

**Operandos:** label: Etiqueta destino, solo de `.text`.

El Listado 3.63 presenta un ejemplo de construcción de la instrucción `BFPT`.

```asm
LED F0, F2
BFPT menor_igual
```

*Listado 3.63: BFPT*

**Notas:** Solo se permiten etiquetas de código (`.text`). El bit de condición es compartido con BFPF.

## BFPF

`BFPF label`

Salta si el bit de condición de punto flotante es 0. El bit lo fijan las instrucciones de comparación float (EQF, LTD, etc.).

**Operandos:** label: Etiqueta destino, solo de `.text`.

El Listado 3.64 presenta un ejemplo de construcción de la instrucción `BFPF`.

```asm
EQF F0, F2
BFPF no_igual
```

*Listado 3.64: BFPF*

**Notas:** Solo se permiten etiquetas de `.text`.

## J

`J label`

Salto incondicional. El PC se actualiza a la dirección de la etiqueta.

**Operandos:** label: Etiqueta destino, solo de `.text`.

El Listado 3.65 presenta un ejemplo de construcción de la instrucción `J`.

```asm
J bucle
```

*Listado 3.65: J*

**Notas:** Solo se permiten etiquetas de código (`.text`). El destino se codifica como dirección absoluta de palabra (dirección / 4) en el campo de 26 bits; no es un desplazamiento relativo al PC. Lo mismo se aplica a JAL.

## JAL

`JAL label`

Salto con enlace (Jump and Link). Guarda la dirección de retorno (PC+4) en R31 y salta a la etiqueta.

**Operandos:** label: Etiqueta destino, solo de `.text`.

El Listado 3.66 presenta un ejemplo de construcción de la instrucción `JAL`.

```asm
JAL miFuncion   ; R31 = PC+4; PC = miFuncion
```

*Listado 3.66: JAL*

**Notas:** R31 es el registro de retorno por convención en ASG. Solo se permiten etiquetas de código (`.text`).

## JR

`JR Rs`

Salto incondicional a la dirección contenida en el registro Rs.

**Operandos:** Rs: Registro entero con la dirección destino.

El Listado 3.67 presenta un ejemplo de construcción de la instrucción `JR`.

```asm
JR R31           ; retorno de funcion
```

*Listado 3.67: JR*

**Notas:** No usa etiqueta: la dirección se toma del registro. Se usa típicamente para el retorno de subrutinas (JR R31).

## JALR

`JALR Rs`

Salto con enlace por registro. Guarda PC+4 en R31 y salta a la dirección contenida en Rs.

**Operandos:** Rs: Registro entero con la dirección destino.

El Listado 3.68 presenta un ejemplo de construcción de la instrucción `JALR`.

```asm
JALR R2          ; R31 <- PC+4, salta a la direccion de R2
```

*Listado 3.68: JALR*

**Notas:** No usa etiqueta: la dirección destino viene del registro Rs. El enlace se guarda siempre en R31 (igual que en `JAL`); no se puede indicar otro registro destino.

---

← [3.5 Acceso a memoria](Catalogo-Memoria) · [Índice](Home) · [3.7 Instrucciones vectoriales](Catalogo-Vectoriales) →
