# Yufie

After a partial perusal of “cmustdie” and a wild discovery that C is indeed a high-level language with magic called UB (Undefined Behavior) which can be treated differently depending on your environment, my old idea of making my own **language** became more attractive

So, the strategy is very simple: <br>
Its name is **Yufie**; 

Yufie is built from 30-50 cross-platform primitives that translate into pure C via *puf*

At first, yufie will be fully C-compatible, <br>
Once it is released and stable, we are going to bind some of the most popular libs and tools to it and write yufieScript (or other cool name like wholesome or …). 

### Technical description

Puf uses gcc 12+ with flags: <br>
<i>-fwrapv, <br>
-fno-strict-aliasing, <br>
-fno-delete-null-pointer-checks, <br>
-funsigned-char </i>

C code standard: C11;

Compilation layers:

`
Yufie (main.yuf) ~> puf (main.yufc) ~> gcc (main.o) ~> binary file (main)
`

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

In puf translation process, the main priority is to avoid UB.

### puf parser syntax:

`;` — is a symbol that defines the end of the command. We can forbid to use it directly, but later we will be referencing to it anyway

Every line-break outside of scopes will be converted into `;` <br>
Double-space everywhere will be converted into `;`


#### Comments:
```
~this is just a comment. it never ends until the line breaks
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
float> X 
double> Y
int8_t> Z    ~also just int>
int64_t> V 
uint8_t> D    ~also just uint>
uint64_t> F  
char> S
~> with manual type definition you can also do int32_t and they will also work <~
```
and auto:
```
X = 0.0f
Y = 0.0 
Z = +0.  ~can be - or +
V = -0 
D = 0.
F = 0 
S = «0»  ~or ‘0’/`0`
```

#### Conditions
`if() {} else {}` primitive is implemented with scopes and can be multi-lined:
```
(is_true? 
  do_when_true  
  do_after_that
  :
  do_when_not_true) 

(is_bad? 
  get_it  hop_off : stop)
```
consider that `:` can be placed anywhere inside scopes and still mean `else`

`if () goto label` is implemented without scopes
```
is_true? true_label : false_label
```
both operators can work without `else {}`. 

`if ()` can also work without any instructions inside, for example:
```
print (input is 6?)
```
Will print `0` if `input = 2`

#### Arrays and objects
Use dynamic objects and other types based on them
```
x = { 0: «t», 1: 0, 0.3: «g» }
x = [«t», 0, .5f] ~parses into object with keys = indexes
x = «hey» ~parses unto [«h», «e», «y», «\0»]
```
Or create arrays manually with
```
*d = malloc sizeof *d * n ~replace n with your array length
(d is none? exit 1)
d[0] = 10 ~do stuff with your array
free d 
```

#### Compiler operations 
**Repeaters:**
```
:> here_is = +0  literally_any_code <:
* (is_true? 5 : 1)
```
repeaters allow to make pseudo cycles and environment dependent code. For example
```
:> exit 1 <: * (get_shell is "zsh"?) 
```
repeaters cannot contain more than 1 line of code. `:> \n <:` will cause an error when parsing. Instead we recommend doing 
```
:> myfunc 5, 11, optional=true <: * 14
``` 
repeater without multiplier after it will not be executed, so can be used as another “risky” type of comments: `:> hello :3 <:  x = 0`