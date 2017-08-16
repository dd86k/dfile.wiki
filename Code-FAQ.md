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
Compared to:
```
void example.WithPrintf():
 push   rbp
 mov    rbp,rsp
 mov    edx,0x0
 mov    edi,0x2
 mov    rsi,rdx
 call   16 <void example.WithPrintf()+0x16>
 pop    rbp
 ret    
@safe void std.stdio.write!(immutable(char)[]).write(immutable(char)[]):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x70
 mov    QWORD PTR [rbp-0x68],rbx
 mov    QWORD PTR [rbp-0x60],r12
 mov    QWORD PTR [rbp-0x58],r13
 mov    QWORD PTR [rbp-0x50],r14
 mov    QWORD PTR [rbp-0x48],r15
 mov    QWORD PTR [rbp-0x10],rdi
 mov    QWORD PTR [rbp-0x8],rsi
 mov    BYTE PTR [rbp-0x28],0x0
 lea    rdi,[rbp-0x40]
 call   31 <@safe void std.stdio.write!(immutable(char)[]).write(immutable(char)[])+0x31>
 lea    rax,[rbp-0x40]
 mov    QWORD PTR [rbp-0x18],rax
 mov    rdx,QWORD PTR [rbp-0x8]
 mov    rsi,QWORD PTR [rbp-0x10]
 mov    rdi,rax
 call   49 <@safe void std.stdio.write!(immutable(char)[]).write(immutable(char)[])+0x49>
 mov    BYTE PTR [rbp-0x28],0x1
 mov    QWORD PTR [rbp-0x20],rax
 lea    rdi,[rbp-0x40]
 call   5a <@safe void std.stdio.write!(immutable(char)[]).write(immutable(char)[])+0x5a>
 mov    cl,BYTE PTR [rbp-0x28]
 xor    cl,0x1
 je     6b <@safe void std.stdio.write!(immutable(char)[]).write(immutable(char)[])+0x6b>
 mov    rdi,QWORD PTR [rbp-0x20]
 call   6b <@safe void std.stdio.write!(immutable(char)[]).write(immutable(char)[])+0x6b>
 mov    rbx,QWORD PTR [rbp-0x68]
 mov    r12,QWORD PTR [rbp-0x60]
 mov    r13,QWORD PTR [rbp-0x58]
 mov    r14,QWORD PTR [rbp-0x50]
 mov    r15,QWORD PTR [rbp-0x48]
 leave  
 ret    
 add    BYTE PTR [rax],al
@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[]):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x60
 mov    QWORD PTR [rbp-0x20],rdi
 mov    QWORD PTR [rbp-0x10],rsi
 mov    QWORD PTR [rbp-0x8],rdx
 cmp    QWORD PTR [rbp-0x20],0x0
 jne    2c <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x2c>
 xor    edx,edx
 mov    esi,0x0
 mov    edi,0x0
 call   2c <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x2c>
 lea    rsi,[rbp-0x50]
 mov    rdi,QWORD PTR [rbp-0x20]
 call   39 <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x39>
 mov    rdx,QWORD PTR [rbp-0x8]
 mov    rax,QWORD PTR [rbp-0x10]
 mov    QWORD PTR [rbp-0x40],rax
 mov    QWORD PTR [rbp-0x38],rdx
 lea    rdx,[rbp-0x50]
 mov    QWORD PTR [rbp-0x58],rdx
 mov    rdx,QWORD PTR [rbp-0x38]
 mov    rdi,rax
 mov    rsi,rdx
 mov    rdx,QWORD PTR [rbp-0x58]
 call   64 <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x64>
 mov    DWORD PTR [rbp-0x30],0x4
 jmp    7a <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x7a>
 jmp    7a <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x7a>
 mov    QWORD PTR [rbp-0x28],rax
 mov    DWORD PTR [rbp-0x30],0x0
 lea    rdi,[rbp-0x50]
 call   83 <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x83>
 cmp    DWORD PTR [rbp-0x30],0x0
 jne    92 <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x92>
 mov    rdi,QWORD PTR [rbp-0x28]
 call   92 <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x92>
 cmp    DWORD PTR [rbp-0x30],0x4
 je     98 <@safe void std.stdio.File.write!(immutable(char)[]).write(immutable(char)[])+0x98>
 leave  
 ret    
@safe void std.range.primitives.put!(std.stdio.File.LockingTextWriter, immutable(char)[]).put(ref std.stdio.File.LockingTextWriter, immutable(char)[]):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x20
 mov    QWORD PTR [rbp-0x18],rdi
 mov    QWORD PTR [rbp-0x10],rsi
 mov    QWORD PTR [rbp-0x8],rdx
 mov    rsi,QWORD PTR [rbp-0x8]
 lea    rdi,[rbp-0x18]
 call   21 <@safe void std.range.primitives.put!(std.stdio.File.LockingTextWriter, immutable(char)[]).put(ref std.stdio.File.LockingTextWriter, immutable(char)[])+0x21>
 leave  
 ret    
@safe void std.range.primitives.doPut!(std.stdio.File.LockingTextWriter, immutable(char)[]).doPut(ref std.stdio.File.LockingTextWriter, ref immutable(char)[]):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x20
 mov    QWORD PTR [rbp-0x10],rdi
 mov    QWORD PTR [rbp-0x8],rsi
 mov    rax,QWORD PTR [rbp-0x8]
 mov    QWORD PTR [rbp-0x18],rax
 mov    rcx,QWORD PTR [rbp-0x10]
 mov    rdx,QWORD PTR [rcx+0x8]
 mov    rsi,QWORD PTR [rcx]
 mov    rdi,rax
 call   2b <@safe void std.range.primitives.doPut!(std.stdio.File.LockingTextWriter, immutable(char)[]).doPut(ref std.stdio.File.LockingTextWriter, ref immutable(char)[])+0x2b>
 leave  
 ret    
 add    BYTE PTR [rax],al
@safe void std.stdio.File.LockingTextWriter.put!(immutable(char)[]).put(immutable(char)[]):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x40
 mov    QWORD PTR [rbp-0x20],rdi
 mov    QWORD PTR [rbp-0x10],rsi
 mov    QWORD PTR [rbp-0x8],rdx
 cmp    QWORD PTR [rbp-0x20],0x0
 jne    2c <@safe void std.stdio.File.LockingTextWriter.put!(immutable(char)[]).put(immutable(char)[])+0x2c>
 xor    edx,edx
 mov    esi,0x0
 mov    edi,0x0
 call   2c <@safe void std.stdio.File.LockingTextWriter.put!(immutable(char)[]).put(immutable(char)[])+0x2c>
 mov    rax,QWORD PTR [rbp-0x20]
 cmp    DWORD PTR [rax+0x8],0x0
 jg     7c <@safe void std.stdio.File.LockingTextWriter.put!(immutable(char)[]).put(immutable(char)[])+0x7c>
 mov    rcx,QWORD PTR [rbp-0x20]
 mov    rdx,QWORD PTR [rcx]
 mov    QWORD PTR [rbp-0x40],rdx
 mov    rdx,QWORD PTR [rbp-0x8]
 mov    rdi,QWORD PTR [rbp-0x10]
 mov    rsi,rdx
 mov    rdx,QWORD PTR [rbp-0x40]
 call   55 <@safe void std.stdio.File.LockingTextWriter.put!(immutable(char)[]).put(immutable(char)[])+0x55>
 mov    QWORD PTR [rbp-0x28],rax
 cmp    rax,QWORD PTR [rbp-0x10]
 je     7a <@safe void std.stdio.File.LockingTextWriter.put!(immutable(char)[]).put(immutable(char)[])+0x7a>
 xor    edx,edx
 mov    QWORD PTR [rbp-0x38],rdx
 lea    rdi,[rbp-0x20]
 mov    edx,0x0
 mov    rsi,rdx
 mov    rdx,QWORD PTR [rbp-0x38]
 call   7a <@safe void std.stdio.File.LockingTextWriter.put!(immutable(char)[]).put(immutable(char)[])+0x7a>
 leave  
 ret    
 lea    rax,[rbp-0x20]
 mov    ecx,0x0
 mov    rdx,rax
 mov    QWORD PTR [rbp-0x30],rdx
 mov    rdx,QWORD PTR [rbp-0x8]
 mov    rdi,QWORD PTR [rbp-0x10]
 mov    rsi,rdx
 mov    rdx,QWORD PTR [rbp-0x30]
 call   a0 <@safe void std.stdio.File.LockingTextWriter.put!(immutable(char)[]).put(immutable(char)[])+0xa0>
 leave  
 ret    
nothrow @nogc @trusted ulong std.stdio.trustedFwrite!(char).trustedFwrite(shared(core.stdc.stdio.__sFILE)*, const(char[])):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x20
 mov    QWORD PTR [rbp-0x18],rdi
 mov    QWORD PTR [rbp-0x10],rsi
 mov    QWORD PTR [rbp-0x8],rdx
 mov    rcx,QWORD PTR [rbp-0x8]
 mov    rdx,QWORD PTR [rbp-0x18]
 mov    esi,0x1
 mov    rdi,QWORD PTR [rbp-0x10]
 call   2a <nothrow @nogc @trusted ulong std.stdio.trustedFwrite!(char).trustedFwrite(shared(core.stdc.stdio.__sFILE)*, const(char[]))+0x2a>
 leave  
 ret    
@safe int std.exception.errnoEnforce!(int, "/usr/local/dlang.org/asm/compilers/dmd_nightly/freebsd/bin64/../../src/phobos/std/stdio.d", 2776uL).errnoEnforce(int, lazy immutable(char)[]):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x30
 mov    QWORD PTR [rbp-0x28],rbx
 mov    QWORD PTR [rbp-0x18],rdi
 mov    QWORD PTR [rbp-0x10],rsi
 mov    DWORD PTR [rbp-0x8],edx
 cmp    DWORD PTR [rbp-0x8],0x0
 jne    63 <@safe int std.exception.errnoEnforce!(int, "/usr/local/dlang.org/asm/compilers/dmd_nightly/freebsd/bin64/../../src/phobos/std/stdio.d", 2776uL).errnoEnforce(int, lazy immutable(char)[])+0x63>
 mov    edi,0x0
 call   27 <@safe int std.exception.errnoEnforce!(int, "/usr/local/dlang.org/asm/compilers/dmd_nightly/freebsd/bin64/../../src/phobos/std/stdio.d", 2776uL).errnoEnforce(int, lazy immutable(char)[])+0x27>
 mov    QWORD PTR [rbp-0x20],rax
 mov    rdi,QWORD PTR [rbp-0x18]
 mov    rdx,QWORD PTR [rbp-0x10]
 mov    rbx,QWORD PTR [rbp-0x18]
 rex.W call   rdx
 mov    r8,rax
 mov    r9,rdx
 mov    ecx,0x0
 mov    eax,0x59
 mov    rdx,rax
 mov    esi,0xad8
 mov    rdi,QWORD PTR [rbp-0x20]
 call   5b <@safe int std.exception.errnoEnforce!(int, "/usr/local/dlang.org/asm/compilers/dmd_nightly/freebsd/bin64/../../src/phobos/std/stdio.d", 2776uL).errnoEnforce(int, lazy immutable(char)[])+0x5b>
 mov    rdi,rax
 call   63 <@safe int std.exception.errnoEnforce!(int, "/usr/local/dlang.org/asm/compilers/dmd_nightly/freebsd/bin64/../../src/phobos/std/stdio.d", 2776uL).errnoEnforce(int, lazy immutable(char)[])+0x63>
 mov    eax,DWORD PTR [rbp-0x8]
 mov    rbx,QWORD PTR [rbp-0x28]
 leave  
 ret    
@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x50
 mov    QWORD PTR [rbp-0x10],rdi
 mov    DWORD PTR [rbp-0x8],esi
 cmp    QWORD PTR [rbp-0x10],0x0
 jne    27 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0x27>
 xor    edx,edx
 mov    esi,0x0
 mov    edi,0x0
 call   27 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0x27>
 mov    rax,QWORD PTR [rbp-0x10]
 cmp    DWORD PTR [rax+0x8],0x0
 jg     cd <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xcd>
 cmp    DWORD PTR [rbp-0x8],0x7f
 ja     5c <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0x5c>
 mov    esi,DWORD PTR [rbp-0x8]
 mov    QWORD PTR [rbp-0x50],rsi
 mov    rdi,QWORD PTR [rbp-0x10]
 call   4b <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0x4b>
 mov    rdi,rax
 mov    rsi,QWORD PTR [rbp-0x50]
 call   57 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0x57>
 jmp    e9 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xe9>
 lea    rsi,[rbp-0x38]
 mov    edi,DWORD PTR [rbp-0x8]
 call   68 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0x68>
 mov    QWORD PTR [rbp-0x30],rax
 mov    QWORD PTR [rbp-0x28],0x0
 
 mov    rax,QWORD PTR [rbp-0x30]
 mov    QWORD PTR [rbp-0x20],rax
 mov    rcx,QWORD PTR [rbp-0x28]
 cmp    rcx,QWORD PTR [rbp-0x20]
 jae    e9 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xe9>
 mov    rdx,QWORD PTR [rbp-0x28]
 mov    QWORD PTR [rbp-0x18],rdx
 cmp    rdx,0x4
 jb     a8 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xa8>
 mov    edx,0xb1e
 mov    esi,0x0
 mov    edi,0x0
 call   a8 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xa8>
 rex movzx  esi,BYTE PTR [rbp+rdx-0x38]
 mov    QWORD PTR [rbp-0x48],rsi
 mov    rdi,QWORD PTR [rbp-0x10]
 call   bb <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xbb>
 mov    rdi,rax
 mov    rsi,QWORD PTR [rbp-0x48]
 call   c7 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xc7>
 inc    QWORD PTR [rbp-0x28]
 jmp    7c <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0x7c>
 mov    esi,DWORD PTR [rbp-0x8]
 mov    QWORD PTR [rbp-0x40],rsi
 mov    rdi,QWORD PTR [rbp-0x10]
 call   dd <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xdd>
 mov    rdi,rax
 mov    rsi,QWORD PTR [rbp-0x40]
 call   e9 <@safe void std.stdio.File.LockingTextWriter.put!(dchar).put(dchar)+0xe9>
 leave  
 ret    
pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x20
 mov    QWORD PTR [rbp-0x18],rbx
 mov    DWORD PTR [rbp-0x10],edi
 mov    QWORD PTR [rbp-0x8],rsi
 mov    rax,QWORD PTR [rbp-0x8]
 mov    DWORD PTR [rax],0xffffffff
 cmp    DWORD PTR [rbp-0x10],0x7f
 ja     57 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x57>
 mov    edi,DWORD PTR [rbp-0x10]
 call   2b <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x2b>
 test   al,al
 jne    43 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x43>
 mov    edx,0x861
 mov    esi,0x0
 mov    edi,0x0
 call   43 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x43>
 mov    al,BYTE PTR [rbp-0x10]
 mov    rcx,QWORD PTR [rbp-0x8]
 mov    BYTE PTR [rcx],al
 mov    eax,0x1
 mov    rbx,QWORD PTR [rbp-0x18]
 leave  
 ret    
 cmp    DWORD PTR [rbp-0x10],0x7ff
 ja     b2 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0xb2>
 mov    edi,DWORD PTR [rbp-0x10]
 call   68 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x68>
 test   al,al
 jne    80 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x80>
 mov    edx,0x867
 mov    esi,0x0
 mov    edi,0x0
 call   80 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x80>
 mov    eax,DWORD PTR [rbp-0x10]
 shr    eax,0x6
 mov    ecx,0xc0
 or     al,cl
 mov    rdx,QWORD PTR [rbp-0x8]
 mov    BYTE PTR [rdx],al
 mov    ebx,DWORD PTR [rbp-0x10]
 and    ebx,0x3f
 mov    esi,0x80
 or     bl,sil
 mov    BYTE PTR [rdx+0x1],bl
 mov    eax,0x2
 mov    rbx,QWORD PTR [rbp-0x18]
 leave  
 ret    
 cmp    DWORD PTR [rbp-0x10],0xffff
 ja     14a <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x14a>
 mov    ecx,DWORD PTR [rbp-0x10]
 cmp    ecx,0xd800
 jb     e7 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0xe7>
 cmp    ecx,0xdfff
 ja     e7 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0xe7>
 mov    edx,0x0
 mov    esi,0x28
 mov    edi,DWORD PTR [rbp-0x10]
 call   e4 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0xe4>
 mov    DWORD PTR [rbp-0x10],eax
 mov    edi,DWORD PTR [rbp-0x10]
 call   ef <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0xef>
 test   al,al
 jne    107 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x107>
 mov    edx,0x871
 mov    esi,0x0
 mov    edi,0x0
 call   107 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x107>
 mov    eax,DWORD PTR [rbp-0x10]
 shr    eax,0xc
 mov    ecx,0xe0
 or     al,cl
 mov    rdx,QWORD PTR [rbp-0x8]
 mov    BYTE PTR [rdx],al
 mov    ebx,DWORD PTR [rbp-0x10]
 shr    ebx,0x6
 and    ebx,0x3f
 mov    esi,0x80
 or     bl,sil
 mov    BYTE PTR [rdx+0x1],bl
 mov    eax,DWORD PTR [rbp-0x10]
 and    eax,0x3f
 or     al,sil
 mov    BYTE PTR [rdx+0x2],al
 mov    eax,0x3
 mov    rbx,QWORD PTR [rbp-0x18]
 leave  
 ret    
 cmp    DWORD PTR [rbp-0x10],0x10ffff
 ja     1c8 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x1c8>
 mov    edi,DWORD PTR [rbp-0x10]
 call   15b <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x15b>
 test   al,al
 jne    173 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x173>
 mov    edx,0x87a
 mov    esi,0x0
 mov    edi,0x0
 call   173 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x173>
 mov    eax,DWORD PTR [rbp-0x10]
 shr    eax,0x12
 mov    ecx,0xf0
 or     al,cl
 mov    rdx,QWORD PTR [rbp-0x8]
 mov    BYTE PTR [rdx],al
 mov    ebx,DWORD PTR [rbp-0x10]
 shr    ebx,0xc
 and    ebx,0x3f
 mov    esi,0x80
 or     bl,sil
 mov    BYTE PTR [rdx+0x1],bl
 mov    eax,DWORD PTR [rbp-0x10]
 shr    eax,0x6
 and    eax,0x3f
 or     al,sil
 mov    BYTE PTR [rdx+0x2],al
 mov    ecx,DWORD PTR [rbp-0x10]
 and    ecx,0x3f
 or     cl,sil
 mov    BYTE PTR [rdx+0x3],cl
 mov    eax,0x4
 mov    rbx,QWORD PTR [rbp-0x18]
 leave  
 ret    
 mov    edi,DWORD PTR [rbp-0x10]
 call   1d0 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x1d0>
 xor    al,0x1
 jne    1e8 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x1e8>
 mov    edx,0x882
 mov    esi,0x0
 mov    edi,0x0
 call   1e8 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x1e8>
 mov    edx,0x0
 mov    esi,0x27
 mov    edi,DWORD PTR [rbp-0x10]
 call   1fa <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x1fa>
 mov    DWORD PTR [rbp-0x10],eax
 jmp    107 <pure @safe ulong std.utf.encode!(0).encode(out char[4], dchar)+0x107>
pure @safe dchar std.utf._utfException!(0)._utfException(immutable(char)[], dchar):
 push   rbp
 mov    rbp,rsp
 sub    rsp,0x40
 mov    QWORD PTR [rbp-0x40],rbx
 mov    DWORD PTR [rbp-0x20],edi
 mov    QWORD PTR [rbp-0x10],rsi
 mov    QWORD PTR [rbp-0x8],rdx
 mov    edi,0x0
 call   21 <pure @safe dchar std.utf._utfException!(0)._utfException(immutable(char)[], dchar)+0x21>
 mov    QWORD PTR [rbp-0x38],rax
 push   QWORD PTR [rbp-0x8]
 push   QWORD PTR [rbp-0x10]
 mov    edx,0x0
 mov    eax,0x57
 mov    rcx,rax
 mov    r8,rdx
 mov    edx,0x850
 xor    esi,esi
 mov    rdi,QWORD PTR [rbp-0x38]
 call   4b <pure @safe dchar std.utf._utfException!(0)._utfException(immutable(char)[], dchar)+0x4b>
 add    rsp,0x10
 mov    QWORD PTR [rbp-0x28],rax
 mov    ecx,DWORD PTR [rbp-0x20]
 mov    DWORD PTR [rbp-0x30],ecx
 lea    rdx,[rbp-0x30]
 mov    esi,0x1
 mov    rdi,rax
 xor    eax,eax
 mov    rbx,QWORD PTR [rdi]
 rex.W call   QWORD PTR [rbx+0x30]
 mov    rdi,rax
 call   76 <pure @safe dchar std.utf._utfException!(0)._utfException(immutable(char)[], dchar)+0x76>
 mov    rbx,QWORD PTR [rbp-0x40]
 leave  
 ret    
```