# pandas recipes

## Displaying a DataFrame without the default index

Create a copy of the dataframe with the index set to empty strings:

```py
df.set_index([""] * len(df))
```

## Aggregating (sum, avg, etc) over multiindex fields

```py
df.groupby(df.index.names).sum()
```