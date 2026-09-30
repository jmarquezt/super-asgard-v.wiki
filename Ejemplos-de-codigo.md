# 2.7 Ejemplos de código

Para finalizar, se incluyen varias aplicaciones de ejemplo a modo de demostración.

## 2.7.1 Cálculo del factorial de un número

Este ejemplo es una adaptación del manual de WinDLX. Pide un número por pantalla y calcula su factorial. Utiliza una librería adicional para obtención de números por consola. El Listado 2.4 presenta el código del programa y el Listado 2.5 presenta el código de la librería input.

```asm
.data
    Prompt:
        .asciiz "A value >1:\n"
    PrintfFormat:
        .asciiz "Factorial = %g\n\n"
        .align 2
    PrintfPar:
        .word PrintfFormat
    PrintfValue:
        .space 8
.text
    ;*** Read from stdin into R1
    addi r1,r0,Prompt
    jal InputUnsigned
    ;*** init values
    movi2fp f10,r1
    cvti2d f0,f10 ;D0..Count register
    addi r2,r0,#1
    movi2fp f11,r2
    cvti2d f2,f11 ;D2..result
    movd f4,f2 ;D4..Constant 1
    Loop: ;*** Break loop if D0 = 1
        led f0,f4 ;D0<=1 ?
        bfpt Finish
        ;*** Multiplication and next loop
        multd f2,f2,f0
        subd f0,f0,f4
        j Loop
    Finish: ;*** write result to stdout
        sd PrintfValue,f2
        addi r14,r0,PrintfPar
        trap 5
        trap 0
```
*Listado 2.4: Programa factorial.*

```asm
.data
    ;*** Data for Read-Trap
    ReadBuffer: .space 80
    ReadPar: .word 0,ReadBuffer,80
    ;*** Data for Printf-Trap
    PrintfPar: .space 4
        SaveR2: .space 4
        SaveR3: .space 4
        SaveR4: .space 4
        SaveR5: .space 4
.text
    .global InputUnsigned
    InputUnsigned:
        ;*** save register contents
        sw SaveR2,r2
        sw SaveR3,r3
        sw SaveR4,r4
        sw SaveR5,r5
        ;*** Prompt
        sw PrintfPar,r1
        addi r14,r0,PrintfPar
        trap 5
        ;*** call Trap-3 to read line
        addi r14,r0,ReadPar
        trap 3
        ;*** determine value
        addi r2,r0,ReadBuffer
        addi r1,r0,#0
        addi r4,r0,#10 ;Decimal system
        Loop: ;*** reads digits to end of line
            lbu r3,0(r2)
            seqi r5,r3,#10 ;LF -> Exit
            bnez r5,Finish
            subi r3,r3,#48 ; 0
            multu r1,r1,r4 ;Shift decimal
            add r1,r1,r3
            addi r2,r2,#1 ;increment pointer
            j Loop
    Finish: ;*** restore old register contents
        lw r2,SaveR2
        lw r3,SaveR3
        lw r4,SaveR4
        lw r5,SaveR5
        jr r31 ; Return
```
*Listado 2.5: Librería input.*

## 2.7.2 Test de número primo

Este ejemplo pide por consola un número y calcula si se trata de un número primo o no. El Listado 2.6 presenta el código del programa.

```asm
.data
msg_prompt:  .ascii "Introduce un numero (2-99): "
.align 2
msg_prime:   .ascii "El numero %d es PRIMO.\n"
.align 2
msg_not:     .ascii "El numero %d NO es primo.\n"
.align 2
buffer:      .space 20

.align 2
p_read:      .word 0, buffer, 10
.align 2
p_print:     .word 0, 0

.text
main:
; 1. Mostrar prompt inicial
addi r1, r0, msg_prompt
sw   p_print, r1
addi r14, r0, p_print
trap 5

; 2. Leer numero del usuario
addi r14, r0, p_read
trap 3

; 3. Convertir ASCII a Entero (atoi)
addi r2, r0, buffer     ; R2 = puntero al buffer
addi r3, r0, #0         ; R3 = acumulador

loop_atoi:
lb   r4, 0(r2)          ; Leer byte
addi r5, r4, #-48       ; ASCII a int ('0'=48)
bltz r5, end_atoi
addi r6, r0, #9
sub  r6, r6, r5
bltz r6, end_atoi

; acumulador = (acumulador * 10) + digito
slli r7, r3, #3         ; *8
slli r8, r3, #1         ; *2
add  r3, r7, r8         ; *10
add  r3, r3, r5

addi r2, r2, #1
j    loop_atoi

end_atoi:
; Probar si R3 es primo
addi r6, r0, #2
sub  r7, r3, r6
bltz r7, is_not_prime

addi r10, r0, #2        ; divisor

check_loop:
sub  r7, r10, r3
beqz r7, is_prime

div  r11, r3, r10
mult r12, r11, r10
sub  r13, r3, r12

beqz r13, is_not_prime

addi r10, r10, #1
j    check_loop

is_prime:
addi r1, r0, msg_prime
j    print_result

is_not_prime:
addi r1, r0, msg_not

print_result:
sw   p_print, r1        ; fmtPtr
addi r10, r0, p_print
sw   4(r10), r3         ; arg1
addi r14, r0, p_print
trap 5

trap 0
```
*Listado 2.6: Test de número primo.*

## 2.7.3 Algoritmo de la burbuja

Clásico algoritmo que ordena los elementos de un array. El Listado 2.7 presenta el código del programa.

```asm
.data
.align 2
size:        .word 8
array:       .word 50, 10, 80, 20, 40, 70, 30, 60

msg_done:    .ascii "Array ordenado: %d, %d, %d, %d, %d, %d, %d, %d\n"
.align 2
p_print:     .word msg_done
.space 32      ; hueco para los 8 resultados

.text
main:
lw   r1, size           ; N = 8
addi r2, r0, #0         ; i = 0 (bucle externo)

outer_loop:
addi r3, r1, #-1        ; r3 = N - 1
sub  r4, r2, r3         ; i == N-1
beqz r4, print_array

addi r5, r0, #0         ; j = 0 (bucle interno)
addi r6, r1, #-1
sub  r6, r6, r2         ; Limite j = N - 1 - i

inner_loop:
sub  r7, r5, r6         ; j == Limite
beqz r7, next_outer

; Cargar array[j] y array[j+1]
slli r8, r5, #2         ; r8 = j * 4
addi r9, r0, array      ; r9 = &array
add  r9, r9, r8         ; r9 = &array[j]
lw   r10, 0(r9)         ; r10 = array[j]
lw   r11, 4(r9)         ; r11 = array[j+1]

; array[j] > array[j+1]
sub  r12, r11, r10      ; r12 = a[j+1] - a[j]
bgtz r12, next_inner    ; Si ok (a[j+1] > a[j]), no hacer swap

; Intercambiar (SWAP)
sw   0(r9), r11         ; array[j] = r11
sw   4(r9), r10         ; array[j+1] = r10

next_inner:
addi r5, r5, #1         ; j++
j    inner_loop

next_outer:
addi r2, r2, #1         ; i++
j    outer_loop

print_array:
; Copiar array a p_print para mostrar con TRAP 5
addi r1, r0, #0         ; index i = 0
addi r2, r0, array      ; r2 = base array
addi r3, r0, p_print    ; r3 = base p_print
copy_loop:
slli r4, r1, #2         ; r4 = i * 4
add  r5, r2, r4         ; r5 = &array[i]
lw   r6, 0(r5)          ; r6 = array[i]
add  r7, r3, r4         ; r7 = &p_print[i]
sw   4(r7), r6          ; Almacenar en p_print + 4 + i*4
addi r1, r1, #1
addi r8, r1, #-8
bltz r8, copy_loop

addi r14, r0, p_print   ; R14 apunta al bloque de parametros
trap 5                  ; Imprimir
trap 0                  ; Fin
```
*Listado 2.7: Algoritmo de la burbuja que ordena un array y muestra el resultado por pantalla.*

## 2.7.4 Serie de Fibonacci

Algoritmo que genera los 10 primeros términos de la serie. El Listado 2.8 presenta el código del programa.

```asm
.data
.align 2
n_terms:     .word 10
msg_item:    .ascii "Fibonacci(%d) = %d\n"

.align 2
p_print:     .word msg_item
.word 0        ; para el indice %d
.word 0        ; para el valor %d

.text
main:
addi r20, r0, #0        ; F(n-2) = 0
addi r21, r0, #1        ; F(n-1) = 1
addi r22, r0, #0        ; i = 0
lw   r23, n_terms       ; N = 10

loop:
sub  r5, r22, r23       ; i == N
beqz r5, end

; Preparar bloque de parametros para TRAP 5
addi r10, r0, p_print
sw   4(r10), r22        ; Guardar indice i
sw   8(r10), r20        ; Guardar valor F(n-2)

addi r14, r0, p_print
trap 5                  ; Imprimir "Fibonacci(i) = F(n-2)"

; Calcular siguiente: r6 = r20 + r21
add  r6, r20, r21
addi r20, r21, #0       ; F(n-2) = F(n-1)
addi r21, r6, #0        ; F(n-1) = F(n)

addi r22, r22, #1       ; i++
j    loop

end:
trap 0
```
*Listado 2.8: Algoritmo de Fibonacci.*

## 2.7.5 Cálculo del área de un círculo

Algoritmo que pide por pantalla un número (el radio del círculo) y calcula su área. El Listado 2.9 muestra el código del programa.

```asm
.data
.align 3
pi:          .double 3.14159265
zero:        .double 0.0

msg_prompt:  .ascii "Introduce radio (entero positivo): "
.align 2
msg_err:     .ascii "Error: El radio debe ser positivo.\n"
.align 2
msg_res:     .ascii "Area del circulo = %f\n"

.align 2
p_read:      .word 0, buffer, 10

; El bloque de parametros para TRAP 5 debe estar alineado
; para que el double en offset 4 sea accesible correctamente.
.align 3
p_print:     .word 0        ; [Offset 0] fmtPtr
.word 0        ; [Offset 4] arg1 (High 32 bits de double)
.word 0        ; [Offset 8] arg1 (Low 32 bits de double)

buffer:      .space 20

.text
main:
; 1. Cargar PI y Zero
ld   f10, pi
ld   f12, zero

; 2. Mostrar prompt
addi r1, r0, msg_prompt
sw   p_print, r1
addi r14, r0, p_print
trap 5

; 3. Leer radio del usuario
addi r14, r0, p_read
trap 3

; --- Convertir ASCII a Entero (atoi) ---
addi r2, r0, buffer
addi r1, r0, #0

loop_atoi:
lb   r4, 0(r2)
addi r5, r4, #-48
bltz r5, end_atoi
addi r6, r0, #9
sub  r6, r6, r5
bltz r6, end_atoi
slli r7, r1, #3
slli r8, r1, #1
add  r1, r7, r8
add  r1, r1, r5
addi r2, r2, #1
j    loop_atoi

end_atoi:
; 4. Convertir entero r1 a double en f0
movi2fp f0, r1
cvti2d  f0, f0

; 5. Validar radio > 0
led  f0, f12
bfpt error

; 6. Calcular Area = PI * R * R
multd f2, f0, f0
multd f2, f2, f10

; 7. Mostrar resultado
addi r1, r0, msg_res
addi r10, r0, p_print
sw   0(r10), r1         ; Guardar puntero al formato en offset 0
sd   4(r10), f2         ; Guardar double en offset 4 (ocupa 4 y 8)

addi r14, r0, p_print
trap 5
j    end

error:
addi r1, r0, msg_err
sw   p_print, r1
addi r14, r0, p_print
trap 5

end:
trap 0
```
*Listado 2.9: Cálculo del área de un círculo.*

## 2.7.6 Operación DAXPY vectorial

Algoritmo que implementa el bucle DAXPY vectorial con vectores de 16 elementos. El Listado 2.10 muestra el código del programa.

```asm
.data
.align 3
val_a:       .double 2.5
vector_x:    .double 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0, 11.0, 12.0, 13.0, 14.0, 15.0, 16.0
vector_y:    .double 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0, 10.0

msg_res:     .ascii "Resultado Y[0] = %f (Esperado: 12.5)\n"
.align 2
p_print:     .word msg_res
.double 0.0

.text
main:
; 1. Configurar VL (Vector Length) a 16
addi r1, r0, #16
movi2s VLR, r1          ; VLR = 16

; 2. Cargar escalar 'a' en F0
ld   f0, val_a

; 3. Cargar vectores
lv   v1, vector_x
lv   v2, vector_y

; 4. Operacion DAXPY
multsv v3, f0, v1
addv  v2, v3, v2

; 5. Guardar resultado final
sv   vector_y, v2

; 6. Mostrar el primer elemento
ld   f2, vector_y
addi r10, r0, p_print
sd   4(r10), f2
addi r14, r0, p_print
trap 5

trap 0
```
*Listado 2.10: DAXPY vectorial.*

---

← [Planificación estática](Planificacion-estatica) · [Índice](Home) · [Catálogo de instrucciones](Catalogo-de-instrucciones) →
