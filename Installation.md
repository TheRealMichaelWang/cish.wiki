# Running Pre-Compiled Binaries
1. If you're using windows, download [these binaries](https://github.com/TheRealMichaelWang/superforth/releases/tag/1.1) and run it. Note that these binaries are slower than gcc or clang compiled binaries.
  * Alternatively, you can use your local gcc toolchain to build it. The produced binaries are much faster than the MSVC built binaries in the release folder.
2. If your using linux, follow the compilation instructions.

# Compilation
1. [Download the source](https://github.com/TheRealMichaelWang/superforth/archive/refs/heads/main.zip)
2. Unzip the zip file.
3. Create a directory called ```bin``` in the same parent directory as ```src```.
4. Run the makefile. It won't work the first time - please run it again. Every successive compilation should be succesful.

# Debugging
1. [Download the source](https://github.com/TheRealMichaelWang/superforth/archive/refs/heads/main.zip) if you haven't done so already.
2. Unzip the zip file if you haven't done so already.
3. Create a directory called ```bin``` in the same parent directory as ```src``` if you haven't done so already.
4. Type ```make fook```. If you haven't built the program before or ```bin``` is empty it wont work - simply run ```make fook``` again. **Note: debug is a reserved keyword in make, so fook was simply the first alternative that popped into my head. 

Now that you've downloaded and installed SuperForth, please refer to [the CLI Usage wiki page](https://github.com/TheRealMichaelWang/superforth/wiki/Command-Line-Usage) for help with SuperForth's command line interface.

**Note:** There aren't any optimizations being applied in the makefile, so if you want more performance, use the ```-O3``` flag in the gcc commands.