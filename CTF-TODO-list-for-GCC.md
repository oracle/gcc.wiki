# [#1] Testing of interaction of debug flags with -gctf/-gbtf

The CTF and BTF debug info generation process in GCC consumes the internal DWARF DIEs. Understandably, if there is sub-optimal internal DWARF in GCC, CTF/BTF generation will be affected.

For example, when a GCC user specifies flags -gLEVEL or -gtoggle (i.e. debug flags manipulating the debug_info_level variable in GCC) along with -gctf / -gbtf, the sections output by the compiler depends on the order of the specified flags. This behavior of GCC is not ideal and should be fixed.

    User specified flags    | debug_info_level variable | Outcome / User-visible behaviour
    ---------------------------------------------------------------------------------------
    -g0 -gctf -gtoggle      |        0 -> 2 -> 0          | emits no DWARF, emits no CTF
    -gctf -g0 -gtoggle      |        2 -> 0 -> 2          | emits DWARF, emits CTF

The solution here is to differentiate between:

1. user-specified debug info level which controls the output/emission of DWARF DIEs
2. internal GCC debug info level which controls the generation of DWARF DIEs

# [#2] Refactoring dwarf2out

There are two possibilities at this time:

1. Split off a dwarf2int.h: Split out the base DIE creation and attribute related APIs so entities like additional debug formats (CTF/BTF) can use it cleanly.
2. Split off a dwarf2cfi.h (for final.c and print-rtl.c): This suggestion was received by one of the maintainers.

# [#3] Tasks around CTF generation

## Make -gctf -gbtf work together
User should be able to get both .BTF and .ctf sections simultaneously for a CU if desired. Currently the user is not allowed to specify the two command line options together.

## Cleanup hash_table etc. in ctfc_delete_container ()
The CTF container structures can be cleaned up at ctf_debug_finalize () and do not need to be deferred for cleanup by the garbage collector.

## Revisit CTF_PADDING_FOR_ALIGNMENT in ctfout.c
This is not exactly mandated by the CTF format. It falls in the category of GCC quirk and ideally should be gotten rid of.