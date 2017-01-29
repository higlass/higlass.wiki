The preset color maps conform to the names in `matplotlib`. Their values can be calculated using the following code in a matplotlib notebook:

```python
%matplotlib inline

import matplotlib.pyplot as plt
import matplotlib as mpl

import numpy as np
import matplotlib.cm as cm

# create two input value ranges
granularity = 5;
gradient1 = np.linspace(0, 1, granularity)

for cm_name, cmap in [("jet", cm.jet), ('afmhot', cm.afmhot), 
                      ('hot', cm.hot), ('bwr', cm.bwr),
                      ('cubehelix', cm.cubehelix), ('rainbow', cm.rainbow)]:
    norm = mpl.colors.Normalize(vmin=0, vmax=1)
    sm = cm.ScalarMappable(norm=norm, cmap=cmap)

    a = ["rgba" + str((int(256 * a[0]), int(256 * a[1]), int(256 * a[2]), a[3])) + "" 
         for a in [sm.to_rgba(g) for g in gradient1]]

    print cm_name, a
```