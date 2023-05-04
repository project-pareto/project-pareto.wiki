# pandas recipes

## Aggregating (sum, avg, etc) over multiindex fields

```py
df.groupby(df.index.names).sum()
```