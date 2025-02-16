[How to do this programmatically?](https://github.com/rebordao/project-euler/blob/72884f0979788fe6a13750045f74d4eb0ea7ea3f/R/p5.R#L44)

```py
import math

def lcm(a, b):
    return a * b // math.gcd(a, b)

def find_n(k):
    N = 1
    for i in range(2, k + 1):
        N = lcm(N, i)
    return N

k = 20
print(find_n(k))
```