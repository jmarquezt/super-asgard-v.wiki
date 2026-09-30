# 3.5 Acceso a memoria

En esta sección se listan las operaciones que implican acceso a memoria (cargas y almacenamientos).

## LB

`LB Rd, LABEL` (directo) · `LB Rd, offset(Rs)` (indirecto)

Carga un byte desde la memoria y extiende el signo a 32 bits.

Directo (2 operandos): la dirección es el símbolo de `.data` indicado, R0 actúa como base implícita.

Indirecto (3 operandos): la dirección efectiva es Rs + desplazamiento (entero decimal o hex, no se permiten etiquetas como desplazamiento).

**Operandos:**

- `Rd`: Registro destino.
- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs`: Registro base (modo indirecto).

El Listado 3.47 presenta un ejemplo de construcción de la instrucción `LB`.

```asm
LB R5, MiByte         ; R5 <- MEM[addr(MiByte)]
LB R5, 0(R2)          ; R5 <- MEM[R2]
```

*Listado 3.47: LB*

**Notas:** No requiere alineación (acceso de 1 byte).

## LBU

`LBU Rd, LABEL` · `LBU Rd, offset(Rs)`

Carga un byte sin extensión de signo (bits altos a 0).

**Operandos:**

- `Rd`: Registro destino.
- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs`: Registro base (modo indirecto).

El Listado 3.48 presenta un ejemplo de construcción de la instrucción `LBU`.

```asm
LBU R5, MiByte
LBU R5, 0(R2)
```

*Listado 3.48: LBU*

**Notas:** No requiere alineación (acceso de 1 byte).

## LH

`LH Rd, LABEL` · `LH Rd, offset(Rs)`

Carga una media palabra (2 bytes) con extensión de signo.

**Operandos:**

- `Rd`: Registro destino.
- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs`: Registro base (modo indirecto).

El Listado 3.49 presenta un ejemplo de construcción de la instrucción `LH`.

```asm
LH R5, MiMedia
LH R5, 2(R2)
```

*Listado 3.49: LH*

**Notas:** Requiere alineación a 2 bytes.

## LHU

`LHU Rd, LABEL` · `LHU Rd, offset(Rs)`

Carga una media palabra sin extensión de signo (bits altos a 0).

**Operandos:**

- `Rd`: Registro destino.
- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs`: Registro base (modo indirecto).

El Listado 3.50 presenta un ejemplo de construcción de la instrucción `LHU`.

```asm
LHU R5, MiMedia
LHU R5, 2(R2)
```

*Listado 3.50: LHU*

**Notas:** Requiere alineación a 2 bytes.

## LW

`LW Rd, LABEL` · `LW Rd, offset(Rs)`

Carga una palabra de 32 bits desde la memoria a un registro. Soporta direccionamiento directo (etiqueta) e indirecto (offset+base). Exige que la dirección de memoria sea múltiplo de 4.

**Operandos:**

- `Rd`: Registro destino.
- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Entero decimal o hex, sin etiquetas (modo indirecto).
- `Rs`: Registro base (modo indirecto).

El Listado 3.51 presenta un ejemplo de construcción de la instrucción `LW`.

```asm
LW R5, MiVar          ; R5 <- MEM[addr(MiVar)]
LW R5, 4(R2)          ; R5 <- MEM[R2+4]
```

*Listado 3.51: LW*

**Notas:** Provoca un riesgo RAW de tipo *Load-Use* si la siguiente instrucción intenta usar el registro Rd inmediatamente. Requiere alineación a 4 bytes.

## LF

`LF Fd, LABEL` · `LF Fd, offset(Rs)`

Carga un valor de punto flotante de precisión simple (32 bits) en un registro float.

**Operandos:**

- `Fd`: Registro flotante destino (cualquiera F0-F31).
- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs`: Registro base (modo indirecto).

El Listado 3.52 presenta un ejemplo de construcción de la instrucción `LF`.

```asm
LF F0, MiFloat
LF F2, 8(R1)
```

*Listado 3.52: LF*

**Notas:** Fd puede ser cualquier registro float (F0-F31). Requiere alineación a 4 bytes.

## LD

`LD Fd, LABEL` · `LD Fd, offset(Rs)`

Carga un valor de punto flotante de doble precisión (64 bits) en un par de registros (Fn y Fn+1). Requiere alineación de 8 bytes.

**Operandos:**

- `Fd`: Registro flotante destino — debe ser PAR (F0, F2, F4...).
- `LABEL`/`offset`/`Rs` como en LW.

El Listado 3.53 presenta un ejemplo de construcción de la instrucción `LD`.

```asm
LD F0, MiDouble
LD F0, 0(R1)
```

*Listado 3.53: LD*

**Notas:** El registro destino (Fd) debe ser siempre PAR. El double ocupa Fd (parte alta) y Fd+1 (parte baja). Requiere alineación de 8 bytes.

## SB

`SB LABEL, Rs2` · `SB offset(Rs1), Rs2`

Almacena el byte menos significativo de Rs2 en la memoria.

**Operandos:**

- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs1`: Registro base (modo indirecto).
- `Rs2`: Registro fuente.

El Listado 3.54 presenta un ejemplo de construcción de la instrucción `SB`.

```asm
SB MiByte, R5
SB 0(R2), R5
```

*Listado 3.54: SB*

**Notas:** No requiere alineación (acceso de 1 byte).

## SH

`SH LABEL, Rs2` · `SH offset(Rs1), Rs2`

Almacena los 16 bits bajos de Rs2 en la memoria.

**Operandos:**

- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs1`: Registro base (modo indirecto).
- `Rs2`: Registro fuente.

El Listado 3.55 presenta un ejemplo de construcción de la instrucción `SH`.

```asm
SH MiMedia, R5
SH 2(R2), R5
```

*Listado 3.55: SH*

**Notas:** El simulador no comprueba la alineación en los almacenamientos, pero se recomienda usar direcciones múltiplo de 2 para poder leer el dato después con LH/LHU, que sí la exigen.

## SW

`SW LABEL, Rs2` · `SW offset(Rs1), Rs2`

Almacena una palabra (32 bits) en la memoria.

**Operandos:**

- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs1`: Registro base (modo indirecto).
- `Rs2`: Registro fuente.

El Listado 3.56 presenta un ejemplo de construcción de la instrucción `SW`.

```asm
SW MiVar, R3          ; MEM[addr(MiVar)] <- R3
SW 4(R1), R3          ; MEM[R1+4] <- R3
```

*Listado 3.56: SW*

**Notas:** El simulador no comprueba la alineación en los almacenamientos, pero se recomienda usar direcciones múltiplo de 4 para poder leer el dato después con LW, que sí la exige.

## SF

`SF LABEL, Fs` · `SF offset(Rs), Fs`

Almacena un float de precisión simple desde un registro flotante.

**Operandos:**

- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico (modo indirecto).
- `Rs`: Registro base (modo indirecto).
- `Fs`: Registro flotante fuente (cualquiera F0-F31).

El Listado 3.57 presenta un ejemplo de construcción de la instrucción `SF`.

```asm
SF MiFloat, F2
SF 8(R1), F2
```

*Listado 3.57: SF*

**Notas:** El simulador no comprueba la alineación en los almacenamientos, pero se recomienda usar direcciones múltiplo de 4 para poder leer el dato después con LF, que sí la exige.

## SD

`SD LABEL, Fs` · `SD offset(Rs), Fs`

Almacena un valor de 64 bits (Double) de los registros Fs:Fs+1 en la memoria.

**Operandos:**

- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico (modo indirecto).
- `Rs`: Registro base (modo indirecto).
- `Fs`: Registro flotante fuente, debe ser PAR (F0, F2, F4…).

El Listado 3.58 presenta un ejemplo de construcción de la instrucción `SD`.

```asm
SD MiDouble, F0
SD 0(R1), F0
```

*Listado 3.58: SD*

**Notas:** Fs debe ser un registro par. El simulador no comprueba la alineación en los almacenamientos, lo que permite, por ejemplo, guardar un double en un bloque de parámetros de TRAP 5 alineado a 4 bytes. Si el dato se va a leer después con LD, la dirección debe ser múltiplo de 8, ya que LD sí exige esa alineación.

---

← [3.4 Aritmética, comparaciones y conversiones de punto flotante](Catalogo-Punto-flotante) · [Índice](Home) · [3.6 Saltos y bifurcaciones](Catalogo-Saltos) →
