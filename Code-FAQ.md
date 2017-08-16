# Why use fseek over File.seek?
I simply prefer a return value (int) over exceptions for simple stuff.

# Why are these gotos?
Due to how a few things are structured, it seems a little more sane to go with gotos. I limit goto usage by small blocks.

# Why sometimes use printf?
Speed, since I'm not doing anything fancy, I find it acceptable to use. However, as soon as I get multi-byte encoding issues from printf, I'll revert it back to `write`.

Bit of a proof (freebsd, dmd, x86_64):
```
void example.WithPrintf():
 push   rbp
 mov    rbp,rsp
 mov    edi,0x0
 xor    eax,eax
 call   10 <void example.WithPrintf()+0x10>
 pop    rbp
 ret    
```
Compared to 445 lines of decompiled AMD64 assembler (with `write`).