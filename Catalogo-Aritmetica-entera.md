# 3.1 Aritmética y lógica entera

En esta sección se listan las operaciones aritméticas y lógicas que operan con registros.

## ADD

`ADD Rd, Rs1, Rs2`

Suma aritmética de enteros con signo. Realiza la operación Rd = Rs1 + Rs2. El hardware detecta desbordamiento aritmético si el resultado no puede representarse en 32 bits con signo.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.1 presenta un ejemplo de construcción de la instrucción `ADD`.

```asm
ADD R3, R1, R2   ; R3 = R1 + R2
```

*Listado 3.1: ADD*

## ADDU

`ADDU Rd, Rs1, Rs2`

Suma aritmética de enteros sin signo. Rd = Rs1 + Rs2. A diferencia de ADD, esta instrucción no genera excepciones por desbordamiento (overflow); el resultado simplemente se trunca a 32 bits.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.2 presenta un ejemplo de construcción de la instrucción `ADDU`.

```asm
ADDU R3, R1, R2  ; Suma sin riesgo de excepcion
```

*Listado 3.2: ADDU*

## SUB

`SUB Rd, Rs1, Rs2`

Resta aritmética de enteros con signo. Rd = Rs1 - Rs2. Genera una excepción de ARITHMETIC_OVERFLOW si el resultado excede el rango de 32 bits.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.3 presenta un ejemplo de construcción de la instrucción `SUB`.

```asm
SUB R3, R5, R2   ; R3 = R5 - R2
```

*Listado 3.3: SUB*

## SUBU

`SUBU Rd, Rs1, Rs2`

Resta aritmética de enteros sin signo. Rd = Rs1 - Rs2. A diferencia de SUB, esta instrucción no genera excepciones por desbordamiento (overflow); el resultado simplemente se trunca a 32 bits.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.4 presenta un ejemplo de construcción de la instrucción `SUBU`.

```asm
SUBU R3, R5, R2   ; R3 = R5 - R2
```

*Listado 3.4: SUBU*

## MULT

`MULT Rd, Rs1, Rs2`

Multiplicación de enteros de 32 bits con signo. Esta operación por defecto tiene una latencia mayor, de 7 ciclos. Esta instrucción no genera excepciones por desbordamiento (overflow); el resultado simplemente se trunca a 32 bits.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.5 presenta un ejemplo de construcción de la instrucción `MULT`.

```asm
MULT R4, R2, R3  ; R4 = R2 * R3
```

*Listado 3.5: MULT*

## MULTU

`MULTU Rd, Rs1, Rs2`

Multiplicación de enteros sin signo. Esta operación por defecto tiene una latencia mayor, de 7 ciclos. Esta instrucción no genera excepciones por desbordamiento (overflow); el resultado simplemente se trunca a 32 bits.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.6 presenta un ejemplo de construcción de la instrucción `MULTU`.

```asm
MULTU R4, R2, R3  ; R4 = R2 * R3
```

*Listado 3.6: MULTU*

## DIV

`DIV Rd, Rs1, Rs2`

División entera con signo. Rd = Rs1 / Rs2. Es la operación entera más lenta, por defecto tiene una latencia de 24 ciclos.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.7 presenta un ejemplo de construcción de la instrucción `DIV`.

```asm
DIV R4, R6, R2   ; R4 = R6 / R2
```

*Listado 3.7: DIV*

**Notas:** Si el divisor (Rs2) es cero, se genera una excepción de DIVISION_BY_ZERO.

## DIVU

`DIVU Rd, Rs1, Rs2`

División entera sin signo. Rd = Rs1 / Rs2 tratando ambos operandos como valores sin signo de 32 bits. Es la operación entera más lenta, por defecto tiene una latencia de 24 ciclos.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.8 presenta un ejemplo de construcción de la instrucción `DIVU`.

```asm
DIVU R4, R6, R2  ; R4 = R6 / R2
```

*Listado 3.8: DIVU*

**Notas:** Si el divisor (Rs2) es cero, se lanza una excepción de DIVISION_BY_ZERO.

## AND

`AND Rd, Rs1, Rs2`

Operación lógica AND bit a bit.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.9 presenta un ejemplo de construcción de la instrucción `AND`.

```asm
AND R4, R1, R2   ; R4 = R1 & R2
```

*Listado 3.9: AND*

## OR

`OR Rd, Rs1, Rs2`

Operación lógica OR bit a bit.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.10 presenta un ejemplo de construcción de la instrucción `OR`.

```asm
OR R4, R1, R2    ; R4 = R1 | R2
```

*Listado 3.10: OR*

## XOR

`XOR Rd, Rs1, Rs2`

Operación lógica XOR (OR exclusiva) bit a bit.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Segundo operando fuente.

El Listado 3.11 presenta un ejemplo de construcción de la instrucción `XOR`.

```asm
XOR R4, R1, R2   ; R4 = R1 ^ R2
```

*Listado 3.11: XOR*

## SLL

`SLL Rd, Rs1, Rs2`

Desplazamiento lógico a la izquierda (Shift Left Logical). El número de posiciones se toma de los 5 bits bajos de Rs2.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Registro cuyos 5 bits bajos indican el número de posiciones a desplazar.

El Listado 3.12 presenta un ejemplo de construcción de la instrucción `SLL`.

```asm
SLL R4, R1, R2   ; R4 = R1 << R2
```

*Listado 3.12: SLL*

## SRL

`SRL Rd, Rs1, Rs2`

Desplazamiento lógico a la derecha (rellena con ceros).

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Registro cuyos 5 bits bajos indican el número de posiciones a desplazar.

El Listado 3.13 presenta un ejemplo de construcción de la instrucción `SRL`.

```asm
SRL R4, R1, R2   ; R4 = R1 >> R2
```

*Listado 3.13: SRL*

## SRA

`SRA Rd, Rs1, Rs2`

Desplazamiento aritmético a la derecha (mantiene el bit de signo).

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando fuente.
- `Rs2`: Registro cuyos 5 bits bajos indican el número de posiciones a desplazar.

El Listado 3.14 presenta un ejemplo de construcción de la instrucción `SRA`.

```asm
SRA R4, R1, R2
```

*Listado 3.14: SRA*

## NOP

`NOP`

No Operación. Instrucción nula que no altera el estado de los registros ni la memoria.

El Listado 3.15 presenta un ejemplo de construcción de la instrucción `NOP`.

```asm
NOP ; Relleno para slots de retardo o alineacion
```

*Listado 3.15: NOP*

**Notas:** Es fundamental en la planificación estática para rellenar huecos que el compilador no ha podido optimizar.

---

← [3. Catálogo de instrucciones](Catalogo-de-instrucciones) · [Índice](Home) · [3.2 Aritmética y lógica entera con inmediatos](Catalogo-Inmediatos) →
