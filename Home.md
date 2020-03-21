In class programming:
1. Use the use case in the class:
 a.Add moreDense layers to the existing code and check how the accuracy changes.

2. Change the data source to Breast Cancerdataset * available in the source folder and make required changes

3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).

from sklearn.preprocessing 
import StandardScaler
sc =StandardScaler()
