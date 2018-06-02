# Hashblock zkSNARK

* We are using the libsnark library.
* The mtxq balancing equation validation is the match transaction family is replaced with a zkSNARK protocol.

# Representing the balancing equation as R1CS constraints
General form of the equations where i:initiating quantity, n: ratio numerator quantity, d:ratio denominator quantity, r: reciprocating quantity.
<div>
i<sub>q</sub> * n<sub>q</sub> / d<sub>q</sub> = r<sub>q</sub> for q in {quantity value, quantity unit, quantity resource}
</div>

Rewrite as algebraic circuit.

<div>
i<sub>q</sub> * n<sub>q</sub> - d<sub>q</sub> * r<sub>q</sub> = 0 for q in {0..2}
</div>

Rewrite as conjuction of three balancing equation using a slack variable.

<div>
i<sub>q</sub> * n<sub>q</sub> - d<sub>q</sub> * r<sub>q</sub> + 1 = s<sub>q</sub> for q in {0..2}
</div>
<p></p>
<div>
product(s<sub>q</sub>) = 1 for q in {0..2}
</div>

Rewrite as statements of the form c = a * b

1. in<sub>0</sub> =  i<sub>0</sub> * n<sub>0</sub>
2. dr<sub>0</sub> =  d<sub>0</sub> * r<sub>0</sub>
3. indr<sub>0</sub> =  in<sub>0</sub> - dr<sub>0</sub>
4. s<sub>0</sub> =  indr<sub>0</sub> + 1

5. in<sub>1</sub> =  i<sub>1</sub> * n<sub>1</sub>
6. dr<sub>1</sub> =  d<sub>1</sub> * r<sub>1</sub>
7. indr<sub>1</sub> =  in<sub>1</sub> - dr<sub>1</sub>
8. s<sub>1</sub> =  indr<sub>1</sub> + 1

9. in<sub>2</sub> =  i<sub>2</sub> * n<sub>2</sub>
10. dr<sub>2</sub> =  d<sub>2</sub> * r<sub>2</sub>
11. indr<sub>2</sub> =  in<sub>2</sub> - dr<sub>2</sub>
12. s<sub>2</sub> =  indr<sub>2</sub> + 1

13. ss =  s<sub>0</sub> * s<sub>1</sub>
14. out =  s<sub>2</sub> * ss

Create R1CS as zkSNARK library relation.
