# 3.4 Aritmética, comparaciones y conversiones de punto flotante

En esta sección se listan las operaciones de punto flotante que operan con registros de tipo float, tanto las operaciones aritméticas como las comparaciones y las conversiones entre registros.

## ADDF / SUBF / MULTF / DIVF

`ADDF Fd, Fs1, Fs2`

Aritmética de precisión simple (32 bits IEEE 754). El resultado se guarda en Fd. Cualquier registro float F0-F31 es válido.

**Operandos:**

- `Fd`: Registro flotante destino (cualquiera F0-F31).
- `Fs1`: Primer operando fuente.
- `Fs2`: Segundo operando fuente.

El Listado 3.37 presenta un ejemplo de construcción de la instrucción `ADDF`.

```asm
ADDF F1, F3, F5  ; F1 = F3 + F5 (simple precision)
```

*Listado 3.37: ADDF*

**Notas:** Latencias por defecto: ADDF/SUBF 2 ciclos, MULTF 7 ciclos y DIVF 24 ciclos.

## ADDD / SUBD / MULTD / DIVD

`ADDD Fd, Fs1, Fs2`

Aritmética de precisión doble (64 bits IEEE 754). Los registros deben ser PARES (F0, F2, F4...).

**Operandos:**

- `Fd`: Registro flotante destino, debe ser PAR (F0, F2, F4…).
- `Fs1`: Primer operando fuente, debe ser PAR.
- `Fs2`: Segundo operando fuente, debe ser PAR.

El Listado 3.38 presenta un ejemplo de construcción de la instrucción `MULTD`.

```asm
MULTD F0, F2, F4 ; F0 = F2 * F4 (doble precision)
```

*Listado 3.38: MULTD*

**Notas:** Un double ocupa el par de registros Fn y Fn+1. En la instrucción solo se especifica Fn (el par). Latencias por defecto: ADDD/SUBD 4 ciclos, MULTD 14 ciclos y DIVD 48 ciclos.

## EQF / NEF / LTF / GTF / LEF / GEF / SLTF / SGTF / SLEF / SGEF

`EQF Fs1, Fs2`

Comparaciones de precisión simple (32 bits). No tiene registro destino: el resultado booleano se escribe en el bit de condición de punto flotante (`fpConditionBit`) de la máquina. Usa BFPT/BFPF para saltar según el resultado. Mnemónicos: EQF (==), NEF (!=), LTF (<), GTF (>), LEF (≤), GEF (≥); SLTF/SGTF/SLEF/SGEF son variantes “Set” equivalentes.

**Operandos:**

- `Fs1`: Primer operando fuente.
- `Fs2`: Segundo operando fuente.

El Listado 3.39 presenta un ejemplo de construcción de la instrucción `LTF`.

```asm
LTF F1, F3       ; fpConditionBit = (F1 < F3)
BFPT menor       ; salta si fpConditionBit = 1
```

*Listado 3.39: LTF*

**Notas:** No se escribe ningún registro. La instrucción BFPT salta si fpConditionBit=1; BFPF salta si fpConditionBit=0. Latencia por defecto: 2 ciclos.

## EQD / NED / LTD / GTD / LED / GED / SLTD / SGTD / SLED / SGED

`EQD Fs1, Fs2`

Comparaciones de precisión doble (64 bits, registros pares). No tiene registro destino: el resultado se escribe en `fpConditionBit` de la máquina.

**Operandos:**

- `Fs1`: Primer operando fuente, debe ser PAR.
- `Fs2`: Segundo operando fuente, debe ser PAR.

El Listado 3.40 presenta un ejemplo de construcción de la instrucción `LED`.

```asm
LED F0, F2       ; fpConditionBit = (F0:F1 <= F2:F3)
BFPT fin
```

*Listado 3.40: LED*

**Notas:** Los registros deben ser pares; cada uno representa un double de 64 bits junto con el siguiente registro (Fn:Fn+1). Latencia por defecto: 4 ciclos.

## CVTF2D / CVTD2F

`CVTF2D Fd, Fs`

Conversión entre precisión simple y doble. CVTF2D convierte SP→DP; CVTD2F convierte DP→SP.

**Operandos:**

- `Fd`: Registro flotante destino (par en CVTF2D).
- `Fs`: Registro flotante fuente con el valor a convertir (par en CVTD2F).

El Listado 3.41 presenta un ejemplo de construcción de la instrucción `CVTF2D`.

```asm
CVTF2D F0, F5    ; convierte F5 (SP) a DP en F0:F1
```

*Listado 3.41: CVTF2D*

**Notas:** El registro de doble precisión (destino en CVTF2D, fuente en CVTD2F) debe ser par. Latencia por defecto de todas las conversiones: 4 ciclos.

## CVTI2D / CVTI2F / CVTD2I / CVTF2I

`CVTI2D Fd, Fs`

Conversión entre entero y flotante:

- `CVTI2D`: entero → double.
- `CVTI2F`: entero → simple.
- `CVTD2I`: double → entero truncado.
- `CVTF2I`: simple → entero truncado.

**Operandos:**

- `Fd`: Registro flotante destino. Siempre es un registro Fd, incluso en `CVTD2I` y `CVTF2I` (el valor entero truncado se guarda en el banco de punto flotante, no en el de enteros).
- `Fs`: Registro flotante fuente con el valor a convertir.

El Listado 3.42 presenta un ejemplo de construcción de la instrucción `CVTI2D`.

```asm
CVTI2D F0, F10   ; F0:F1 = double(entero en F10)
CVTD2I F3, F0    ; F3 = trunc(F0:F1 como double)
```

*Listado 3.42: CVTI2D*

**Notas:** CVTD2I y CVTF2I escriben su resultado en un registro flotante (Fd), no en uno entero, pese a que el resultado sea un valor entero truncado: el ensamblador exige la sintaxis `CVTD2I Fd, Fs`. Para llevar ese valor a un registro entero (Rd) hace falta un `MOVFP2I` posterior. El destino DP de CVTI2D y la fuente DP de CVTD2I deben ser registros pares.

## MOVF / MOVD

`MOVF Fd, Fs`

Copia un registro flotante. MOVF copia precisión simple; MOVD copia un par DP (Fd y Fd+1 ← Fs y Fs+1).

**Operandos:**

- `Fd`: Registro flotante destino (par para MOVD).
- `Fs`: Registro fuente (par para MOVD).

El Listado 3.43 presenta un ejemplo de construcción de la instrucción `MOVD`.

```asm
MOVD F4, F0      ; F4:F5 <- F0:F1
```

*Listado 3.43: MOVD*

## MOVI2FP / MOVFP2I

`MOVI2FP Fd, Rs`

Transfiere los bits brutos entre registros enteros y flotantes sin conversión de valor.

**Operandos:**

- `Fd / Rd`: Registro destino — Fd (flotante) en MOVI2FP, Rd (entero) en MOVFP2I.
- `Rs / Fs`: Registro fuente — Rs (entero) en MOVI2FP, Fs (flotante) en MOVFP2I.

El Listado 3.44 presenta un ejemplo de construcción de la instrucción `MOVI2FP`.

```asm
MOVI2FP F10, R1  ; F10 <- R1 (bits sin conversion)
```

*Listado 3.44: MOVI2FP*

**Notas:** Útil para inicializar registros float con valores enteros antes de una conversión explícita (CVTI2F/CVTI2D).

## MOVI2S / MOVS2I

`MOVI2S VLR, Rs` · `MOVS2I Rd, VLR`

Transfiere el contenido del registro de longitud vectorial (VLR): MOVI2S carga Rs en VLR; MOVS2I copia VLR a Rd.

**Operandos:**

- `VLR`: Registro de longitud vectorial (destino en MOVI2S, fuente en MOVS2I).
- `Rs`: Registro entero fuente (MOVI2S).
- `Rd`: Registro entero destino (MOVS2I).

El Listado 3.45 presenta un ejemplo de construcción de la instrucción `MOVI2S`.

```asm
ADDI R1, R0, #16
MOVI2S VLR, R1   ; VLR <- 16 (procesar 16 elementos)
MOVS2I R2, VLR   ; R2 <- VLR actual
```

*Listado 3.45: MOVI2S*

**Notas:** MOVI2S limita el valor escrito al rango [0, MVL]: si Rs es mayor que MVL, VLR toma el valor de MVL.

## MOVF2S / MOVS2F

`MOVF2S VM, Fs` · `MOVS2F Fd, VM`

Transfiere el contenido de la máscara vectorial (VM) desde/hacia un registro flotante tratado como *bitmask* de 32 bits.

**Operandos:**

- `VM`: Máscara vectorial (destino en MOVF2S, fuente en MOVS2F).
- `Fs`: Registro flotante fuente (MOVF2S).
- `Fd`: Registro flotante destino (MOVS2F).

El Listado 3.46 presenta un ejemplo de construcción de la instrucción `MOVF2S`.

```asm
MOVF2S VM, F0    ; VM <- bitmask(bits de F0)
MOVS2F F1, VM    ; F1 <- bitmask empaquetada de VM
```

*Listado 3.46: MOVF2S*

**Notas:** Solo se representan 32 elementos. VM[32..MVL−1] se ponen a 0 en MOVF2S. Usa CVM para resetear VM con todos los bits a 1.

---

← [3.3 Comparaciones](Catalogo-Comparaciones) · [Índice](Home) · [3.5 Acceso a memoria](Catalogo-Memoria) →
