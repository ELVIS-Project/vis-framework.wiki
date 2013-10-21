After a few hours of labour, I got the VIS API installed and working.

Here's example python code that exports a .csv file onto your desktop with the frequencies of all 2-grams in a collection of .xml files:

from vis.analyzers.indexers import noterest, interval, ngram
from vis.analyzers.experimenters import frequency, aggregator
from vis.models.indexed_piece import IndexedPiece
from vis.models.aggregated_pieces import AggregatedPieces
from pandas import DataFrame

# Import some downloaded files
import os
cwd=os.getcwd()
fileDir=cwd+'/vis/mydatabase/Bach/test/' # filed with .mid files
files=os.listdir(fileDir) # a list of all files in the directory

# prepare inputs and output-collectors
ind_ps = [IndexedPiece(os.path.abspath(fileDir+x)) for x in files]
interval_settings = {'quality': True}
ngram_settings = {'vertical': [0], 'n': 3}  # change 'n' as required
ngram_freqs = []

# prepare for and run the NGramIndexer
for piece in ind_ps:
    intervals = piece.get_data([noterest.NoteRestIndexer, interval.HorizontalIntervalIndexer], interval_settings)
    for part in intervals:
        ngram_freqs.append(piece.get_data([ngram.NGramIndexer, frequency.FrequencyExperimenter], ngram_settings, [part]))
 
# aggregate results of all pieces
agg_p = AggregatedPieces(ind_ps)
result = agg_p.get_data([aggregator.ColumnAggregator], [], {}, ngram_freqs)
result = DataFrame({'Frequencies': result})

# output a csv
result.to_csv('/Users/mikewinters/Desktop/that.csv')

%%%%%%
To run it, I put my python code (miketest2.py) in the directory above the vis installation:
e.g. /Vis-master/miketest2.py
NOT /Vis-master/vis/miketest2.py

and after cd-ing into Vis-master:
cd /Users/mikewinters/Desktop/Vis-master
python miketest2.py

I'm on MacOSX 10.7.5, cloned the repository on 10/16/2013 