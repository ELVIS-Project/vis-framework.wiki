# Pandas

* [What is _pandas_?](#what-is-pandas)
* [How does VIS use _pandas_?](#how-does-vis-use-pandas)
* [Terminology](#terminology)
* [_pandas_ Basics](#pandas-basics)
* [One Step Beyond](#one-step-beyond)
* [Advanced _pandas_](#advanced-pandas)

## What is pandas?

Pandas is a python package designed for easily structuring, displaying and manipulating data. The main parts you need to know are Series and DataFrames. Series are tables that only contain a single column, while DataFrames contain many Series (or columns). The distinction might not seem that big, but when we get into it, they often function differently.

[haut de la page](#pandas)

## How does VIS use pandas?
We use pandas in VIS to create the output of the indexers. It not only provides a nice way of visualizing said output, but also makes the internal work of the indexers much easier. Another benefit is that we can directly output pandas DataFrames to csv files, which can be viewed in Excel.

Pandas also has a lot of its own features that can be useful for making your analyses more powerful without having to do a lot of your own scripting. If you want to read more about pandas on your own, [this](http://pandas.pydata.org/pandas-docs/stable/index.html#) is a good place to do that. However, we will also walk you through some of the most applicable features in this documentation and demonstrate how using pandas directly is easier and faster.

[haut de la page](#pandas)

## Terminology

* **DataFrame** If you've ever used VIS before, you have probably seen a DataFrame at some point in the process, whether that was printing something in your terminal, or looking at the csv files downloaded from the client. Either way, the indexer output will hopefully not look to foreign to you. This is what the noterest indexer DataFrame looks like:
```
Indexer noterest.NoteRestIndexer                 
Parts                          0     1     2    3
0                             F4    F3  Rest   F3
8                             F4    F3   NaN   D3
10                            E4    G3   NaN   C3
12                            C4    A3  Rest   F3
15                           NaN   NaN   NaN   E3
16                          Rest    G3   NaN   C3
20                            G4   NaN   NaN  NaN
24                            A4    F3    F3   C4
27                           NaN   NaN   NaN   B3
28                           NaN  Rest   NaN   A3
29                           NaN   NaN   NaN   G3
30                           NaN   NaN   NaN   A3
32                            A4    C4   NaN  NaN
33                           NaN   NaN   NaN   G3
34                           NaN   NaN   NaN   F3
35                           NaN   NaN   NaN   E3
36                            A4    D4    F3   D3
40                            G4    B3    G3   E3
```

* **Series** In the above example, each part of the piece itself is a Series of data. Individually, the first part as a Series would look like this:
```
0        F4
8        F4
10       E4
12       C4
15      NaN
16     Rest
20       G4
24       A4
27      NaN
28      NaN
29      NaN
30      NaN
32       A4
33      NaN
34      NaN
35      NaN
36       A4
40       G4
```

* **NaN** NaN stands for "Not a Number", or "Not a Note" if you will. In either case, it means there is no value for that offset. Instead of leaving cells in the DataFrame blank, pandas fills in data-less spots with this. In the case of VIS, NaN indicates that neither a note nor a rest is being attacked, which means that a note or rest is being held.

* **Index** The index is the location of the data, in VIS also known as the offset. This is the column of numbers on the far left of the table:
```
[0.0, 8.0, 10.0, 12.0, 15.0, 16.0, 20.0, 24.0, 27.0, 28.0, 29.0, 30.0, 32.0, 33.0, 34.0, 35.0, 36.0, 40.0]
```
* **MultiIndex** Normally, a DataFrame has an index and column labels. VIS uses something on top of that, called MultiIndexing, with which you can add labels to the column labels. For example, a single-indexed DataFrame would look something like this:
```
Parts                          0     1     2    3
0                             F4    F3  Rest   F3
8                             F4    F3   NaN   D3
```
And the MultiIndexed DataFrame looks like this:
```
Indexer noterest.NoteRestIndexer                 
Parts                          0     1     2    3
0                             F4    F3  Rest   F3
8                             F4    F3   NaN   D3
```
There is an extra layer of abstraction here, but also additional information that is important for us to see what data we're actually looking at.

These are just some of the basic terms that you will come across later on. As long as you understand the basics now, more will become clear as you learn to use them.

[haut de la page](#pandas)

## Pandas Basics

Since we're looking at music, you might prefer to rotate your pandas DataFrames from their original orientation in order for it to look more like a musical score:
```python
dataframe.T
```
gives this output:
```
                                 0    8    10    12   15    16   20  24   27  
Indexer                  Parts                                                  
noterest.NoteRestIndexer 0        F4   F4   E4    C4  NaN  Rest   G4  A4  NaN   
                         1        F3   F3   G3    A3  NaN    G3  NaN  F3  NaN   
                         2      Rest  NaN  NaN  Rest  NaN   NaN  NaN  F3  NaN   
                         3        F3   D3   C3    F3   E3    C3  NaN  C4   B3   
```

If you want to look at only a subset of the full DataFrame, there are a number of ways to approach this. First, there are the head and tail functions. They show the first or last few events, respectively, of the DataFrame. To use this, call the function and pass it the number of events you want to see from the beginning or end:
```python
dataframe.head(3)
```
gives:
```
Indexer noterest.NoteRestIndexer              
Parts                          0   1     2   3
0                             F4  F3  Rest  F3
8                             F4  F3   NaN  D3
10                            E4  G3   NaN  C3
```
or,
```python
dataframe.tail(6)
```
gives:
```
Indexer noterest.NoteRestIndexer               
Parts                          0    1    2    3
672                           G4  NaN  NaN  NaN
673                          NaN   F4  NaN   D3
674                           F4   D4  NaN  B-2
676                          NaN   C4  NaN   C3
678                           E4  NaN  NaN  NaN
680                           F4  NaN   F3  NaN
```

You can also use the pandas location function to slice a range of the dataframe:
```python
dataframe.loc[8:24]
```
gives us:
```
Indexer noterest.NoteRestIndexer                
Parts                          0    1     2    3
8                             F4   F3   NaN   D3
10                            E4   G3   NaN   C3
12                            C4   A3  Rest   F3
15                           NaN  NaN   NaN   E3
16                          Rest   G3   NaN   C3
20                            G4  NaN   NaN  NaN
24                            A4   F3    F3   C4
```

To get the list of offsets present in the piece, simply get the index of the DataFrame and (optionally) convert it to a list:
```python
dataframe.index.tolist
```

Pandas has a built in function called describe. It gives a variety of statistics about the information in the DataFrame. For this example:
```python
dataframe.describe()
```
gives us:
```
Indexer noterest.NoteRestIndexer              
Parts                          0    1   2    3
count                        186  208  84  170
unique                        13   16  11   13
top                           A4   C4  D4   F3
freq                          41   30  13   31
```

[haut de la page](#pandas)

## One Step Beyond

One of the most basic things that you might find yourself wanting to do is separate out the parts of the piece you are looking at. There are a few ways of doing this. The most straightforward way is to index by the part name. First, however you will have to index into the first layer of the MultiIndex. This means adding the name of the indexer to your index:
```python
dataframe['noterest.NoteRestIndexer']
```
Once you are inside that index of the DataFrame, you can add on the part's name:
```python
dataframe['noterest.NoteRestIndexer']['2']
```
or
```python
dataframe[('noterest.NoteRestIndexer', '2')]
```

You might also want to look at all the parts, but one at a time, in which case you can use a for loop:
```python
for part in dataframe:
    dataframe[part]
```

Similarly, you might also want to look at what is happening at a particular offset. For this, you would use the location function in pandas:
```python
dataframe.loc[8]
```
and if you want to see that offset in a particular part:
```python
dataframe[('noterest.NoteRestIndexer', '2')].loc[8]
```

[haut de la page](#pandas)