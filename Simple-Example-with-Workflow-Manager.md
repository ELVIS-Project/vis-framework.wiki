The workflow manager is really cool and simplifies the code.  

The following example exports a sorted list of vertical intervals, arranged by the number of occurrences.

```code

code

```
(({this}))
(({from vis.workflow import WorkflowManager}))

import os  
cwd=os.getcwd()  
fileDir=cwd+'/test/'   
files=os.listdir(fileDir)   
print files`  

wm = WorkflowManager([fileDir+x for x in files])
wm.load('pieces')
wm.run('intervals')
wm.export('CSV','output_filename')
}))