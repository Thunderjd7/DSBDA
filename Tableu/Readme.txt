Cell 1 — Import Libraries

import pandas as pd
import numpy as np
Cell 2 — Load Dataset
df1 = pd.read_csv("air_quality.csv")
df2 = pd.read_csv("air_quality2.csv")

print(df1.head())
print(df2.head())


Cell 3 — Check Dataset Information

print(df1.info())
print(df1.isnull().sum())
Cell 4 — Data Cleaning (Remove Null Values)
df1 = df1.dropna()

print(df1.isnull().sum())

Cell 5 — Remove Duplicate Records


df1 = df1.drop_duplicates()

print(df1.shape)
Cell 6 — Fill Missing Numerical Values
numeric_cols = df1.select_dtypes(include=np.number).columns

df1[numeric_cols] = df1[numeric_cols].fillna(df1[numeric_cols].mean())

print(df1.head())


Cell 7 — Data Integration (Merge Two Datasets)
merged_data = pd.concat([df1, df2], ignore_index=True)

print(merged_data.head())


Cell 8 — Final Dataset Information

print(merged_data.info())
print(merged_data.shape)


Cell 9 — Save Integrated Dataset

merged_data.to_csv("cleaned_integrated_air_quality.csv", index=False)

print("File Saved Successfully")