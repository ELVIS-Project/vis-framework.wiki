Loading file-types which are not .xml may take several minutes depending on the file size.  Even on my not-to-shabby mac laptop, a 55kb .mid file takes almost 9 minutes to load!

```
from vis.workflow import WorkflowManager
 
import os
cwd=os.getcwd()
fileDir=cwd+'/mid/'
files=os.listdir(fileDir)
print files
 
wm = WorkflowManager([fileDir+x for x in files])
wm.load('pieces')  
```

The problem is mostly in the fact that Music21 (the converter) was not made for non-xml file types.  If you are working with a large database of non-xml file types, you might therefore explore external solutions to .xml conversion.  

Hopefully in the future this slowness can be overcome in the VIS/music21 framework.