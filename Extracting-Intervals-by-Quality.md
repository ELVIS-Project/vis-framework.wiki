In the following code, intervals are extracted by their quality (e.g., Major 7th, minor 3rd, Augmented 4th, diminished 5th).

To do this, I use the Workflow Manager, a python class in the VIS framework that simplifies the amount of code you need to write, and the `.settings` method, which I use to set the type of analysis for VIS to do (i.e. `'interval quality','true'`) in the following code.

Steps:

1. Write a file with the following code,  
2. Save it as test.py in a folder that holds both the "vis" folder and a folder called "xml" that holds a bunch of .xml files.   
3. Open terminal and `cd` into the same place as "test.py" 
4. Run `python test.py`    

```
from vis.workflow import WorkflowManager 
 
import os 
cwd=os.getcwd() 
fileDir=cwd+'/xml/' 
files=os.listdir(fileDir) 
print files 

wm = WorkflowManager([fileDir+x for x in files]) 
wm.load('pieces') 
wm.settings('n','interval quality','true') 
wm.run('intervals') 
wm.export('CSV','output_filename')
```