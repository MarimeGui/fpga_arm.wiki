Liste des instructions à implémanter, et comment.

Page 36 du Armv7-M Architecture Reference Manual pour les définitons de flags.

Page 178 du Armv7-M Architecture Reference Manual pour les conditions du branch.

Page 186 du Armv7-M Architecture Reference Manual pour toutes les instructions codées en 16 bits.

Sur cette page, seulement les instructions encodées en 16 bits.

Dans notre cas, les flags seront toujours actualisés, sauf cas contraires indiqués.

Nous ignorons les IT blocks.

# ADC
Add with Carry
## Entre registres

```0b0100000101aaabbb```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |

```a <= a + b```

# ADD
## Entre Registres

```0b0001100aaabbbccc```

```c <= a + b```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | LHS  |
| b  | RHS  |
| c  | Registre de destination |

## Entre Nombre et Registre

```0b0001110aaabbbccc```

```c <= #a + b```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Nombre direct |
| b  | RHS  |
| c  | Registre de destination |

## Ajoute à un registre

```0b00110aaabbbbbbbb```

```a <= a + #b```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Nombre direct  |

## SP et Immediate vers Registre

```0b10101aaabbbbbbbb```

```a <= SP + #b```

**Ne met pas à jour les flags.**

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Nombre direct |

## SP et Immediate

```0b101100000aaaaaaa```

```SP <= SP + #a```

**Ne met pas à jour les flags.**

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Nombre direct |

# ADR

```0b10100aaabbbbbbbb```

```a <= PC + #b```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Nombre direct |

# AND

```0b0100000000aaabbb```

```b <= b AND a```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |

# ASR
Arithmetic shift right

Presque comme un LSR mais particulier.

```0b00010aaaaabbbccc```

```c <= b >> a```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Immediate UInt |
| b  | Registre |
| c  | Registre |

# B

```0b11100aaaaaaaaaaa```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | Immediate Signed |

# BXX
Branch

| Mnémonique | Code | Descirpiton | Flags |
| ------------- | ------------- | ------------- | ------------- |
| BEQ | ```0b11010000aaaaaaaa``` | Equal | Z = 1 |
| BNE | ```0b11010001aaaaaaaa``` | Not Equal | Z = 0 |
| BCS | ```0b11010010aaaaaaaa``` | Carry Set | C = 1 |
| BCC | ```0b11010011aaaaaaaa``` | Carry Clear | C = 0 |
| BMI | ```0b11010100aaaaaaaa``` | Minus, Negative | N = 1 |
| BPL | ```0b11010101aaaaaaaa``` | Plus, positive or zero | N = 0 |
| BVS | ```0b11010110aaaaaaaa``` | Overflow | V = 1 |
| BVC | ```0b11010111aaaaaaaa``` | No Overflow | V = 0 |
| BHI | ```0b11011000aaaaaaaa``` | Unsigned Integer | C = 1 AND Z = 0 |
| BLS | ```0b11011001aaaaaaaa``` | Unsigned lower or same | C = 0 OR Z = 1 |
| BGE | ```0b11011010aaaaaaaa``` | Signed greater than or equal | N = V |
| BLT | ```0b11011011aaaaaaaa``` | Signed less than | N != V |
| BGT | ```0b11011100aaaaaaaa``` | Signed greater than | Z = 0 AND N = V |
| BLE | ```0b11011101aaaaaaaa``` | Signed less than or Equal | Z = 1 OR N != V |
| (BAL) | ```0b11011110aaaaaaaa``` | Always (Unconditional, invalid) | None |

| Paramètre | Description |
| ------------- | ------------- |
| a  | Destination (entier signé) |

# BIC

Bit Clear Regsiter

```0b0100001110aaabbb```

```b <= b AND !a```

| Paramètre | Description |
| ------------- | ------------- |
| a  | Register |
| b  | Register |

# BKPT

Pas utile.

# BLX

```0b010001111aaaa000```

Surement pas utile.

| Paramètre | Description |
| ------------- | ------------- |
| a  | Register |

# BX

```0b010001110aaaa000```

| Paramètre | Description |
| ------------- | ------------- |
| a  | Register |

# CBZ, CBNZ

Passe pour le moment

# CMN

```0b0100001011aaabbb```

Effectue a + b sans stocker le résultat mais met à jour les flags.

| Paramètre | Description |
| ------------- | ------------- |
| a  | Register |
| b  | Register |

# CMP

## Register to Register

```0b0100001010aaabbb```

Effectue b - a sans stocker le résultat mais met à jour les flags.

| Paramètre | Description |
| ------------- | ------------- |
| a  | Register |
| b  | Register |

## Register to Immediate

```0b00101aaabbbbbbbb```

a - b, sans stockage du résultat mais mise à jour des flags.

| Paramètre | Description |
| ------------- | ------------- |
| a  | Register |
| b  | Immediate 8 |

# CPS

Passe pour l'instant.

# EOR

```0b0100000001aaabbb```

b <= b XOR a

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |

# IT

Passe pour l'instant.

# LDM

Passe pour l'instant.

# LDR

## Immediate

### Registre normaux

```0b01101aaaaabbbccc```

Rc <= [Rb]+a 

| Paramètre | Description |
| ------------- | ------------- |
| a  | Entier signé |
| b  | Registre |
| c  | Registre |

### Pour SP

```0b10011aaabbbbbbbb```

Ra <= [SP]+b

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre|
| b  | Entier signé|

## Litteral

```0b01001aaabbbbbbbb```

Ra <= PC +b

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Entier signé |

 ## Register

```0b0101100aaabbbccc```

Rc <= [Rb] + Ra

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |
| c  | Registre |

# LDRB

Passe pour l'instant.

# LDRH

Passe pour l'instant.

#LDRSB

Passe pour l'instant.

#LDRSH

Passe pour l'instant.

# LSL

## Immediate

```0b00000aaaaabbbccc```

Rc <= Rb << a

| Paramètre | Description |
| ------------- | ------------- |
| a  | Entier 5 |
| b  | Registre |
| c  | Registre |

## Register 

```0b0100000010aaabbb```

Rb <= Rb << Ra

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |

# LSR

## Immediate 

```0b00001aaaaabbbccc```

Rb <= Rb >> a+1

| Paramètre | Description |
| ------------- | ------------- |
| a  | Entier nonsigné |
| b  | Registre |

 ## Register

```0b0100000011aaabbb```


Rb <= Rb >> Ra

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |


# MOV
## Immediate

```0b00100aaabbbbbbbb```

Ra <= b

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Entier |

## Register

```0b0000000000aaabbb```
Rb <= Ra

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |

Il existe d'autres formes de MOV mais nous ne les implémentons pas.


# MUL

```0b0100001101aaabbb```

Rb <= Ra*Rb

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |


# MVN

## Immediate

Pas de forme en 16 bits.

## Register

```0b0100001111aaabbb```

Rb <= !Ra

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |


# NOP

Ne fait RIEN!

```0b1011111100000000```

# ORR

```0b0100001100aaabbb```
Rb <= Rb OR Ra

| Paramètre | Description |
| ------------- | ------------- |
| a  | Registre |
| b  | Registre |

# POP

```0b1011110abbbbbbbb```

| Paramètre | Description |
| ------------- | ------------- |
| a | Si 1, PC sélectionné |
| b | Liste des registres sélectionnés |

Table des bits de séléction (b) dessous.

| Bit | Registre |
| ------------- | ------------- |
| 0 | R0 |
| 1 | R1 |
| 2 | R2 |
| 3 | R3 |
| 4 | R4 |
| 5 | R5 |
| 6 | R6 |
| 7 | R7 |

# PUSH

```0b1011010abbbbbbbb```

| Paramètre | Description |
| ------------- | ------------- |
| a | Si 1, PC sélectionné |
| b | Liste des registres sélectionnés |

Table des bits de séléction (b) dessous.

| Bit | Registre |
| ------------- | ------------- |
| 0 | R0 |
| 1 | R1 |
| 2 | R2 |
| 3 | R3 |
| 4 | R4 |
| 5 | R5 |
| 6 | R6 |
| 7 | R7 |

# REV

```0b100010111aaabbb```

Rb <= Renverse_byte_order(Ra)

Par exemple, en divisant le registre en 4 bytes : ```ABCD``` devient ```DCBA``.

| Paramètre | Description |
| ------------- | ------------- |
| a | Registre |
| b | Registre |

# REV16

```0b1011101001aaabbb```

Rb <= Renverse_2byte_par_2byte(Ra)

Par exemple, en divisant le registre en 4 bytes : ```ABCD``` devient ```BADC``.

| Paramètre | Description |
| ------------- | ------------- |
| a | Registre |
| b | Registre |

# REVSH

```0b1011101011aaabbb```

Rb <= bizarrerie de Ra

Par exemple, en divisant le registre en 4 bytes : ```ABCD``` devient ```XXDC`` où XX est 0x00 si MSB de D est 0 et 0xFF sinon.

| Paramètre | Description |
| ------------- | ------------- |
| a | Registre |
| b | Registre |

# ROR

```0b0100000111aaabbb```

(rotate right)

Rb <= Rb ROR Ra

| Paramètre | Description |
| ------------- | ------------- |
| a | Registre |
| b | Registre |

# RSB

## Immediate

```0b0100001001aaabbb```

Pas implémenté pour l'instant

# SBC

## Immediate

Pas implémenté en 16

## Register

```0b0100000110aaabbb`

Pas implémenté

# SEV

NON

# STM

Non implémenté

# STR

## Immediate

### T1

```0b01100aaaaabbbccc```

[Rb + a] <= Rc

| Paramètre | Description |
| ------------- | ------------- |
| a | Entier |
| b | Registre |
| c | Registre |

### T2

```0b10010aaabbbbbbbb```

[b] <= Ra

| Paramètre | Description |
| ------------- | ------------- |
| a | Registre |
| b | Valeur adresse mémoire |

## Register

```0b0101000aaabbbccc```

[Rb + Ra] <= Rc

| Paramètre | Description |
| ------------- | ------------- |
| a | Registre |
| b | Registre |
| c | Registre |

# STRB

## Immediate

```0b01110aaaaabbbccc```

[Rb +a] <= Les 8 bits de poids faible de Rc

| Paramètre | Description |
| ------------- | ------------- |
| a | Entier |
| b | Registre |
| c | Registre |

## Register

```0b0101010aaabbbccc```

[Rb +Ra] <= Les 8 bits de poids faible de Rc

| Paramètre | Description |
| ------------- | ------------- |
| a | Registre |
| b | Registre |
| c | Registre |


# STRH

## Immediate (p397)

# SUB

## Entre Registres

```0b0001101aaabbbccc```

```c <= b - a```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | RHS  |
| b  | LHS  |
| c  | Registre de destination |

## Immediate 3

```0b0001111aaabbbccc```

```c <= b - a```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | RHS  |
| b  | LHS  |
| c  | Registre de destination |

## Immediate 8

```0b00111aaabbbbbbbb```

```a <= a - b```

| Paramètre  | Description |
| ------------- | ------------- |
| a  | RHS  |
| b  | LHS  |
| c  | Registre de destination |