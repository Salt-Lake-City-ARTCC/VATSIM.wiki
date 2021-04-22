Alias2Facility uses a command line interface.


## The general command to run the program is:
```
[/path/to/Alias2Facility.exe] [/path/to/VRCAliasFile] [{/path/to/oldFacility1.gz /path/to/newFacility1.gz}] ({/path/to/oldFacility2.gz /path/to/newFacility2.gz}...)
```

### The key to understand the symbols in the above command is:
Symbol | Meaning
------ | -------
[] | required
() | optional
{} | parameter grouping
... | optionally repeated parameter or parameter group

The first part (/path/to/Alias2Facility.exe) follows the syntax of the shell environment you are working in.

## Examples in Windows:
* The first example shows how to run the program in powershell from its install directory when it is not in the PATH environment variable.
* The first example only shows it updated the BIL and BOI facility files, but more (or all) are possible.
* The first example also shows a case where the "new" names and the "old" names are the same. When that happens, the program __*OVERWRITES the originals*__.
```powershell
PS C:\> cd 'C:\Program Files (x86)\Alias2Facility'
PS C:\Program Files (x86)\Alias2Facility> dir


    Directory: C:\Program Files (x86)\Alias2Facility


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2019-02-21     10:00        1141248 7z.dll
-a----        2021-04-22     00:53         113152 Alias2Facility.exe
-a----        2021-04-22     00:53        1978368 Alias2Facility.pdb


PS C:\Program Files (x86)\Alias2Facility> .\Alias2Facility.exe 'C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)\ALIAS FILES\ZLC ALIAS.txt' 'C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)\vSTARS\BIL vSTARS - Beta.gz' 'C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)\vSTARS\BIL vSTARS - Beta.gz' 'C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)\vSTARS\BOI vSTARS - Beta.gz' 'C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)\vSTARS\BOI vSTARS - Beta.gz'
```

* The next example shows how to run the program in powershell from a directory that is NOT the install directory when it is NOT in the PATH environment variable in Windows.
* The next example only shows it updated the BIL and BOI facility files, but more (or all) are possible.
* The next example also shows a case where the "new" names and the "old" names are the same. When that happens, the program __*OVERWRITES the originals*__.
```powershell
PS C:\> cd 'C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)'
PS C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)> dir


    Directory: C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
da----        2021-04-21     19:00                ALIAS FILES
da----        2021-03-16     21:14                POF FILE
da----        2021-04-21     19:00                SECTOR FILES
da----        2021-04-21     19:00                vERAM
da----        2021-04-21     19:00                vSTARS


PS C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)> dir vSTARS


    Directory: C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)\vSTARS


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2021-04-21     16:02        2924944 Airports.xml
-a----        2021-04-21     17:59        3080822 BIL vSTARS - Beta.gz
-a----        2021-04-21     17:59        1888390 BOI vSTARS - Beta.gz
-a----        2021-04-21     17:59        1531976 BZN vSTARS - Beta.gz
-a----        2021-04-21     17:59        1296317 GPI vSTARS - Beta.gz
-a----        2021-04-21     17:59        1390991 GTF vSTARS - Beta.gz
-a----        2021-04-21     17:59        1312870 HLN vSTARS - Beta.gz
-a----        2021-04-21     17:59        1295797 IDA vSTARS - Beta.gz
-a----        2021-04-21     18:00        1285534 JAC vSTARS - Beta.gz
-a----        2021-04-21     18:00        1296816 MSO vSTARS - Beta.gz
-a----        2021-04-21     18:00        1316113 OGD vSTARS - Beta.gz
-a----        2021-04-21     18:00        1287231 PIH vSTARS - Beta.gz
-a----        2021-04-21     18:00        1312560 PVU vSTARS - Beta.gz
-a----        2021-04-21     18:00        1929247 S56 vSTARS - Beta.gz
-a----        2021-04-21     18:00        1287689 SUN vSTARS - Beta.gz
-a----        2021-04-21     18:00        1291287 TWF vSTARS - Beta.gz
-a----        2021-04-21     16:02        9494114 Waypoints.xml

PS C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)> dir 'ALIAS FILES'


    Directory: C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)\ALIAS FILES


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2021-04-21     16:03        6544769 ZLC ALIAS.txt


PS C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)> dir 'C:\Program Files (x86)\Alias2Facility'


    Directory: C:\Program Files (x86)\Alias2Facility


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2019-02-21     10:00        1141248 7z.dll
-a----        2021-04-22     00:53         113152 Alias2Facility.exe
-a----        2021-04-22     00:53        1978368 Alias2Facility.pdb


PS C:\Users\myUser\Dropbox\zlc public\ZLC Facility Files (Live Update)> 'C:\Program Files (x86)\Alias2Facility\Alias2Facility.exe' '.\ALIAS FILES\ZLC ALIAS.txt' '.\vSTARS\BIL vSTARS - Beta.gz' '.\vSTARS\BIL vSTARS - Beta.gz' '.\vSTARS\BOI vSTARS - Beta.gz' '.\vSTARS\BOI vSTARS - Beta.gz'
```