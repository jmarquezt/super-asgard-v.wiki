# 3.7 Instrucciones vectoriales

En esta sección se listan las diferentes operaciones vectoriales implementadas en el sistema: aritméticas, comparaciones, accesos a memoria y operaciones especiales.

## ADDV / SUBV / MULTV / DIVV

`ADDV Vd, Vs1, Vs2`

Aritmética vector-vector, elemento a elemento, sobre los VLR elementos activos.

**Operandos:**

- `Vd`: Registro vectorial destino.
- `Vs1`: Primer vector fuente.
- `Vs2`: Segundo vector fuente.

El Listado 3.69 presenta un ejemplo de construcción de la instrucción `ADDV`.

```asm
ADDV V0, V1, V2  ; V0[i] = V1[i] + V2[i]
```

*Listado 3.69: ADDV*

**Notas:** Con el encadenamiento vectorial (chaining) activado, una instrucción que depende del resultado de otra (dependencia RAW) puede empezar a consumir sus elementos a medida que se producen, sin esperar al vector completo. Latencias por defecto: ADDV/SUBV 6 ciclos, MULTV 7 ciclos y DIVV 20 ciclos (las mismas para las variantes escalar-vector y vector-escalar).

## ADDSV / SUBSV / MULTSV / DIVSV

`ADDSV Vd, Fs, Vs`

Aritmética escalar-vector: el escalar (registro flotante Fs) opera con cada elemento del vector Vs.

**Operandos:**

- `Vd`: Registro vectorial destino.
- `Fs`: Fuente escalar flotante.
- `Vs`: Vector fuente.

El Listado 3.70 presenta un ejemplo de construcción de la instrucción `MULTSV`.

```asm
MULTSV V0, F2, V1 ; V0[i] = F2 * V1[i]
```

*Listado 3.70: MULTSV*

## ADDVS / SUBVS / MULTVS / DIVVS

`ADDVS Vd, Vs, Fs`

Aritmética vector-escalar: cada elemento del vector Vs opera con el escalar Fs.

**Operandos:**

- `Vd`: Registro vectorial destino.
- `Vs`: Vector fuente.
- `Fs`: Fuente escalar flotante.

El Listado 3.71 presenta un ejemplo de construcción de la instrucción `ADDVS`.

```asm
ADDVS V0, V1, F2  ; V0[i] = V1[i] + F2
```

*Listado 3.71: ADDVS*

## SEQV / SNEV / SGTV / SLTV / SGEV / SLEV

`SEQV Vs1, Vs2`

Comparación vector-vector; el resultado elemento a elemento se escribe directamente en VM: VM[i] = condición(Vs1[i], Vs2[i]).

**Operandos:**

- `Vs1`: Primer vector fuente.
- `Vs2`: Segundo vector fuente.

El Listado 3.72 presenta un ejemplo de construcción de la instrucción `SLTV`.

```asm
SLTV V1, V2      ; VM[i] = (V1[i] < V2[i])
```

*Listado 3.72: SLTV*

**Notas:** No tiene registro destino explícito; el resultado siempre va a VM. Usa CVM para resetear la máscara. Latencia por defecto de todas las comparaciones vectoriales: 1 ciclo.

## SEQSV / SNESV / SGTSV / SLTSV / SGESV / SLESV

`SEQSV Fs, Vs`

Comparación escalar-vector: VM[i] = condición(Fs, Vs[i]).

**Operandos:**

- `Fs`: Fuente escalar flotante.
- `Vs`: Vector fuente.

El Listado 3.73 presenta un ejemplo de construcción de la instrucción `SLTSV`.

```asm
SLTSV F2, V1     ; VM[i] = (F2 < V1[i])
```

*Listado 3.73: SLTSV*

**Notas:** El resultado se escribe en VM, no en un vector destino.

## SEQVS / SNEVS / SGTVS / SLTVS / SGEVS / SLEVS

`SEQVS Vs, Fs`

Comparación vector-escalar: VM[i] = condición(Vs[i], Fs).

**Operandos:**

- `Vs`: Vector fuente.
- `Fs`: Fuente escalar flotante.

El Listado 3.74 presenta un ejemplo de construcción de la instrucción `SGEVS`.

```asm
SGEVS V1, F2     ; VM[i] = (V1[i] >= F2)
```

*Listado 3.74: SGEVS*

**Notas:** El resultado se escribe en VM, no en un vector destino.

## LV / SV

`LV Vd, LABEL` · `LV Vd, offset(Rs)` · `SV LABEL, Vs` · `SV offset(Rs), Vs`

Carga (LV) o almacena (SV) un vector, elemento a elemento, en posiciones consecutivas de memoria a partir de la dirección base. El número de elementos que se transfieren lo controla VLR.

**Operandos:**

- `Vd`: Registro vectorial destino (LV).
- `Vs`: Registro vectorial fuente (SV).
- `LABEL`: Símbolo de `.data` (modo directo).
- `offset`: Desplazamiento numérico con signo (modo indirecto).
- `Rs`: Registro base (modo indirecto).

El Listado 3.75 presenta un ejemplo de construcción de las instrucciones `LV` y `SV`.

```asm
LV V0, vector_x  ; carga VLR elementos desde la etiqueta vector_x
LV V1, 0(R1)     ; carga VLR elementos desde MEM[R1]
SV 0(R2), V1     ; guarda VLR elementos en MEM[R2]
```

*Listado 3.75: LV y SV*

**Notas:** Cada elemento ocupa 8 bytes (double), por lo que el elemento i se lee o escribe en la dirección base + 8×i. Los datos se declaran con `.double`. La dirección base debe estar alineada a 8 bytes: si no lo está, `LV` lanza una excepción de dirección desalineada. Con solo dos operandos, el segundo se interpreta siempre como etiqueta de `.data`, por lo que `LV V0, R1` no es válido: para usar un registro como base hay que escribir `LV V0, 0(R1)`. Latencia por defecto de todos los accesos a memoria vectorial (LV, SV, LVWS, SVWS, LVI, SVI): 12 ciclos.

## LVWS / SVWS

`LVWS Vd, Rs1, Rs2`

Carga/almacena con paso (*stride*): Rs2 contiene el paso en bytes entre elementos consecutivos.

**Operandos:**

- `Vd`: Registro vectorial destino.
- `Rs1`: Registro entero con dirección base.
- `Rs2`: Registro entero con el stride (salto entre elementos).

El Listado 3.76 presenta un ejemplo de construcción de la instrucción `LVWS`.

```asm
LVWS V0, R1, R2  ; V0[i] = MEM[R1 + i*R2]
```

*Listado 3.76: LVWS*

## LVI / SVI

`LVI Vd, Rs, Vi`

Carga/almacena indexado: cada elemento usa su propio desplazamiento tomado del vector de índices Vi.

**Operandos:**

- `Vd`: Registro vectorial destino.
- `Rs`: Registro entero con dirección base.
- `Vi`: Vector de índices; cada elemento aporta su propio desplazamiento en bytes respecto a la dirección base.

El Listado 3.77 presenta un ejemplo de construcción de la instrucción `LVI`.

```asm
LVI V0, R1, V1   ; V0[i] = MEM[R1 + V1[i]]
```

*Listado 3.77: LVI*

**Notas:** Como cada elemento ocupa 8 bytes, los índices deben ser múltiplos de 8 para que las direcciones resultantes estén alineadas.

## CVI

`CVI Vd, Rs`

Crea un vector de índices escalados en Vd: cada elemento i recibe i × Rs.

**Operandos:**

- `Vd`: Registro vectorial destino.
- `Rs`: Registro entero con el factor de escala.

El Listado 3.78 presenta un ejemplo de construcción de la instrucción `CVI`.

```asm
ADDI R1, R0, #8
CVI V0, R1       ; V0 = [0, 8, 16, 24, ...]  (V0[i] <- i*8)
```

*Listado 3.78: CVI*

**Notas:** Con Rs=8 genera la secuencia 0, 8, 16, 24…, que sirve como vector de índices para accesos indirectos (LVI/SVI) a elementos consecutivos, ya que los índices son desplazamientos en bytes y cada elemento ocupa 8 bytes. Con Rs=16 se accedería a uno de cada dos elementos, y así sucesivamente.

## CVM

`CVM`

Reinicia la máscara vectorial con todos los bits a 1 (todos los elementos activos).

El Listado 3.79 presenta un ejemplo de construcción de la instrucción `CVM`.

```asm
CVM
```

*Listado 3.79: CVM*

## POP

`POP Rd, VM`

Recuento de población (*popcount*) de la máscara vectorial: cuenta bits a 1 en VM y guarda el resultado en Rd.

**Operandos:**

- `Rd`: Registro destino.
- `VM`: Máscara vectorial cuyos bits a 1 se cuentan.

El Listado 3.80 presenta un ejemplo de construcción de la instrucción `POP`.

```asm
POP R1, VM       ; R1 <- numero de elementos activos en VM
```

*Listado 3.80: POP*

**Notas:** Útil para saber cuántos elementos de un vector cumplen una condición tras una comparación vectorial (SLTV, SEQV, etc.).

---

← [3.6 Saltos y bifurcaciones](Catalogo-Saltos) · [Índice](Home) · [3.8 Directivas](Catalogo-Directivas) →
