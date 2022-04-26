#These are the first line(s) of code in this project.

import re

import pandas as pd

import numpy as np

import seaborn as sns

from datetime import datetime

from sklearn import preprocessing

from sklearn import linear_model

from sklearn.linear_model import LinearRegression

from google.colab import files

from sklearn.preprocessing import PolynomialFeatures

from sklearn.pipeline import make_pipeline

df = pd.read_csv('./Perth Data.csv')


df=df.dropna()

new_df = df [ ['PRICE', 'LAND_AREA', 'FLOOR_AREA','BUILD_YEAR', 'DATE_SOLD', 'POSTCODE', 'NEAREST_STN_DIST', 'BEDROOMS', 'BATHROOMS', 'GARAGE', 'CBD_DIST', 'NEAREST_SCH_RANK'] ]

corrM=new_df.corr()

sns.heatmap(corrM)

#We can see in the heat map pictured that there exist the strongest (albeit likely highly inter correlated and spurious) correlations between 
the price and the distance to the central business district (CBD_DIST) Floor Area, Bathrooms, and the rankings of the nearest school district. 

#We shall Plot the KDE estimator for va
sns.displot( data= df, x= 'PRICE', y= 'FLOOR_AREA', kind= 'kde')



