# Dataset Information - MICROPROJECT 1.2

## Recommended Dataset: Iris Dataset

**Description:**
- 150 samples of iris flowers
- 4 features: sepal length, sepal width, petal length, petal width
- 3 classes: Iris-setosa, Iris-versicolor, Iris-virginica

**How to Load:**
```python
from sklearn.datasets import load_iris
import pandas as pd

iris = load_iris()
df = pd.DataFrame(iris.data, columns=iris.feature_names)
df['target'] = iris.target
print(df.head())
```

## Alternative: Any small CSV (e.g., Titanic, Wine)

**How to Load a CSV:**
```python
import pandas as pd
df = pd.read_csv('yourfile.csv')
print(df.head())
```

## Why These Datasets?
- Clean, well-known, easy to visualize
- Perfect for practicing with Pandas, NumPy, Matplotlib, and Scikit-learn
