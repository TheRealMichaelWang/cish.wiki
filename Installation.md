# Running Pre-Compiled Binaries
1. If you're using windows, download [these binaries](https://github.com/TheRealMichaelWang/superforth/releases/tag/0.1) and run it.
2. If your using linux, follow the compilation instructions.

# Compilation
1. [Download the source](https://github.com/TheRealMichaelWang/superforth/archive/refs/heads/main.zip)
2. Unzip the zip file.
3. Create a directory called ```bin``` in the same parent directory as ```src```.
4. Run the makefile. If it doesn't work the first time, run it again.

**Note:** There aren't any optimizations being applied in the makefile, so if you want more performance, use the ```-O3``` flag in the gcc commands.