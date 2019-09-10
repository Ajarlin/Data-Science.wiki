# [Key Data Structures]

**Only two types you will ever need**
### Data Frames
  * a 2D Data structure to hold data identified by rows and columns.

### Series
  * a one-dimensional labeled array capable of holding any data type (integers, strings, floating point numbers, python objects, etc.)
   
## Representation of DataFrames
  * Column names: Must be unique
  * Left: The index values are all unique and numeric, acting as a row number
  * Right: The index values are named and non-unique

# [Create a Data frame]
    import pandas as pd
    import numpy as np
    tmp = pd.DataFrame()
    tmp

# [Create a Panda Series]
    import pandas as pd
    tmp = pd.Series([2,3,3,4])
    tmp

# [Reading a CSV file to create a Data Frame]
    import pandas as pd
    import numpy as np
    import matplotlib as plt
    pd._version_
    %matplotlib inline
    df=pd.read_csv("filename.csv")
    df.head()


