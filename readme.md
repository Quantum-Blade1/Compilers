## what is a compiler?

a program that reads text and outputs another program,
but the pipeline to do that is actually pretty wild

```
source code
    |
[ Lexer ]              chops text into tokens
    |
[ Parser ]             builds a tree (AST) from those tokens
    |
[ Semantic Analysis ]  checks if the tree makes actual sense
    |
[ IR Generation ]      flattens the tree into intermediate representation
    |
[ Optimizer ]          rewrites IR to be faster without breaking it
    |
[ Code Generator ]     spits out real machine instructions
    |
something that runs
```

people have spent entire careers on just one of those boxes, register allocation alone has decades of research behind it

keep coming back to is that every stage you define the grammar, you define the rules, it works or it doesn't

---

## do compilers even matter anymore

yeah, weirdly more than before

**ml / ai**

pytorch, jax, tensorflow all have compilers inside them, torchDynamo, torchInductor, XLA, Triton, TVM, these exist because general purpose compilers were too slow for tensor ops on GPUs and TPUs so people built new ones specifically for that, when you call `torch.compile` something is lowering your python all the way to CUDA, that something is a compiler, if you want to understand why op fusion works the way it does you kinda need to know this stuff

and no, LLMs don't replace compilers, copilot generating code still produces *source text*, that text still gets compiled, if anything the more code gets auto-generated the more important it is that the compiler is correct and fast

**blockchain**

solidity compiles to EVM bytecode, optimizing that bytecode, formally verifying contracts, catching exploits before they happen, all compiler problems, a lot of the big DeFi hacks were really compiler behaviour that nobody understood properly

**quantum**

personal one, quantum circuits need to be mapped to physical qubits, transpiled to native gate sets, optimized for noise, MLIR is being used as backbone infra for exactly this because multi-level IR handles the multiple lowering stages really well, QIR, QASM, qiskit's transpiler, all compilers dressed up differently

compilers are just infrastructure, invisible, nobody talks about them, but everything runs on top of them

---

## the books

- crafting interpreters (nystrom)
- engineering a compiler (cooper & torczon)
- dragon book (aho, lam, sethi, ullman)

## order

```
crafting interpreters first (read + do the code)
engineering a compiler next (SSA + dataflow chapters especially)
dragon book as reference throughout
llvm kaleidoscope tutorial if you want to go backend
```

---

## links

- craftinginterpreters.com (free)
- llvm.org/docs/tutorial (kaleidoscope, actually good)
- mlir.llvm.org (if you're doing IR work)
- godbolt.org (paste code, see what actually gets emitted, endlessly useful)

---

