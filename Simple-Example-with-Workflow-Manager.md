The workflow manager is really cool and simplifies the code.  

The following example exports a sorted list of vertical intervals, arranged by the number of occurrences.  

` 1 from vis.workflow import WorkflowManager
  2 
  3 import os
  4 cwd=os.getcwd()
  5 fileDir=cwd+'/test/'
  6 files=os.listdir(fileDir)
  7 print files
  8 
  9 wm = WorkflowManager([fileDir+x for x in files])
 10 wm.load('pieces')
 11 wm.run('intervals')
 12 wm.export('CSV','output_filename.csv')
`