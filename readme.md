# compiler-learning

learning compilers, not building one, just trying to actually understand what's going on under the hood, documenting it here mostly for myself

---

## why

i've been hacking on a distributed quantum compiler on top of MLIR for a while and at some point it hit me — i had no idea what i was actually doing, like i *could* write passes, lower dialects, work with SSA, but ask me to explain why SSA looks the way it does from first principles or trace a lexer back to a DFA and i'd blank out

that felt wrong, still does

so i'm going back, properly this time, not for any exam or internship or whatever, just because i'm tired of using infrastructure i don't understand, compilers are basically the lowest software layer most people ever touch and i've been sitting on top of them without really looking down

this is just notes, don't expect anything structured

---

## okay but what is a compiler

a program that reads text and outputs another program, that's literally it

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

people have spent entire careers on just one of those boxes, register allocation alone has decades of research behind it, the Dragon Book is 1000+ pages and it's still not everything

what i keep coming back to is that every stage here is a *formal* thing, you're not guessing, you define the grammar, you define the rules, it works or it doesn't, no vibes, i find that kind of satisfying compared to most software work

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

### crafting interpreters (nystrom)

read this first, no debate

guy writes like an actual human, walks you through two full implementations, tree-walking interpreter in java and bytecode VM in C, by the end you've written a lexer, parser, resolver, garbage collector by hand with no libraries

the best part is it doesn't skip the hard stuff, closures, GC, you don't just read about them you actually see where the complexity comes from, most textbooks wave at this stuff and move on

also free online at craftinginterpreters.com, no excuse not to read it

### engineering a compiler (cooper & torczon)

this one actually made things make sense

cleaner than the dragon book, more practical, better written, the SSA chapter is the best explanation of phi functions i've found, it doesn't just define them it shows you *why they have to exist* which is the thing that actually matters, dataflow analysis and register allocation chapters are hard but worth it

if someone asked me which book explains how LLVM or GCC actually works, this one, not the dragon book

### dragon book (aho, lam, sethi, ullman)

look it's the classic, everyone knows it

real talk: it's a reference not a textbook, reading cover to cover is rough, dry prose, dated examples, it defines things without always telling you why, i wouldn't start here

but as a reference it's unbeatable, need the exact LR(1) table construction algorithm, dominance frontier definition, comprehensive list of classical optimizations, it's in there, i keep it open in a tab and ctrl+f my way through it

read cooper first, come back to this when you need to look something up, starting cold with the dragon book is how people give up

---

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

*compilers are the floor, everything else is furniture*
