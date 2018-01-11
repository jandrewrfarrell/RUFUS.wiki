# Common errors
RUFUS has dependancies on external libraries and resources.  If Rufus isn't running properly, it is likely that an external resource cannot be located, or was not built properly.

## Installation errors

## Runtime errors

### Cannot access human reference

Rufus needs access to the human reference in order to produce a vcf file.  If RUFUS is unable to access the human reference, you will see an error message similar to the following:

```
could not open /uufs/chpc.utah.edu/common/home/u0991464/d1/home/farrelac/RUFUS/bin/gkno_launcher/resources/homo_sapiens/build_37_version_3/human_reference_v37_decoys
```

To fix this, ensure that there is a human reference file inside the gkno_launcher directory located inside your RUFUS bin.