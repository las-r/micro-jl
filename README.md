# micro-jl
A [micro](https://github.com/las-r/micro) interpreter written in Julia.

This interpreter lacks `else if` and `import` capabilties, similar to [microbe](https://github.com/las-r/microbe).

## Getting Started
Install the latest `micro-X.X.X.zip` from the [releases](https://github.com/las-r/micro-jl/releases) and extract it into your working directory.

To run a micro file:
```sh
.\micro\bin\microjl.exe yourfile.mic
```

Alternatively, you can add the installation's `bin` folder (or a folder with a symlink to `microjl.exe`) to your path to be able to run `microjl` from any directory.

## Building
Prerequisites: Julia, `PackageCompiler.jl`

```sh
git clone https://github.com/las-r/micro-jl.git
ren "micro-jl" "Micro"
cd Micro
julia .\build.jl
```
