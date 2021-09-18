# CTF generation

## Make -gctf -gbtf work together
User should be able to get both .BTF and .ctf sections if desired. Currently the user is not allowed to specify the two command line options together.

## Cleanup hash_table etc. in ctfc_delete_container ()
The CTF container structures can be cleaned up at ctf_debug_finalize () and do not need to be deferred for cleanup by the garbage collector.

## Revisit CTF_PADDING_FOR_ALIGNMENT in ctfout.c
This is not exactly mandated by the CTF format. It falls in the category of GCC quirk and ideally should be gotten rid of.