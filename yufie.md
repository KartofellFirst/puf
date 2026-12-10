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
Yufie (<main.yuf>) ~> puf (<main.yufc>) ~> gcc (main.o) ~> binary file (main)
`

—

*How we define what is a primitive*:

- Even though we want to have the least amount of primitives, if something is too complicated to rewrite — there is no reason not to make it a primitive

- We also add operators that allow us to work with C libraries immaculately

- And operators that allow us not to write platform-dependent code

—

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

<details><summary>How Yufie should feel</summary>
	1	Calm, light and gentle <br> 
No visual noise. Heavy clusters of symbols, abbreviations, and dense nesting are considered poor style
	2	Spacious rather than dense 
The language gives you more breathing room for your symbols.  Double spaces instead of <code>;</code>, vertical branches
	3	Honest and direct <br>
Unclear code is not going to compile</details>

`;` — is a symbol that defines the end of the command. We forbid to use it directly, but later we will be referencing to it anyway

Every line-break outside of branches, braces and comments will be converted into `;` <br>
Double-space everywhere except comments will be converted into `;` <br>
You can mark code snippets with `│` , `    ` (the python way, 4-spaced tab) or mix them together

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

#### Logic
Conditions:
```
a is b   ~if a equals b
a > b    ~also works with <=/>=/<
a and b  ~operator "and" is equaled to ",". "a, b and c" is an equevalent to "a and b and c"
a or b  
not a    
```
Conditions like `a, b, not c or not d` will return an error. You can’t have more than 2 comparisons in a row without setting their order:
```
(a and not b) or c
```
conditions return int8_t value and can be used as a part of regular expressions or assigning bool values

#### Statically typed variables
```
float> X 
double> Y
int8_t> Z    ~also just int>
int64_t> V 
uint8_t> D    ~also just uint>
uint64_t> F  
char> S
bool> B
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
B = false 
```
Structures:

#### Functions
You can define a function with
```
myfunc
returns x
│ do_stuff
│ x = calc_c 
```
Add arguments wrapped in braces
```
max (val1 val2) returns bigger
│ if val1 > val2 bigger = val1
│ else bigger = val2
```
And call it with 
```
print("%d" (max 5 2))
```
Function auto-returns at the end or when you call `interrupt function_name` inside of it:
```
max (val1 val2) returns bigger
│ if val1 > val2 
│ │ bigger = val1 
│ │ interrupt max
│ bigger = val2
```
Every argument is optional. If you call `max 5` it will receive `val1=5 val2=“\0”` empty string

#### Branching
Classic `if (condition) {} else {}`
```
if is_true
 do_when_true 
 do_after_that
else 
│ do_when_not_true

if is_bad 
│ get_it  
│ hop_off 
```
consider that `else` can be placed anywhere or not placed at all. Everything between `if` and `else` will be turned into branch even when `│` is not set

Conditional goto (`if (condition) goto label`) always takes exactly one line, so they have a separate style of use 
```
true_label if a > b else false_label
```

#### Arrays and strings
Fixed type arrays:
```
x = [0., 4., 8.]
x = «hey»  ~parses unto [«h», «e», «y», «\0»]
```
Extend an array by combining two of them:
```
x = [0., 4., 8.]
x = x + [12., 16.]
```
Or custom structures arrays
```
~will be here after structures are implemented
```
Or create manually with
```
*d = malloc sizeof *d * n ~replace n with your array length
if d is none exit 1
d[0] = 10  ~do stuff with your array
free d  ~don't forget to free memory after
```

#### Labels

code blocks without local variables and returned values can be named

```yuf
get_there
│ print "swiiff"
│ x = x + ["sw"]
```

calls

```
get_there  ~simple
get_there if true  ~conditional
get_there if false else get_where 
```

#### Compiler operations 
**Repeaters:**
Repeaters allow to make pseudo cycles, where steps count is a multiplier
```
:> here_is +0  literally_any_code <:
* 5 
```
and environment dependent code. For example:
```
:> exit 1 <: * get_shell_name is "zsh"
```
repeaters cannot contain more than 1 line of code. `:> \n <:` will cause an error when parsing. Instead we recommend putting functions in there: 
```
:> myfunc 5 11 true <: * 14
```
repeater without multiplier will not be executed, so can be used as another “risky” type of comments: `:> hello :3 <:  x = 0`
