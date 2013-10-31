The workflow manager is really cool and simplifies the code.  

The following example exports a sorted list of vertical intervals, arranged by the number of occurrences.  

1. Put the music you want to analyze in a folder called 'test' which is on your desktop.
2. Paste the following code into a file called 'test.py', and put that file on your desktop.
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
3. Run `'python test.py'` in your Terminal:
```
cd ~/Desktop
python test.py
```
And the output is a .csv file in 'output_filename.csv' on your desktop.

For this, and in all examples, you should have the 'vis' folder in the directory you are running your scripts in.  In the previous example, you should also have the 'vis' folder on your desktop.  i.e. in Terminal

```
cd ~/Desktop
ls
```
includes
`test.py test vis`

