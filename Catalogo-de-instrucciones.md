# 3. Catálogo de instrucciones

Este capítulo contiene la ISA del simulador desarrollado. Se han agrupado las instrucciones implementadas según su tipo y sus operandos.

## Contenido

- [3.1 Aritmética y lógica entera](Catalogo-Aritmetica-entera)

  ADD, ADDU, SUB, SUBU, MULT, MULTU, DIV, DIVU, AND, OR, XOR, SLL, SRL, SRA, NOP

- [3.2 Aritmética y lógica entera con inmediatos](Catalogo-Inmediatos)

  ADDI, ADDUI, SUBI, SUBUI, MULTI, DIVI, ANDI, ORI, XORI, SLLI, SRLI, SRAI, LHI

- [3.3 Comparaciones](Catalogo-Comparaciones)

  SEQ / SEQU, SNE / SNEU, SLT / SLTU, SGT / SGTU, SLE / SLEU, SGE / SGEU, SEQI / SEQUI, SLTI / SLTUI / SGTI / SGTUI / SLEI / SLEUI / SGEI / SGEUI / SNEI / SNEUI

- [3.4 Aritmética, comparaciones y conversiones de punto flotante](Catalogo-Punto-flotante)

  ADDF / SUBF / MULTF / DIVF, ADDD / SUBD / MULTD / DIVD, EQF / NEF / LTF / GTF / LEF / GEF / SLTF / SGTF / SLEF / SGEF, EQD / NED / LTD / GTD / LED / GED / SLTD / SGTD / SLED / SGED, CVTF2D / CVTD2F, CVTI2D / CVTI2F / CVTD2I / CVTF2I, MOVF / MOVD, MOVI2FP / MOVFP2I, MOVI2S / MOVS2I, MOVF2S / MOVS2F

- [3.5 Acceso a memoria](Catalogo-Memoria)

  LB, LBU, LH, LHU, LW, LF, LD, SB, SH, SW, SF, SD

- [3.6 Saltos y bifurcaciones](Catalogo-Saltos)

  BEQZ, BNEZ, BGTZ, BLTZ, BFPT, BFPF, J, JAL, JR, JALR

- [3.7 Instrucciones vectoriales](Catalogo-Vectoriales)

  ADDV / SUBV / MULTV / DIVV, ADDSV / SUBSV / MULTSV / DIVSV, ADDVS / SUBVS / MULTVS / DIVVS, SEQV / SNEV / SGTV / SLTV / SGEV / SLEV, SEQSV / SNESV / SGTSV / SLTSV / SGESV / SLESV, SEQVS / SNEVS / SGTVS / SLTVS / SGEVS / SLEVS, LV / SV, LVWS / SVWS, LVI / SVI, CVI, CVM, POP

- [3.8 Directivas](Catalogo-Directivas)

  .data, .text, .global, .word, .byte, .float, .double, .space, .ascii, .asciiz, .align

- [3.9 Llamadas al sistema](Catalogo-Llamadas-al-sistema)

  IAR, RFE, TRAP 0, TRAP 1, TRAP 2, TRAP 3, TRAP 4, TRAP 5, TRAP 6

---

← [Ejemplos de código](Ejemplos-de-codigo) · [Índice](Home) · [3.1 Aritmética y lógica entera](Catalogo-Aritmetica-entera) →
