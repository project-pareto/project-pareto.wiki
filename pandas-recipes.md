# pandas recipes

## Aggregating (sum, avg, etc) over index columns

```py
df.groupby(df.index.names).sum()
```