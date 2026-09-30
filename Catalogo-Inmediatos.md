# 3.2 Aritmética y lógica entera con inmediatos

En esta sección se listan las operaciones aritméticas y lógicas en las que uno de sus operandos es un entero inmediato.

## ADDI

`ADDI Rd, Rs1, #imm`

Suma Rs1 con un inmediato de 16 bits con extensión de signo y guarda el resultado en Rd.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits con signo. El prefijo # es obligatorio para literales numéricos. Acepta decimal (#10, #-5) o hexadecimal (#0xFF). También se puede especificar una etiqueta (sin #), que el ensamblador resolverá a su dirección (debe estar definida en `.data`, no en `.text`).

El Listado 3.16 presenta un ejemplo de construcción de la instrucción `ADDI`.

```asm
ADDI R3, R1, #10       ; R3 = R1 + 10 (decimal)
ADDI R3, R1, #0xFF     ; R3 = R1 + 255 (hexadecimal)
ADDI R3, R1, MiVar     ; R3 = R1 + direccion de MiVar
```

*Listado 3.16: ADDI*

**Notas:** Comúnmente usada para cargar constantes pequeñas o calcular desplazamientos. El inmediato se extiende a 32 bits con signo antes de sumar. Igual que ADD, genera una excepción de ARITHMETIC_OVERFLOW si el resultado excede el rango de 32 bits con signo.

## ADDUI

`ADDUI Rd, Rs1, #imm`

Suma Rs1 con un inmediato de 16 bits sin signo (extensión de ceros) y guarda el resultado en Rd.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits sin signo, decimal (#10) o hexadecimal (#0x100), o etiqueta de `.data` sin #.

El Listado 3.17 presenta un ejemplo de construcción de la instrucción `ADDUI`.

```asm
ADDUI R3, R1, #10      ; R3 = R1 + 10
ADDUI R3, R1, #0x100   ; R3 = R1 + 256
```

*Listado 3.17: ADDUI*

**Notas:** A diferencia de ADDI, el inmediato se extiende con ceros y se trata siempre como positivo (unsigned). El ensamblador acepta valores entre −32768 y 65535, pero un valor negativo se reinterpreta como su equivalente de 16 bits sin signo: por ejemplo, `#-5` se suma como 65531.

## SUBI

`SUBI Rd, Rs1, #imm`

Resta un inmediato de 16 bits con signo a Rs1 y guarda el resultado en Rd.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits con signo, decimal (#10) o hexadecimal (#0x10), o etiqueta de `.data` sin #.

El Listado 3.18 presenta un ejemplo de construcción de la instrucción `SUBI`.

```asm
SUBI R3, R1, #4        ; R3 = R1 - 4
SUBI R3, R1, #0x10     ; R3 = R1 - 16
```

*Listado 3.18: SUBI*

**Notas:** Habitualmente usada para restar constantes pequeñas o ajustar direcciones calculadas. El inmediato se extiende a 32 bits con signo antes de restar. Igual que SUB, genera una excepción de ARITHMETIC_OVERFLOW si el resultado excede el rango de 32 bits con signo.

## SUBUI

`SUBUI Rd, Rs1, #imm`

Resta un inmediato de 16 bits sin signo a Rs1, tratando ambos como valores sin signo de 32 bits. Rd = (Rs1 - imm) mod 2^32.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits sin signo (extensión de ceros), decimal (#10) o hexadecimal (#0x100), o etiqueta de `.data` sin #.

El Listado 3.19 presenta un ejemplo de construcción de la instrucción `SUBUI`.

```asm
SUBUI R3, R1, #4       ; R3 = R1 - 4 (unsigned)
SUBUI R3, R1, #0x10    ; R3 = R1 - 16 (unsigned)
```

*Listado 3.19: SUBUI*

**Notas:** A diferencia de SUBI, el inmediato se extiende con ceros y no se detecta overflow; el resultado se trunca a 32 bits sin signo.

## MULTI

`MULTI Rd, Rs1, #imm`

Multiplicación entera con inmediato de 16 bits con signo. Rd = Rs1 \* imm.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits con signo, decimal (#10) o hexadecimal (#0x10), o etiqueta de `.data` sin #.

El Listado 3.20 presenta un ejemplo de construcción de la instrucción `MULTI`.

```asm
MULTI R3, R1, #10      ; R3 = R1 * 10
```

*Listado 3.20: MULTI*

**Notas:** Latencia de 7 ciclos. El inmediato se extiende a 32 bits con signo.

## DIVI

`DIVI Rd, Rs1, #imm`

División entera con inmediato de 16 bits con signo. Rd = Rs1 / imm.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits con signo, decimal (#10) o hexadecimal (#0x10), o etiqueta de `.data` sin #.

El Listado 3.21 presenta un ejemplo de construcción de la instrucción `DIVI`.

```asm
DIVI R3, R6, #2        ; R3 = R6 / 2
```

*Listado 3.21: DIVI*

**Notas:** Latencia de 24 ciclos. Si el inmediato es 0, se lanza una excepción de DIVISION_BY_ZERO.

## ANDI

`ANDI Rd, Rs1, #imm`

AND lógico bit a bit entre Rs1 y un inmediato de 16 bits (extensión de ceros).

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits sin signo (extensión de ceros), decimal (#10) o hexadecimal (#0x100), o etiqueta de `.data` sin #.

El Listado 3.22 presenta un ejemplo de construcción de la instrucción `ANDI`.

```asm
ANDI R4, R1, #0xFF     ; R4 = R1 & 0xFF  (mascara 8 bits bajos)
ANDI R4, R1, #0xF0     ; R4 = R1 & 0xF0  (mascara nibble alto)
```

*Listado 3.22: ANDI*

**Notas:** Muy útil para enmascarar bits. El inmediato se extiende a 32 bits con ceros.

## ORI

`ORI Rd, Rs1, #imm`

OR lógico bit a bit entre Rs1 y un inmediato de 16 bits (extensión de ceros).

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits sin signo (extensión de ceros), decimal (#10) o hexadecimal (#0x100), o etiqueta de `.data` sin #.

El Listado 3.23 presenta un ejemplo de construcción de la instrucción `ORI`.

```asm
ORI R4, R1, #0x80      ; activa el bit 7
ORI R1, R1, #0x5678    ; combina con LHI para construir constantes de 32 bits
```

*Listado 3.23: ORI*

**Notas:** Frecuentemente combinada con LHI para cargar constantes de 32 bits: LHI carga los 16 bits altos y ORI rellena los 16 bajos.

## XORI

`XORI Rd, Rs1, #imm`

XOR lógico bit a bit entre Rs1 y un inmediato de 16 bits (extensión de ceros).

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits sin signo (extensión de ceros), decimal (#10) o hexadecimal (#0x100), o etiqueta de `.data` sin #.

El Listado 3.24 presenta un ejemplo de construcción de la instrucción `XORI`.

```asm
XORI R4, R1, #0x01     ; invierte el bit 0 de R1
XORI R4, R1, #0xFF     ; invierte los 8 bits bajos
```

*Listado 3.24: XORI*

**Notas:** Útil para invertir bits concretos sin afectar al resto (máscara XOR).

## SLLI

`SLLI Rd, Rs1, #imm`

Desplazamiento lógico a la izquierda de Rs1 por #imm posiciones. El prefijo # es obligatorio para literales numéricos, en decimal o hexadecimal. Como el resto de instrucciones con inmediato, también acepta una etiqueta de `.data`, aunque en un desplazamiento rara vez tiene sentido.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Número de posiciones a desplazar, en decimal o hexadecimal.

El Listado 3.25 presenta un ejemplo de construcción de la instrucción `SLLI`.

```asm
SLLI R4, R1, #2        ; R4 = R1 << 2  (multiplicar por 4)
SLLI R4, R1, #0x3      ; R4 = R1 << 3  (multiplicar por 8)
```

*Listado 3.25: SLLI*

**Notas:** Los bits que salen del registro se pierden. Rellena con ceros por la derecha.

## SRLI

`SRLI Rd, Rs1, #imm`

Desplazamiento lógico a la derecha de Rs1 por #imm posiciones (rellena con ceros por la izquierda).

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Número de posiciones a desplazar, en decimal o hexadecimal.

El Listado 3.26 presenta un ejemplo de construcción de la instrucción `SRLI`.

```asm
SRLI R4, R1, #3        ; R4 = R1 >> 3  (division entre 8 sin signo)
```

*Listado 3.26: SRLI*

**Notas:** Rellena con ceros independientemente del signo del operando. Para división con signo usar SRAI.

## SRAI

`SRAI Rd, Rs1, #imm`

Desplazamiento aritmético a la derecha de Rs1 por #imm posiciones (propaga el bit de signo).

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Número de posiciones a desplazar, en decimal o hexadecimal.

El Listado 3.27 presenta un ejemplo de construcción de la instrucción `SRAI`.

```asm
SRAI R4, R1, #1        ; R4 = R1 >> 1  (division entre 2 con signo)
```

*Listado 3.27: SRAI*

**Notas:** Mantiene el bit más significativo (signo) al desplazar a la derecha. Equivalente a división entera por 2^imm preservando el signo.

## LHI

`LHI Rd, #imm`

Carga el inmediato en los 16 bits altos de Rd (bits 31-16). Los 16 bits bajos se ponen a 0. Útil para construir constantes de 32 bits junto con ORI.

**Operandos:**

- `Rd`: Registro destino.
- `#imm`: Inmediato de 16 bits sin signo que se carga en los 16 bits altos de Rd, decimal o hexadecimal (#0x1234).

El Listado 3.28 presenta un ejemplo de construcción de la instrucción `LHI`.

```asm
LHI R1, #0x1234        ; R1 = 0x12340000
ORI R1, R1, #0x5678    ; R1 = 0x12345678
```

*Listado 3.28: LHI*

**Notas:** Patrón estándar para cargar una constante de 32 bits: usar LHI con los 16 bits altos seguido de ORI con los 16 bajos.

---

← [3.1 Aritmética y lógica entera](Catalogo-Aritmetica-entera) · [Índice](Home) · [3.3 Comparaciones](Catalogo-Comparaciones) →
