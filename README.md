# Matrix-for-MS-DOS-in-TASM-assembler.

MATRIX is a demoscene program that creates a visual effect of "digital rain" aka "matrix code" using the author's algorithm, created for disk operating systems. Created by alkat45 under GPLv3 license, which you can read in the [LICENSE](LICENSE) file. Maked on MS-DOS 6.22 in EDIT with compiler TASM 4.0 for PCs with a processor intel 8088 aka intel 8086.

<div align="center" style="background-color: black;">
  <img src="https://alkat45.neocities.org/other/matrix.asm_img4githup.jpg" alt="matrix.asm_img4githup.jpg]">
</div>

## How to just see this demoscene?

1. Install DOSBox-x;
2. Mount in DOSBox-x a virtual floppy disk "MATRIX.IMG";
3. Enter this in DOSBox-x:

```bat
A:
MATRIX
```

## How to compile and run a code?
You will need an emulator (for example, I use [PCem](https://pcem-emulator.co.uk/downloads.html), [MS-DOS 6.22](https://winworldpc.com/product/ms-dos/622), [Turbo Assembler](https://winworldpc.com/product/turbo-assembler/4x) and make floppy.img for emulator.

> NOTE : IF YOU DON'T NOW HOW TO MAKE AND USE VIRTUAL FLOPPY DISK, YOU CAN WATCH GUIDE IN THE INTERNET.

Install them and add the following line to your "AUTOEXEC.BAT" file, on the 5th line:

```bat
PATH C:\PATH\TO\YOUR\TASM\...\BIN\;%RATH%
```

After that, insert the virtual floppy disk into the emulator and do the following:

```bat
C:\> A:
A:\> cd PATH\TO\YOUR\CODE\COPY\
A:\PATH\TO\YOUR\CODE\COPY\> tasm /zn matrix.asm
A:\PATH\TO\YOUR\CODE\COPY\> tlink /t matrix.obj
```

Congratulations, you now have the "MATRIX.COM" program, which you can run.

## How it works?

```math
{\underline{\mathit{\huge{{{\mathcal{HOW}}\ {\mathbf{\Large{MATRIX}}}}\ {{\mathsf{WoRkS}}{?}}}}}}\newline
```
```math
{{{{i}\in{[{0}..{24}]}},\quad
{{{j}\in{[{0}..{79}]}}},\quad
{{{t}\in{\mathbb{{N}_{0}}}},\quad
{{m}={{19}_{16}}}}}}\newline
```
```math
{{{{a}^{({t})}_{{i}, {j}}}\in{\{{{{{00}_{16}}, {{02}_{16}}}, {{\mathrm{0F}}_{16}}}\}}},\quad
{{{c}^{({t})}_{{i}, {j}}}\in{[{{{00}_{16}}..{{\mathrm{FF}}_{16}}}]}}}\newline
```
```math
{{{d}_{{t}+{1}}}={{({{{d}_{t}}\gg{1}})}\oplus{({{({{{{d}_{t}}}\wedge{1}})}{{\mathrm{B8}}_{16}}})}}}\newline
```
```math
{{{{s}^{({{t}+{1}})}_{j}}={{\mathbb{I}}{({{{d}^{({t})}_{j}}\leq{m}})}}},\quad
{{p}={{\mathbb{P}}{({{{s}^{({t})}_{j}}={1}})}}}}\newline
```
```math
{{{d}={{d}^{({{t}+{1}})}_{j}}},\quad
{{s}={{d}^{({{t}+{1}})}_{j}}}}\newline
```
```math
{{{s}={0}}\Longrightarrow{\begin{cases}{\forall{{i}\in{[{0}..{23}]}}},\ {{a}_{{i},{j}}^{({t})}}={{02}_{16}}:&{{{a}_{{i},{j}}^{({{t}+{1}})}}={{02}_{16}}},\;{{{a}_{{{i}+{1}},{j}}^{({{t}+{1}})}}={\mathrm{0F}_{16}}},\;{{{c}_{{{i}+{1}},{j}}^{({{t}+{1}})}}={d}},\\{\forall{{i}\in{[0..23]}}},\ {{{a}_{i,j}^{(t)}}={{00}_{16}}}: &{{{a}_{{{i}+{1}},{j}}^{({{t}+{1}})}}={{00}_{16}}},\;{{{c}_{{i+1},{j}}^{({{t}+{1}})}}={{c}^{({{t}+{1}})}_{{{i}+{1}},{j}}}},\\{{{a}_{{24},{j}}^{({t})}}={{02}_{16}}}: &{{a_{24,j}^{(t+1)}}={{02}_{16}}}\end{cases}}}\newline
```
```math
{{{s}={1}}\Longrightarrow{{{a}^{({{t}+{1}})}_{{0},{j}}}={\begin{cases}{{00}_{16}},&{{{a}^{({t})}_{{0},{j}}}={{02}_{16}}},\\{{\mathrm{0F}}_{16}},&{{{a}^{({t})}_{{0},{j}}}\neq{{02}_{16}}}\end{cases}}},
{{{c}^{({{t}+{1}})}_{{0},{j}}}={\begin{cases}{{c}^{({t})}_{{0},{j}}},&{{{a}^{({t})}_{{0},{j}}}={{02}_{16}}},\\{d},&{{{a}^{({t})}_{{0},{j}}}\neq{{02}_{16}}}\end{cases}}}}\newline
```

> NOTE: I LOVE MATH :)
