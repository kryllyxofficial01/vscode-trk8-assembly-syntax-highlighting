# vscode-trk8-assembly-syntax-highlighting

Syntax highlighting for TRK8 assembly code

See [here](https://github.com/kryllyxofficial01/trk-8/blob/main/SPEC.txt) for information about how the language functions

## Supports
Comments:
```
; this is a comment
```

Instructions:
```
nop
mov
lda
stb
ldb
push
pop
adc
and
or
not
cmp
jmp
bne
bca
bze
hlt
```

<br/>

Registers:
```
%a
%b
%c
%x
%sp
%f
%al
%ah
%pcl
%pch
```

<br/>

Immediates:
```
!0b11 ; base 2
!19   ; base 10
!0x17 ; base 16
```

<br/>

Labels:
```
label1: ; this is a label
    nop

lda .label1 ; this is a label reference
```