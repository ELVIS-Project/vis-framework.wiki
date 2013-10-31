The workflow manager is really cool and simplifies the code.  

The following example exports a sorted list of vertical intervals, arranged by the number of occurrences.

```
from vis.workflow import WorkflowManager

import os  
cwd=os.getcwd()  
fileDir=cwd+'/test/'   
files=os.listdir(fileDir)

wm = WorkflowManager([fileDir+x for x in files])
wm.load('pieces')
wm.run('intervals')
wm.export('CSV','output_filename')
```

Which will work if you run this script in python in the directory ABOVE the vis directory. For example, if 'vis' is in a folder on the desktop (called vis), and test.py is on the desktop, in Terminal, you run:
```
cd ~/Desktop
python test.py
```
And the output is a .csv file in 'output_filename.csv' on your desktop.

For this script, your music files (for me .xml) are in a folder called 'test', which is also on the desktop.



)