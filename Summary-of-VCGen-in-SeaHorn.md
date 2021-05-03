# Summary of VCGen in SeaHorn

## Program syntax

TODO: PHI+ should be PHI*?

```
P    ::= F
F    ::= fun main() BB+
BB   ::= L : PHI+ SELECT+ S+ BR?
BR   ::= br E, L,  L | br L
PHI  ::= R = phi [R, L]+ | M = phi [M, L]+
SELECT ::= R = select R, R, R | M = select R, M, M
S    ::= RDEF | MDEF | VS
RDEF ::=   R = E
         | R, M = alloca R, M
         | R, M = malloc R, M
         | R = load R, M
         | M = free R, M
MDEF ::= M = store R, R, M
VS   ::= assert R | assume R
E    ::= expressions
L    ::= label
R    ::= scalar register
M    ::= memory register
```

The program syntax is a simplified version of LLVM. Many features, including
types are elided. We assume that a program is a single function called `main`.
In practice, all functions are inlined, loops are unrolled, and global variables
are replaced by local variables.

A program `P` is a single function `main`. A function is a sequence of basic
blocks. A basic block `BB` is a sequence of the form: (a) a label, (b)
phi-nodes, (c) statements, and (c) an optional branch instruction.

Rather unusually, the language has two kids of registers: scalar and memory.
Scalar registers are the usual registers of scalar type. Memory registers are
maps from addresses to values. They represent a state of memory. Every memory
manipulating operation is annotated with the memory register it uses (reads) and
defines (writes). The details of these are explained later. Note that any
program can be put in this form by using a single memory register for all memory
operations.

The so called PHI-node instructions, represent phi-assignments. They are defined
for both scalar and memory registers. An equivalent form for expressing phi-assignments is gamma-assignments which are represented by SELECT-node instructions.

A definition statement `R = E` assigns to the register `R` the result of
expression `E`. We assume that `E` includes the usual set of expressions
including arithmetic, bitwise operations, and cast operations, and pointer
arithmetic.

There are two allocation statements `alloca` and `malloc` that allocate memory
on the stack and the heap, respectively. They are annotated with a memory
register in which memory is allocated, and a memory register that contains the
result.

The `load` and `store` statements are used to read and write memory,
respectively. In addition to the address to access an a value to write in the
case of `store`, they are annotated with a memory register they access.
Furthermore, `store` defines a new memory register that contains the memory
state after the operation.

The `assert`, `assume` represent the usual verification statements for
assertions an assumptions.

A program is well-formed if it satisfies the usual well-firmness conditions,
such as all registers are defined before use, all expressions are well-typed,
etc. We restrict to well-formed programs.

A programs can be seen as a Control Flow Graph over its basic blocks with edges
annotated by the statements in the basis-blocks. A program is loop-free if the
corresponding CFG has no cycles. We restrict to loop-free programs.

A program is in Memory Single Static Assignment (MemSSA) form if every register
appears in at most one definition. Note that this extends the usual SSA form
with explicit use-def chains over memory operations. For example, a `load` from
a memory register `M` is explicitly connected to the most recent (in program
execution order) `store` defining register `M`. This form is used by many modern
compilers. The key difference is that we allow for multiple memory registers,
but, one memory register per instruction. A program can be put into MemSSA form
using an alias analysis algorithm. We use SeaDsa, a variant of DSA for that.

## Pre-processing

The first step in VCGen is to simplify the program into a more restricted form.
This is done through a series of transformations. Let us follow along with an example that is transformed from `C`.

```
#include <seahorn/seahorn.h>
#include <stdint.h>
#include <stdlib.h>

bool nd_bool(void);
uint8_t nd_char(void);

int main() {
  uint8_t x = nd_char();
  assume(x > 0);
  assume(x < 10);
  uint8_t *p =
      nd_bool() ? malloc(2 * sizeof(uint8_t)) : malloc(sizeof(uint8_t));
  *p = x;
  *(p + 1) = 0;
  sassert(*p > -1 && *p < 10);
  sassert(*(p + 1) == 0);
  return 0;
}
```

### Source form
This is the starting program converted from the above `C` code.


```
define dso_local i32 @main() #0 {
  M0 = mem.init()
  R1, M1 = alloca sizeof(int), M0
  R2, M2 = alloca sizeof(char), M1
  R3, M3 = alloca sizeof(char *), M2
  M4 = store i32 0, R1, M3
  R4 = nd_char()
  M5 = store R4, R2, M4
  R5 = load R2, M5
  R6 = R5
  R7 = R6 > 0
  assume(R7)
  R8 = load R2, M5
  R9 = R8
  R10 = R9 < 10
  assume(R10)
  R11 = R3
  R12 = nd_bool()
  br i1 R12, label 13, label 15

13:
  R14, M6 = alloca 2 * sizeof(char), M5
  br label 17

15:
  R16, M7 = alloca sizeof(char), M5
  br label 17

17:
  M8 = phi [ M6, R13 ], [ M7, R15 ]
  R18 = phi [ R14, R13 ], [ R16, R15 ]
  M9 = store R18, R3, M8
  R19 = load R2, M9
  R20 = load R3, M9
  M10 = store R19, R20, M9
  R21 = load R3, M10
  R22 = R21 + 1
  M11 = store 0, R22, M10
  R23 = load R3, M11
  R24 = load R23, M11
  R25 = R24
  R26 = R25 > 0
  br R26, label 27, label 32

27:
  R28 = load R3, M11
  R29 = load R28, M11
  R30 = R29
  R31 = R30 < 10
  br R31, label 33, label 32

32:
  assert(false)
  br label 33

33:
  R34 = phi [ true, R27 ], [ false, R32 ]
  R35 = R34
  R36 = load R3, M11
  R37 = R36 + 1
  R38 = load R37, M11
  R39 = R38
  R40 = R39 == 0
  br R40, label 42, label 41

41:                                               ; preds = R33
  assert(false)
  br label 42

42:                                               ; preds = R41, R33
  R43 = phi i1 [ true, R33 ], [ false, R41 ]
  R44 = R43
  M12 = store 0, R1, M11
  R45 = R3
  R46 = load R1, M12
  ret i32 R46
}

```

### Single Assert Form (SA)
A program is in a Single Assert (SA) form if it contains only one `assert`
statement, and the statement appears as the last statement in the last basic
block. 

Every program can be transformed into SA form by adding a stack allocated
variable `error_flag` to keep track of whether an assert statement has failed,
and asserting that `error_flag` is false at the end of the program.

The program in SA form above has two `assert` statements. These `assert` statements are replaced by a jump to a `verifier.error` BB which has a single `assert` statement. 

```
;; SA
define main() {
entry:
  M0 = mem.init()
  R0 = nd_char()
  R1 = R0 > 0
  assume(R1)
  R2 = R0 < 10
  assume(R2)
  R3 = nd_bool()
  br i1 R3, label 4, label 5

4:         
  p2, M1 = alloca 2 * sizeof(char), M0
  br label 6

5:         
  p1, M2 = alloca sizeof(char), M0
  br label 6

6:         
  M3 = phi [ M1, R4 ], [ M2, R5 ]
  R7 = phi [ p2, R4 ], [ p1, R5 ]
  M4 = store R0, R7, M3
  R8 = R7 + 1
  M5 = store 0, R8, M4
  R9 = R0 > 0 && R0 < 10
  br R9, label 10, label Rverifier.error

10:
  assume(false)
  br label verifier.error

verifier.error:
  assert(false)
  ret 42
}
```

### Single Assume Single Assert Form (SASA)
A program is in a Single Assume Single Assert (SASA) form if it is in SA form,
contains a single `assume` statement immediately preceding the single `assert`
statement.

A program can be transformed to SASA form by adding a stack allocated variable
`assume_flag` to keep track the conjunction of values all of the assumptions
along an execution and using the single assume to check that the flag is true.

The source program above has two `assume` statements. These assumptions are accumulated over the program and stored in a single register `A`. This register is then passed to used in the `assume` statement. Thus a program with multiple `assume` statements now has a single assumption. 

```
;; SASA
define main() {
entry:
  M0 = mem.init()
  R0 = nd_char()
  R4 = R0 > 0 && R0 < 10
  R5 = nd_bool()
  br R5, label 6, label 7

6:
  p2, M1 = alloca 2 * sizeof(char), M0  ;; syntax is reg, out_mem = alloca size, in_mem
  br label 8

7:
  p1, M2 = alloca sizeof(char), M0
  br label 8

8:
  M3 = phi [ M1, R6 ], [ M2, R7 ]  ;; mem_reg phi node
  R9 = phi [ p2, R6 ], [ p1, R7 ] ;; scalar_reg phi node
  M4 = store R0, R9, M3
  R10 = R9 + 1
  M5 = store 0, R10, M4
  R11 = R0 > 0 && R0 < 10
  br i1 R11, label 12, label verifier.error

12:
  R13 = false
  br label verifier.error

verifier.error:
  A = phi [ R13, R12 ], [ R4, R8 ]
  assume(A)
  assert(0)
  ret i32 42
}
```

### Gated Single Static Assignment Form (GSSA)
A (loop-free) program is in a Gated Single Static Assignment (GSSA) form if it
contains no phi-statements. The name _gated_ comes from replacing PHI-nodes by
special GAMMA-nodes in the original paper (add cite). However, in practice, the
gates can be represented by ternary if-then-else expressions. In the case of
LLVM, these are called select, and have the form `x = select c, x, y`. 

There are known algorithms to compute GSSA from SSA form. We use ThinedGSSA form
from some paper (find citation).


This transformation takes the above program in SASA form and replace `phi` nodes with `gamma` nodes. When processing a GSSA program, the `br` statements are ignored.
```
;; gssa
define main() {
entry:
  M0 = mem.init()
  R0 = nd_char()
  R4 = R0 > 0 && R0 < 10
  R5 = nd_bool()
  br R5, label 6, label 7  ;; br ignored

6:
  p2, M1 = alloca 2 * sizeof(char), M0  ;; syntax is reg, out_mem = alloca size, in_mem
  br label 8

7:
  p1, M2 = alloca sizeof(char), M0
  br label 8  ;; br ignored

8:
  M3 = select R5, M1, M2  ;; mem_reg gssa node
  R9 = select R5, p2, p1  ;; scalar_reg gssa node
  M4 = store R0, R9, M3
  R10 = R9 + 1
  M5 = store i8 0, R10, M4
  R11 = R0 > 0 && R0 < 10
  br R11, label 12, label verifier.error  ;; br ignored

12:
  R13 = false
  br label verifier.error

verifier.error:
  A = select R11, R13, R4
  
  assume(A)
  assert(0)
  ret 42
}
```

### Pure Dataflow Form (DF)
A loop free program is in a Pure Dataflow form (PD) if it is in SASA form and
has a single basic block (and, therefore, no branch instructions). PD form can
be computed by first putting the program into SASA form, then GSSA form, and
removing all branch instructions and merging all other instructions into a
single basic block.

This transformation does away with BB's altogether. It takes a program in GSSA form and coalesces all BBs such that there remains a single BB only. Since `phi` statements have already been replaced by `select` statements, there are no control flow decisions needed in the below program.

```
;; PD
define main() {
entry:
  M0 = mem.init()
  R0 = nd_char()
  R4 = R0 > 0 && R0 < 10
  R5 = nd_bool()
  p2, M1 = alloca [2 x i8], M0  ;; syntax is reg, out_mem = alloca size, in_mem
  p1, M2 = alloca [1 x i8], M0
  M3 = select R5, M1, M2  ;; mem_reg gssa node
  R9 = select R5, p2, p1  ;; scalar_reg gssa node
  M4 = store i8 R0, i8* R9, M3
  R10 = R9 + 1
  M5 = store i8 0, i8* R10, M4
  R11 = R0 > 0 && R0 < 10
  R13 = false
  A = select R11, R13, R4
  assume(i1 A)
  assert(0)
  ret i32 42
}
```

### Reduced Pure Dataflow Form (DFCOI)
A program in PD form is reduced if every definition in it appears on a def-use
chain of either the assumption or the assertion. The transformation to put a
program into reduced form is called Cone of Influence (COI) reduction.

This transform reduces the number of instructions to be processed in DF program. A `(+)` in front of the statement denotes that the statement is considered in the COI, a `(-)` denotes it is not considered.
```
;; Reduced PD
define main() {
entry:
  (+)M0 = mem.init()
  (+)R0 = nd_char()
  (+)R4 = R0 > 0 && R0 < 10
  (+)R5 = nd_bool()
  (+)p2, M1 = alloca [2 x i8], M0  ;; syntax is reg, out_mem = alloca size, in_mem
  (+)p1, M2 = alloca [1 x i8], M0
  (-)M3 = select R5, M1, M2  ;; mem_reg gssa node - ignored
  (+)*R9 = select R5, p2, p1  ;; scalar_reg gssa node
  (-)M4 = store i8 R0, i8* R9, M3  ;; ignored
  (+)*R10 = R9 + 1
  (-)M5 = store i8 0, i8* R10, M4  ;; ignored
  (+)*R11 = R0 > 0 && R0 < 10
  (+)*R13 = false
  (+)*A = select R11, R13, R4
  (+)*assume(i1 A)
  (+)*assert(0)
  ret i32 42
}
```


## VCGen for Reduced Pure Dataflow Programs
A program in PD form is a sequence of definitions, followed by an `assume r0;
assert r1`, where `r0` and `r1` are some scalar registers. Let `sym` be symbolic
semantics for a definition. It maps a definition of the form `R = E` into a
symbolic equality `sym(R) = sym(E)`, where `sym(R)` is a symbolic variable
representing `R` and `sym(E)` is a symbolic expression corresponding to `E`. Let
`P` be a program in PD form of the form `D0 ... Dk ; assume r0 ; assert r1`.
Then, `sym(P)` is defined as `sym(D0) && ... && sym(Dk) && sym(r0) && !sym(r1)`.

__Theorem__: `sym(P)` is satisfiable iff `P` has an execution that satisfies the
assumption and violates the assertion.

Symbolic semantics of simple statements is straight forward. Semantics for
memory operations depends on memory representation. The details are illustrated
below. The exact semantics of array read `A[v]` and array write `A[v := p]`
depend on the memory representation. For simplicity of notation, we do not
distinguish between a register `r` and its symbolic variable `sym(r)`

```
sym(m1 = store v, p from m0)     ==  m1 = m0[v := p]
sym(r = load v from m0)          == r = m0[v]
sym(r = alloca s from m0 to m1)  == r = x && m1 = m0 , where x is a fresh address 
```
