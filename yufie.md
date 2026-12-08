# Yufie

After a partial perusal of “cmustdie” and a wild discovery that C is indeed a high-level language with magic called UB (Undefined Behavior) which can be treated differently depending on your environment, my old idea of making my own **language** became more attractive

So, the strategy is very simple: <br>
Its name if **Yufie**; 

At first, yufie will be fully C-compatible, <br>
Once it is released and stable, we are going to bind some of the most popular libs and tools to it and write yufieScript (or other cool name like wholesome or …). 

Yufie is built from 30-50 cross-platform primitives. It translates into C and compilates via *puf*

### Technical description

Puf uses gcc 12+ with flags:
<i>-fwrapv, <br>
-fno-strict-aliasing, <br>
-fno-delete-null-pointer-checks, <br>
-funsigned-char, <br>
(-fsanitize=undefined,address slows the program down so we probably wont add it)</i>

C code standard: C11;

Yufie (<main.yuf>) ~> puf (<main.yufc>) ~> gcc (main.c) ~> binary file (main)

---
*How we define what is a primitive*:

- Even though we want to have the least amount of primitives, if something is too complicated to rewrite — there is no reason not to make it a primitive

- We also add operators that allow us to work with C libraries immaculately

- And operators that allow us not to write platform-dependent code

---
Primitives:
```
math
a + b, a - b, a * b
a / b, a % b
-a

bits
a & b, a | b, a ^ b (and/or/xor)
~a (inversion)
a << n, a >> n (bitwise shift)

logic
==, !=, <, <=, >, >=, &&, ||, !

transformations
(int8_t)x (int64_t)x (int8 just for symmetry) 
(uint8_t)x (uint64_t)x
(float)x (double)x
(size_t)x (maybe (uintptr_t)p)
(char)x
(T*)x
memcpy(&dst, &src, sizeof dst)

Memory
val = *ptr, *ptr = val, ptr = &x
ptr[i], &ptr[i]
malloc(n), free(p)
memset(ptr, byte, n)
sizeof
struct, st.field = val, st_ptr->field = val

General management
label:
goto label
if (..) goto label;
if (..) {..};
function(args)
return x
exit(code)

Outside interactions:
main(argc, argv) (getting on-launch args)
#include (also maybe extern later)
fopen(pth, w/a/r), fwrite(), fclose()
printf()
fgetc()
stdin, stdout, stderr
EOF
```

In weld translation process, the main priority is to avoid UB.

### Weld parser syntax:

Every line-break outside of scopes will be converted into `;`

#### Comments:
```
~ this is just a comment. it never ends until the line breaks
```
multi-line:
```
~> this comment contains
linebreaks
btw! <~
```

#### Import:
```
<pathread.h> :3
<string.h> :3
cutelib:3
cutemodules.module :3
```
and of course 
```
<string.h>, <time.h> :3 
tweaks.theme, hex, Qt :3
```

#### Statically typed variables
```
float> X; 
double> Y;
int8_t> Z;  ~also just int>
int64_t> V; 
uint8_t> D;  ~also just uint>
uint64_t> F;  
char> S;
~> with manual type definition you can also do int32_t and they will also work <~
```
and auto:
```
X = 0.0f; 
Y = 0.0; 
Z = +0.;  ~can be - or +
V = -0; 
D = 0.;
F = 0; 
S = "0";  ~or '0'/`0`
```
#### Arrays and objects
```
x = { 0: "t", 1: 0, 0.3: "g" } ~dynamic object
x = ["t", 0, .5f] ~ parses into object
x = "hey" ~parses unto ["h", "e", "y", "\0"]
```
or create them manually with
```
int*> d = malloc(sizeof *d * n); ~replace n with your length
if (d == NULL) exit(1); 
d[0] = 10; ~do stuff with your array
free(d); 
```