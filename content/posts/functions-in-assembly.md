---
title: "Functions in Assembly"
date: 2026-12-12T12:00:00+03:00
draft: false
---

At many points in your assembly journey, you'll want to reuse a bunch of code. Just like functions in C, assembly gives you something similar. Well, simply put, you can write your own functions in assembly!

First things first. If you're making a functions-only file that you might later call from another program, you need to link it with `-shared`. There are some obvious reasons for this that we won't really cover in this writeup :)

So let's begin writing the function. I'm expecting you already know how to write a little assembly in general. In normal programs you'd use `.global _start`, which makes `_start` the entry point. That's basically the whole program, just like the `main()` function in C.

When making a function, instead of global'ing `_start`, we global the function name. Here we'll call it `func`.

So the line goes like:

```asm
.global func
```

The very next line defines the function itself:

```asm
func:
```

For the sake of this writeup, let's make `func` convert an ASCII digit to its actual value. For that, we just subtract the value of `'0'` from the character. We won't go deep into this, so let's just do it.

One important thing: when a function gets called, its first argument arrives in `rdi`, and whatever it returns has to be in `rax`. That's the calling convention on x86-64 Linux, and it's what lets other programs (even C ones) call your function. So we copy the argument into `rax` first, then convert it.

Oh, and the very first line of the file, which I forgot to mention earlier, will always be `.intel_syntax noprefix`, because I always write in Intel syntax instead of the default AT&T one!

So the program so far:

```asm
.intel_syntax noprefix
.global func
func:
    mov rax, rdi
    sub rax, '0'
```

The line `sub rax, '0'` is just the conversion, don't worry about it. The important part after doing the actual shit is returning the value, and `ret` is the instruction for that! Just write `ret`.

So the program so far:

```asm
.intel_syntax noprefix
.global func
func:
    mov rax, rdi
    sub rax, '0'
    ret
```

That's it! We've written our function! Now let's assemble and link it (I named this file `func.s`):

```console
as -o func.o func.s
ld -shared -o func.so func.o
```

That's it! We've made our very own function!
