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
| b  | Registre |

# B
Branch

```0b1101aaaabbbbbbbb```



| Paramètre | Description |
| ------------- | ------------- |
| a  | Condition |
| b  | Destination (entier signé) |

| Mnémonique | Code | Descirpiton | Flags |
| ------------- | ------------- | ------------- | ------------- |
| BEQ | ```0b0000``` | Equal | Z = 1 |
| BNE | ```0b0001``` | Not Equal | Z = 0 |
| BCS | ```0b0010``` | Carry Set | C = 1 |
| BCC | ```0b0011``` | Carry Clear | C = 0 |
| BMI | ```0b0100``` | Minus, Negative | N = 1 |
| BPL | ```0b0101``` | Plus, positive or zero | N = 0 |
| BVS | ```0b0110``` | Overflow | V = 1 |
| BVC | ```0b0111``` | No Overflow | V = 0 |
| BHI | ```0b1000``` | Unsigned Integer | C = 1 AND Z = 0 |
| BLS | ```0b1001``` | Unsigned lower or same | C = 0 OR Z = 1 |
| BGE | ```0b1010``` | Signed greater than or equal | N = V |
| BLT | ```0b1011``` | Signed less than | N != V |
| BGT | ```0b1100``` | Signed greater than | Z = 0 AND N = V |
| BLE | ```0b1101``` | Signed less than or Equal | Z = 1 OR N != V |
| B | ```0b1110``` | Always (Unconditional) | None |