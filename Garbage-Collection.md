# Garbage Collection in Tiny CL
 * Using generational copy GC
 * Using MEM_WRITE_WATCH to detect old generation to new generation reference. See `Mm::Area::IsModified()` ["tinycl/win/tincl_win_mm.cpp"](https://github.com/eval1749/tiny-common-lisp/blob/master/tinycl/win/tinycl_win_mm.cpp)

## Code Annotation for Object Reference
Defined in `FunObj::Annot::Kind` in ["tinycl/arch/x86/tincl_x86.h"](https://github.com/eval1749/tiny-common-lisp/blob/master/tinycl/arch/x86/tincl_x86.h)
 1. Lisp value
 2. Named callee
 3. Local callee, resides in same code block
 4. Callee for discriminator (not used yet)
 5. `function` slot of symbol
 6. `setf_function` slot of symbol
 7. Not used
 8. Thread local variable offset
 9. Label = offset in same code block
 10. Closed literal; object or fixnum
 11. Closed variable; closed-cell or fixnum
 12. Dll link; DLL name and function name are stored in code block
 13. Not used
 14. Absolute label; Mod_Disp32 and `DD` pseudo instruction.
  * `Asm::emitEa()` in ["tinycl/arch/x86/tincl_x86_asm.h"](https://github.com/eval1749/tiny-common-lisp/blob/master/tinycl/arch/x86/tincl_x86_asm.h) produces this annotation.
 15. Not used

## GC Map - Register Usage Code Annotation
"tinycl/arch/x86/tinycl_x86_key_gc_map.h" defines GC map in compressed format.

There are four type of GC map entries:
 1. Jump
 2. StdCall
 3. CallDesc2
 4. CallDesc3
