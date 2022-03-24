Because SuperForth is an interpreted language, it is impossible to compile/work with statically linked libraries. Therefore all c libraries created for superforth, like C#, must be a DLL.

# Writing a DLL for SuperForth

## Quick Setup
1. If you haven't already, please download the [external native-interoperation SDK](https://github.com/TheRealMichaelWang/superforth/tree/main/extern). Once you have the folder on your computer, simply run make on the MakeFil in the folder. It should produce a `superforth.o` file immediately thereafter.

2. Copy these two files, `superforth.h` and `superforth.o` to the folder you intend to develop the DLL in. You may freely reference `superforth.h`, but make sure that you link your program with `superforth.o` after compilation.

## Some Starter Code
### Defining a Foreign Function
Fundamentally, interoperation with C is done through foreign functions. They are function pointer types defined as:
```
typedef int (*foreign_func)(machine_t* machine, machine_reg_t* input, machine_reg_t* output);
```
Put in non-C terms, all foreign functions take in the current instance's virtual machine,an input and an output SuperForth register, and return an integer status. They are called from within Superforth [like this](https://github.com/TheRealMichaelWang/superforth/wiki/Foreign-Function-Interface).

Take the dynamic-library-import foreign function for example:
```
static int std_import(machine_t* machine, machine_reg_t* in, machine_reg_t* out) {
	char* import_name = read_str_from_heap_alloc(in->heap_alloc);
	PANIC_ON_FAIL(import_name, machine, ERROR_MEMORY);
	out->long_int = machine->ffi_table.func_count;
	if (!dynamic_library_load(machine->dynamic_library_table, machine, import_name)) {
		out->long_int = -1;
	}
	return 1;
}
```
It takes in the vm-instance, and an input and output register. All output must be written to the output register. Although there aren't any guards against writing to the input registers location, it is **highly unrecomended** to do so.

Keep in mind that while each foreign function may only interact with a few parameters in a somewhat limited manner, you can also interact with static-memory/other more-complex functions to provide more powerful, feature-rich functionality. Read more about [SuperForth's Foreign Function Interface's Design Philosophy here](https://github.com/TheRealMichaelWang/superforth/wiki/Foreign-Function-Interface#the-philosophy).