Logical Operators
| Operator | Symbol | Example |
|---|---|---|
| AND | && | A = 10, B = 3 ; C = A&&B --> C = T && T --> C = 1 |
| OR  | \|\| |A = 10 B = 3 ; C = A \|\| B -- > C = T \|\| T --> C = 1 |
| NOT | ! | !A --> A = 0 |  


## Bitwise Right Shift Operator ( >> )

- Takes 2 operands 
- Bits of 1st operand are shifted to the right by the amount of the second operand
- Syntax:
    `operand1 >> operand2`
- When right shifting the number will be divided by 2

Example: 
    
    ```
    char a = 111
    char b = a >> 4
    b = ?

    a =>        0   1   1   0   1   1   1   1

    a >> 1 :    0   0   1   1   0   1   1   1

    a >> 2 :    0   0   0   1   1   0   1   1

    a >> 3 :    0   0   0   0   1   1   0   1

    a >> 4 :    0   0   0   0   0   1   1   0   Final result after shifting

    b = 0   0   0   0   0   1   1   0
    ```


##  Bitwise Left Shift Operator ( << )

- Takes 2 operands
- Bits of 1st operand are shifted to the left by the amount of the second operand
- Syntax:
    `operand1 << operand2 `
- When shifting left this will increase the value (multiply by 2)

Example:

```
char a = 111
    char b = a << 4
    b = ?

    a =>        0   1   1   0   1   1   1   1

    a >> 1 :    1   1   0   1   1   1   1   0

    a >> 2 :    1   0   1   1   1   1   0   0

    a >> 3 :    0   1   1   1   1   0   0   0

    a >> 4 :    1   1   1   1   0   0   0   0   Final result after shifting

    b = 1   1   1   1   0   0   0   0
```

## Aplications of bit wise shifting

- Bit masking of data along with other operators
- Used while clearing or setting bits


Example:

- **Setting a bit** on data. Lets say we want to set bit 5 of our data.

- Method 1: Finding a mask manually
    ```
    Data : 0 0 0 0 1 0 0 1  0x09
    mask : 0 0 0 1 0 0 0 0  0x10

    Data = Data | mask = 0x09 | 0x10 = 0 0 0 1 1 0 0 1 = 0x19

    ```
- Method 2: Using Left Shift operation

    ```
    Data : 0 0 0 0 1 0 0 1  0x09

    [1]  ; 0 0 0 0 0 0 0 1
    [1] << 5

    mask : 0 0 0 1 0 0 0 0  0x10

    Data = Data | (1 << 4) = 0x19
    ```

- **Clearing a bit** on data

- Method: We use left shift as in Method 2 above but this time we negate the shifted mask.

    ```
    Data : 0 0 0 1 1 0 0 1  0x19

    [1]  ; 0 0 0 0 0 0 0 1
    [1] << 5

    mask : 0 0 0 1 0 0 0 0  0x10

    ~mask: 1 1 1 0 1 1 1 1 

    Data = Data & ~(1<< 5)  = 0 0 0 0 1 0 0 1 = 0x09

    ```
