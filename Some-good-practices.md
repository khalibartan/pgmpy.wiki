####list() vs [] for declaring an empty list
```python
%timeit(list())
10000000 loops, best of 3: 158 ns per loop
```
```python
%timeit([])
10000000 loops, best of 3: 31.8 ns per loop
```
Since we don't declare empty lists very often, this might not affect the performance much. But the most widely accepted practice is to use `[]`.

So, we should be using `[]` rather than `list()`