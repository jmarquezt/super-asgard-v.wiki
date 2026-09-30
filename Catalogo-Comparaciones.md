# 3.3 Comparaciones

En esta sección se listan todas las operaciones de comparación con enteros, tanto con registros como con inmediatos.

## SEQ / SEQU

`SEQ Rd, Rs1, Rs2` · `SEQU Rd, Rs1, Rs2`

Rd = 1 si Rs1 == Rs2, en caso contrario Rd = 0. SEQ es con signo, SEQU es sin signo.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando.
- `Rs2`: Segundo operando.

El Listado 3.29 presenta un ejemplo de construcción de la instrucción `SEQ`.

```asm
SEQ R5, R1, R2   ; R5 = (R1 == R2) ? 1 : 0
```

*Listado 3.29: SEQ*

## SNE / SNEU

`SNE Rd, Rs1, Rs2`

Rd = 1 si Rs1 != Rs2.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando.
- `Rs2`: Segundo operando.

El Listado 3.30 presenta un ejemplo de construcción de la instrucción `SNE`.

```asm
SNE R5, R1, R2
```

*Listado 3.30: SNE*

## SLT / SLTU

`SLT Rd, Rs1, Rs2`

Rd = 1 si Rs1 < Rs2 (con signo para SLT, sin signo para SLTU).

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando.
- `Rs2`: Segundo operando.

El Listado 3.31 presenta un ejemplo de construcción de la instrucción `SLT`.

```asm
SLT R5, R1, R2   ; R5 = (R1 < R2) ? 1 : 0
```

*Listado 3.31: SLT*

## SGT / SGTU

`SGT Rd, Rs1, Rs2`

Rd = 1 si Rs1 > Rs2.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando.
- `Rs2`: Segundo operando.

El Listado 3.32 presenta un ejemplo de construcción de la instrucción `SGT`.

```asm
SGT R5, R1, R2
```

*Listado 3.32: SGT*

## SLE / SLEU

`SLE Rd, Rs1, Rs2`

Rd = 1 si Rs1 ≤ Rs2.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando.
- `Rs2`: Segundo operando.

El Listado 3.33 presenta un ejemplo de construcción de la instrucción `SLE`.

```asm
SLE R5, R1, R2
```

*Listado 3.33: SLE*

## SGE / SGEU

`SGE Rd, Rs1, Rs2`

Rd = 1 si Rs1 ≥ Rs2.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Primer operando.
- `Rs2`: Segundo operando.

El Listado 3.34 presenta un ejemplo de construcción de la instrucción `SGE`.

```asm
SGE R5, R1, R2
```

*Listado 3.34: SGE*

## SEQI / SEQUI

`SEQI Rd, Rs1, #imm`

Comparación de igualdad con inmediato de 16 bits. SEQI usa extensión de signo; SEQUI usa extensión de ceros.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits (con signo en SEQI, sin signo en SEQUI).

El Listado 3.35 presenta un ejemplo de construcción de la instrucción `SEQI`.

```asm
SEQI R5, R1, #10  ; R5 = (R1 == 10) ? 1 : 0
```

*Listado 3.35: SEQI*

## SLTI / SLTUI / SGTI / SGTUI / SLEI / SLEUI / SGEI / SGEUI / SNEI / SNEUI

`SLTI Rd, Rs1, #imm`

Comparaciones con inmediato en todas sus variantes (menor, mayor, menor o igual, mayor o igual, distinto). Los nombres terminados en UI usan operandos sin signo.

**Operandos:**

- `Rd`: Registro destino.
- `Rs1`: Registro fuente.
- `#imm`: Inmediato de 16 bits. En SLTI, SGTI, SLEI, SGEI y SNEI se extiende con signo y la comparación es con signo; en las variantes terminadas en UI se extiende con ceros y la comparación es sin signo.

El Listado 3.36 presenta un ejemplo de construcción de la instrucción `SLTI`.

```asm
SLTI R5, R1, #100 ; R5 = (R1 < 100) ? 1 : 0
```

*Listado 3.36: SLTI*

---

← [3.2 Aritmética y lógica entera con inmediatos](Catalogo-Inmediatos) · [Índice](Home) · [3.4 Aritmética, comparaciones y conversiones de punto flotante](Catalogo-Punto-flotante) →
