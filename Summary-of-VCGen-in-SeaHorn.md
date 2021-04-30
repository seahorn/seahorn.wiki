# Summary of VCGen in SeaHorn

## Program syntax

```
P    ::= F
F    ::= fun main() BB+
BB   ::= L : PHI+ S+ BR?
BR   ::= br E, L,  L | br L
PHI  ::= R = phi [R, L]+ | M = phi [M, L]+
S    ::= RDEF | MDEF | VS
RDEF ::=   R = E
         | R, M = alloca R, M
         | R, M = malloc R, M
         | R, M = load R, M
         | M = free R, M
MDEF ::= M = store R, R from M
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
for both scalar and memory registers.

A definition statement `R = E` assigns to the register `R` the result of
expression `E`. We assume that `E` includes the usual set of expressions
including arithmetic, bitwise operations, and cast operations, and pointer
arithmetic. We write `R in E` to indicate that a register `R` appears in
an expression `E`. __TODO: where is this needed?__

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
This is done through a series of transformations. Let us follow along with an example that is transformed from C.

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

### Single Assert Form
A program is in a Single Assert (SA) form if it contains only one `assert`
statement, and the statement appears as the last statement in the last basic
block. 

Every program can be transformed into SA form by adding a stack allocated
variable `error_flag` to keep track of whether an assert statement has failed,
and asserting that `error_flag` is false at the end of the program.

```
;; SA
define main() {
entry:
  M0 = mem.init()
  %0 = nd_char()
  %1 = %0 != 0
  assume(i1 %1)
  %2 = %0 < 10
  assume(i1 %2)
  %3 = nd_bool()
  br i1 %3, label %4, label %5

4:         
  %malloc2.i, M1 = alloca [2 x i8], M0
  br label %6

5:         
  %malloc1.i, M2 = alloca [1 x i8], M0
  br label %6

6:         
  M3 = phi [ M1, %4 ], [ M2, %5 ]
  %7 = phi i8* [ %malloc2.i, %4 ], [ %malloc1.i, %5 ]
  M4 = store i8 %0, i8* %7, align 1, M3
  %8 = %7 + 1
  M5 = store i8 0, i8* %8, M4
  %9 = %0 < 10
  br i1 %9, label %10, label %verifier.error

10:
  assume(false)
  br label %verifier.error

verifier.error:
  assert(false)
  ret i32 42
}
```

### Single Assume Single Assert Form
A program is in a Single Assume Single Assert (SASA) form if it is in SA form,
contains a single `assume` statement immediately preceding the single `assert`
statement.

A program can be transformed to SASA form by adding a stack allocated variable
`assume_flag` to keep track the conjunction of values all of the assumptions
along an execution and using the single assume to check that the flag is true.

```
;; SASA
define main() {
entry:
  M0 = mem.init()
  %0 = nd_char()
  %4 = %0 > 0 && %0 < 10
  %5 = nd_bool()
  br i1 %5, label %6, label %7

6:
  %malloc2.i, M1 = alloca [2 x i8], M0  ;; syntax is reg, out_mem = alloca size, in_mem
  br label %8

7:
  %malloc1.i, M2 = alloca [1 x i8], M0
  br label %8

8:
  M3 = phi [ M1, %6 ], [ M2, %7 ]  ;; mem_reg phi node
  %9 = phi [ %malloc2.i, %6 ], [ %malloc1.i, %7 ] ;; scalar_reg phi node
  M4 = store i8 %0, i8* %9, M3
  %10 = %9 + 1
  M5 = store i8 0, i8* %10, M4
  %11 = %0 < 10
  br i1 %11, label %12, label %verifier.error

12:
  %13 = false
  br label %verifier.error

verifier.error:
  %assume.flag.0 = phi [ %13, %12 ], [ %4, %8 ]
  assume(i1 %assume.flag.0)
  assert(0)
  ret i32 42
}
```

### Gated Single Static Assignment Form
A (loop-free) program is in a Gated Single Static Assignment (GSSA) form if it
contains no phi-statements. The name _gated_ comes from replacing PHI-nodes by
special GAMMA-nodes in the original paper (add cite). However, in practice, the
gates can be represented by ternary if-then-else expressions. In the case of
LLVM, these are called select, and have the form `x = select c, x, y`. 

There are known algorithms to compute GSSA from SSA form. We use ThinedGSSA form
from some paper (find citation).

```
;; gssa
define main() {
entry:
  M0 = mem.init()
  %0 = nd_char()
  %4 = %0 > 0 && %0 < 10
  %5 = nd_bool()
  br i1 %5, label %6, label %7  ;; br ignored

6:
  %malloc2.i, M1 = alloca [2 x i8], M0  ;; syntax is reg, out_mem = alloca size, in_mem
  br label %8

7:
  %malloc1.i, M2 = alloca [1 x i8], M0
  br label %8  ;; br ignored

8:
  M3 = select %5, M1, M2  ;; mem_reg gssa node
  %9 = select %5, %malloc2.i, %malloc1.i  ;; scalar_reg gssa node
  M4 = store i8 %0, i8* %9, M3
  %10 = %9 + 1
  M5 = store i8 0, i8* %10, M4
  %11 = %0 < 10
  br i1 %11, label %12, label %verifier.error  ;; br ignored

12:
  %13 = false
  br label %verifier.error

verifier.error:
  %assume.flag.0 = select %11, %13, %4
  
  assume(i1 %assume.flag.0)
  assert(0)
  ret i32 42
}
```

### Pure Dataflow Form
A loop free program is in a Pure Dataflow form (PD) if it is in SASA form and
has a single basic block (and, therefore, no branch instructions). PD form can
be computed by first putting the program into SASA form, then GSSA form, and
removing all branch instructions and merging all other instructions into a
single basic block.

```
;; PD
define main() {
entry:
  M0 = mem.init()
  %0 = nd_char()
  %4 = %0 > 0 && %0 < 10
  %5 = nd_bool()
  %malloc2.i, M1 = alloca [2 x i8], M0  ;; syntax is reg, out_mem = alloca size, in_mem
  %malloc1.i, M2 = alloca [1 x i8], M0
  M3 = select %5, M1, M2  ;; mem_reg gssa node
  %9 = select %5, %malloc2.i, %malloc1.i  ;; scalar_reg gssa node
  M4 = store i8 %0, i8* %9, M3
  %10 = %9 + 1
  M5 = store i8 0, i8* %10, M4
  %11 = %0 < 10
  %13 = false
  %assume.flag.0 = select %11, %13, %4
  assume(i1 %assume.flag.0)
  assert(0)
  ret i32 42
}
```

### Reduced Pure Dataflow Form
A program in PD form is reduced if every definition in it appears on a def-use
chain of either the assumption or the assertion. The transformation to put a
program into reduced form is called Cone of Influence (COI) reduction.

A `(+)` in front of the statement denotes that the statement is considered in the COI, a `(-)` denotes it is not considered.
```
;; Reduced PD
define main() {
entry:
  (+)M0 = mem.init()
  (+)%0 = nd_char()
  (+)%4 = %0 > 0 && %0 < 10
  (+)%5 = nd_bool()
  (+)%malloc2.i, M1 = alloca [2 x i8], M0  ;; syntax is reg, out_mem = alloca size, in_mem
  (+)%malloc1.i, M2 = alloca [1 x i8], M0
  (-)M3 = select %5, M1, M2  ;; mem_reg gssa node - ignored
  (+)*%9 = select %5, %malloc2.i, %malloc1.i  ;; scalar_reg gssa node
  (-)M4 = store i8 %0, i8* %9, M3  ;; ignored
  (+)*%10 = %9 + 1
  (+)M5 = store i8 0, i8* %10, M4  ;; ignored
  (+)*%11 = %0 < 10
  (+)*%13 = false
  (+)*%assume.flag.0 = select %11, %13, %4
  (+)*assume(i1 %assume.flag.0)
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
