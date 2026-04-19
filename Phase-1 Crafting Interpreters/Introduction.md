# Crafting Interpreters - My Notes

> *"Fairy tales are more than true: not because they tell us that dragons exist, but because they tell us that dragons can be beaten."*
> — Neil Gaiman

---

## Chapter 1 - Introduction

### What is this book about?

This book is about **building interpreters** for programming languages - from scratch, step by step.

It also touches on **language design** - not just how to implement a language, but how to think about building one worth implementing.

The approach here is **learn by doing**. No drowning in theory first. We write code, run it, break it, fix it - and *that's* how the concepts stick.

---

### What will we actually build?

We'll build **two complete interpreters** for a language called **Lox**:

| Interpreter | Language | Focus |
|-------------|----------|-------|
| `jlox` | Java | Correctness & concepts |
| `clox` | C | Performance & low-level understanding |

Every single line of code is included in the book. No black boxes.

---

### Why learn this stuff at all?

#### 1. Little languages (DSLs) are everywhere

Not every language needs to be Python or Rust. There are thousands of **domain-specific languages (DSLs)** - small, purpose-built languages for specific tasks:

- Config files (YAML, TOML)
- Template engines (Jinja, Handlebars)
- Query languages (SQL, GraphQL)
- Scripting layers inside apps

Almost every large software project ends up needing *some* kind of parser or mini-language. Knowing how these work means you can build, debug, and maintain them - instead of being confused by them.

#### 2. It makes you a sharper programmer

Building an interpreter forces you to deeply understand:

- Recursion
- Dynamic arrays
- Trees and graphs
- **Hash tables** (you'll build one from scratch - and finally *really* get it)

Think of it like training with weights strapped to your ankles. After this, regular programming feels lighter and faster.

#### 3. It's not magic - it never was

There's a myth that compilers and interpreters are some dark arcane art only wizards understand. The author felt that way too for years, and it kept him away from this field for a long time.

**The truth:** It's just code. The people who build languages are just people.

There are some techniques you don't see elsewhere, and some parts are genuinely tricky - but nothing you can't handle.

---

### How the book is structured

**Part 1 (this part):** Orientation - learn the vocabulary, get introduced to Lox.

**Part 2:** Build `jlox` - the Java interpreter. Focus on getting things *correct*.

**Part 3:** Build `clox` - the C interpreter. Focus on getting things *fast*.

Each chapter follows the same pattern:
1. Pick one language feature
2. Explain the concepts behind it
3. Walk through the implementation

By the end of the first chapter, you already have a working program. It grows chapter by chapter until you have a complete language.

#### Special sections in each chapter:

- **Snippets** - precise code to add, with context showing exactly where it goes
- **Asides** - historical background, trivia, rabbit holes (optional but interesting)
- **Challenges** - exercises that push you *beyond* the chapter, make you explore on your own
- **Design Notes** - essays on the human side of language design (naming, usability, tradeoffs)

---

### The Two Interpreters in Detail

#### `jlox` - Java Interpreter (Part 2)

- Written in **Java**
- High-level, object-oriented - easy to follow
- Focus: implement the language **correctly**
- Java handles memory management, data structures, etc. for us
- Great for understanding *what* the interpreter does

#### `clox` - C Interpreter (Part 3)

- Written in **C**
- Low-level - we see every byte, every pointer
- We implement our **own** dynamic arrays, hash tables, and garbage collector
- Includes a **compiler that translates Lox to bytecode**, then executes it
  - Same technique used by: Lua, Python, Ruby, PHP
- Focus: make it **fast**, and understand *how* it works at the hardware level

---

### Key Concept: Compiler vs Interpreter

> A **compiler** reads files in one language, translates them, and outputs files in another language.

You can write a compiler in any language - even the same language it compiles. This is called **self-hosting**.

#### Bootstrapping 

The process of getting a self-hosted compiler off the ground:

1. Write a compiler for Language X in Language Y (some other language you already have)
2. Use that to compile your Language X compiler once
3. Now use the compiled version of your own compiler to compile future versions
4. Discard the original Y-based compiler

You're "pulling yourself up by your own bootstraps."

---

### Lox - The Language We're Building

Lox is a full-featured, dynamically-typed scripting language created specifically for this book.

More details about Lox come in the next chapter - but for now, know that it's real, expressive, and interesting enough to be worth implementing twice.

---

### Naming Your Language - Design Note

One of the hardest parts of creating a language is naming it. A good name should be:

1. **Not already taken** - avoid legal and social conflicts
2. **Easy to pronounce** - keep it short, people will say it constantly
3. **Searchable** - rare enough that Googling it brings up your docs
4. **Culturally neutral** - check that it doesn't carry negative meanings elsewhere

> *Example:* The language "Nimrod" was renamed to "Nim" because too many people associated "Nimrod" with an insult (thanks, Bugs Bunny).

The name itself matters less than you think. What matters is that it's reasonably unique and memorable. The rest is execution.

---

### My Takeaways

- This is a **hands-on** book. Don't try to memorize theory - build things.
- The two-interpreter approach is smart: learn *what* first (jlox), then learn *how* at the hardware level (clox).
- DSLs are real-world useful - this isn't just academic.
- The "magic" around compilers is a myth. It's learnable. It's just code.

---

*Next up → Chapter 2: A Map of the Territory*

# Chapter 1 - Challenges

---

## Challenge 1 - DSLs Used to Write This Book

> *"There are at least six domain-specific languages used in the little system I cobbled together to write and publish this book. What are they?"*

The author built a custom toolchain to write and publish Crafting Interpreters. Along the way, he used several DSLs without maybe even thinking of them as "languages" - but they are.

| # | DSL | What it does |
|---|-----|-------------|
| 1 | **Markdown** | The prose content of the book is written in Markdown - a DSL for formatting text |
| 2 | **XML / HTML** | Used for structuring the web version of the book |
| 3 | **CSS** | A DSL for styling the HTML output |
| 4 | **Make / Makefile** | A DSL for defining build rules and automating compilation |
| 5 | **Regex (Regular Expressions)** | Used in scripts for text processing and code snippet extraction |
| 6 | **Lox itself** | The language being designed and implemented throughout the book is itself a DSL of sorts - a purpose-built scripting language |

> **Key insight:** DSLs are everywhere. The moment you write a `.yaml` config, a `Makefile`, a regex pattern, or a `SELECT` query - you're using a domain-specific language. Most programmers use several every single day without thinking about it.

---

## Challenge 2 - Hello, World! in Java

> *"Get a 'Hello, world!' program written and running in Java."*

### The Program

```java
// HelloWorld.java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}
```

### How to Compile & Run

```bash
# Compile
javac HelloWorld.java

# Run
java HelloWorld

# Output
Hello, world!
```

### What's actually happening here?

| Part | What it means |
|------|--------------|
| `public class HelloWorld` | Java requires every file to have a class matching the filename |
| `public static void main(String[] args)` | The entry point - JVM looks for exactly this signature to start execution |
| `System.out.println(...)` | Calls the `println` method on `stdout` - prints a line to the terminal |
| `javac` | The **Java compiler** - translates `.java` source → `.class` bytecode |
| `java` | The **JVM** - executes the `.class` bytecode |

### The Compile → Run Pipeline (important concept!)

```
HelloWorld.java
      │
      ▼  javac (compiler)
HelloWorld.class   ← bytecode (not machine code, not source code)
      │
      ▼  java (JVM)
   Output on screen
```

> Java compiles to **bytecode**, not native machine code. The JVM then interprets (or JIT-compiles) that bytecode at runtime. This is relevant later - `clox` will do something similar with its own bytecode!

### Using a Debugger (IntelliJ / VS Code)

Steps to step through your program:
1. Set a **breakpoint** on the `System.out.println` line (click the gutter in your IDE)
2. Run in **Debug mode** (not Run mode)
3. The program pauses at the breakpoint
4. Use **Step Over (F8)** to execute the current line
5. Inspect variables in the **Variables panel**

> Getting comfortable with a debugger early is worth it. When your interpreter has a bug later, `println` debugging will only get you so far.

---

## Challenge 3 - Hello, World! in C + Doubly Linked List

> *"Do the same thing for C. Define a doubly-linked list of heap-allocated strings. Write functions to insert, find, and delete items from it."*

### Hello, World! in C

```c
// hello.c
#include <stdio.h>

int main() {
    printf("Hello, world!\n");
    return 0;
}
```

```bash
# Compile
gcc hello.c -o hello

# Run
./hello

# Output
Hello, world!
```

---

### Doubly Linked List - The Concept

A **doubly linked list** is a chain of nodes where each node knows about both its **next** and **previous** neighbor.

```
NULL ← [A] ⇄ [B] ⇄ [C] → NULL
        ↑               ↑
       head            tail
```

Each node holds:
- A **string** (heap-allocated with `malloc`)
- A pointer to the **next** node
- A pointer to the **previous** node

This is different from an array - nodes live scattered in heap memory and are connected only through pointers.

---

### The Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// ── Node ─────────────────────────────────────────────────────────────────────
typedef struct Node {
    char        *data;   // heap-allocated string
    struct Node *prev;
    struct Node *next;
} Node;

// ── List ─────────────────────────────────────────────────────────────────────
typedef struct {
    Node *head;
    Node *tail;
    int   size;
} DoublyLinkedList;

// ── Helper: create a new heap-allocated node ──────────────────────────────────
static Node *make_node(const char *str) {
    Node *n = malloc(sizeof(Node));
    n->data = malloc(strlen(str) + 1);  // +1 for null terminator '\0'
    strcpy(n->data, str);
    n->prev = NULL;
    n->next = NULL;
    return n;
}

// ── Insert at tail ────────────────────────────────────────────────────────────
void insert(DoublyLinkedList *list, const char *str) {
    Node *n = make_node(str);
    if (list->tail == NULL) {            // list is empty
        list->head = list->tail = n;
    } else {
        n->prev          = list->tail;
        list->tail->next = n;
        list->tail       = n;
    }
    list->size++;
}

// ── Find: returns first matching node, or NULL ────────────────────────────────
Node *find(DoublyLinkedList *list, const char *str) {
    Node *cur = list->head;
    while (cur) {
        if (strcmp(cur->data, str) == 0) return cur;
        cur = cur->next;
    }
    return NULL;
}

// ── Delete: removes first occurrence of str ───────────────────────────────────
int delete(DoublyLinkedList *list, const char *str) {
    Node *n = find(list, str);
    if (!n) return 0;  // not found

    if (n->prev) n->prev->next = n->next;
    else         list->head    = n->next;  // n was the head

    if (n->next) n->next->prev = n->prev;
    else         list->tail    = n->prev;  // n was the tail

    free(n->data);  // free the string first
    free(n);        // then free the node
    list->size--;
    return 1;
}

// ── Print the list ─────────────────────────────────────────────────────────────
void print_list(DoublyLinkedList *list) {
    printf("List (%d): ", list->size);
    Node *cur = list->head;
    while (cur) {
        printf("[%s]", cur->data);
        if (cur->next) printf(" <-> ");
        cur = cur->next;
    }
    printf("\n");
}

// ── Free all nodes ─────────────────────────────────────────────────────────────
void free_list(DoublyLinkedList *list) {
    Node *cur = list->head;
    while (cur) {
        Node *next = cur->next;
        free(cur->data);
        free(cur);
        cur = next;
    }
    list->head = list->tail = NULL;
    list->size = 0;
}

// ── Tests ──────────────────────────────────────────────────────────────────────
int main() {
    DoublyLinkedList list = {NULL, NULL, 0};

    printf("=== INSERT ===\n");
    insert(&list, "lox");
    insert(&list, "clox");
    insert(&list, "jlox");
    print_list(&list);  // [lox] <-> [clox] <-> [jlox]

    printf("\n=== FIND ===\n");
    Node *found = find(&list, "clox");
    printf("find('clox')  → %s\n", found ? found->data : "NOT FOUND");
    Node *miss = find(&list, "python");
    printf("find('python') → %s\n", miss ? miss->data : "NOT FOUND");

    printf("\n=== DELETE ===\n");
    delete(&list, "clox");
    print_list(&list);  // [lox] <-> [jlox]
    delete(&list, "lox");
    print_list(&list);  // [jlox]
    delete(&list, "jlox");
    print_list(&list);  // (empty)

    free_list(&list);
    return 0;
}
```

### Compile & Run

```bash
gcc -Wall dll.c -o dll
./dll
```

### Expected Output

```
=== INSERT ===
List (3): [lox] <-> [clox] <-> [jlox]

=== FIND ===
find('clox')  → clox
find('python') → NOT FOUND

=== DELETE ===
List (2): [lox] <-> [jlox]
List (1): [jlox]
List (0):
```

---

### Key Concepts Practiced

#### Heap allocation with `malloc`
```c
Node *n = malloc(sizeof(Node));
```
- `malloc` reserves memory on the **heap** (not the stack)
- Returns a raw pointer - you own this memory now
- You **must** `free()` it when done, or you get a memory leak

#### Why `strlen(str) + 1`?
```c
n->data = malloc(strlen(str) + 1);
```
- C strings end with a null terminator `'\0'`
- `strlen` doesn't count it - so you add 1 manually
- Forgetting this = **buffer overflow** (classic C bug)

#### The delete function — pointer surgery
```
Before deleting B:   [A] ⇄ [B] ⇄ [C]
After deleting B:    [A] ⇄ [C]

Steps:
  A->next = C   (skip over B going forward)
  C->prev = A   (skip over B going backward)
  free(B)
```
Edge cases handled: deleting the **head**, deleting the **tail**, deleting the **only** node.

#### Always free in order
```c
free(n->data);  // free the string FIRST
free(n);        // THEN free the node
```
If you `free(n)` first, `n->data` becomes inaccessible - memory leak.

---

### Why this matters for the interpreter later

In `clox` (the C interpreter), we'll do a lot of this:
- Manual heap allocation for objects, strings, closures
- Pointer-based data structures (linked lists, hash tables)
- Manual memory management → eventually we'll write a **garbage collector**

This challenge is a warm-up for all of that.

