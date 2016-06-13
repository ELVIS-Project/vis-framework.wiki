# Pandas

Pandas is a python package designed for easily structuring data. We use pandas in VIS to create the tables that you see as output to the indexers. However, pandas also has a lot of its own features that can be useful for making your analyses more powerful without having to do a lot of your own scripting. If you want to read more about pandas on your own, [this](http://pandas.pydata.org/pandas-docs/stable/index.html#) is a good place to do that. However, we will also walk you through some of the most applicable features in this documentation.

## Dataframe manipulation

### Concatenation

```python
pandas.concat([dataframe1, dataframe2], axis=1)
```

### Indexing by Column name

```python
dataframe1['noterest.NoteRestIndexer']['0']
```

### Get index

```python
dataframe1.index
```

### Describe

```python
score.describe()
```

### Each index

```python
score.values
```

## Filtering

The first step in this method of filtering is to concatentate the dataframes containing the information you will want to look at.
```python
combined = pandas.concat([dataframe1, dataframe2], axis=1)
```
Next is to indicate what the condition you want to filter your results by. For example, you could look at only places where the result in dataframe1 is a 2.
```python
condition = combined.loc[:, 'dataframe1'] == 2
```
Then, specify in which indexer you want to look at the corresponding results.
```python
location = combined.loc[:, 'dataframe2']
```
The results you are looking for then can be found by indexing the location by the condition.
```python
result = location[condition]
```

This is fairly abstract, so let's look at a musical example to make sense of this.

#### Musical Example #1

In order to perform one of these filterings, we first need to decide what question we want to ask. For this example, let's find out what intervals occur against the bass voice, when the bass is singing an F3. This involves first finding both the notes of the piece and the intervals.

Our condition is the bass voice singing F3, and the location at which we're looking for meaningful results is the intervals against the bass.

```python
import music21
import pandas
from vis.analyzers.indexers import noterest, interval

piece = music21.converter.parse('example.xml')
score = noterest.NoteRestIndexer(piece).run()

settings = {'simple or compound': 'compound', 'quality': True}
vints = interval.IntervalIndexer(score, settings).run()

combined = pandas.concat([score, vints], axis=1)
condition = combined.loc[:, 'noterestNoteRestIndexer']['3'] == 'F3'

location = combined.loc[:, 'interval.IntervalIndexer'][['0,3', '1,3', '2,3']]
result = location[condition]
```
