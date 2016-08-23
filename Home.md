Welcome to the Assignment_testing-a-potential-moderator wiki!
#ANOVA
import numpy
import pandas
import statsmodels.formula.api as smf 
import statsmodels.stats.multicomp as multi
import seaborn
import matplotlib.pyplot as plt


data = pandas.read_csv('diet_exercise.csv',low_memory=False)

#data["Diet"] = data["Diet"].astype('category')
#data['WeightLoss']= data['WeightLoss'].convert_objects(convert_numeric=True)

#dir(smf)

model1 = smf.ols(formula='WeightLoss ~ C(Diet)', data=data).fit()
print (model1.summary())

sub1 = data[['WeightLoss', 'Diet']].dropna()

print ("means for WeightLoss by Diet A vs. B")
m1= sub1.groupby('Diet').mean()
print (m1)

print ("standard deviation for mean WeightLoss by Diet A vs. B")
st1= sub1.groupby('Diet').std()
print (st1)

# bivariate bar graph
seaborn.factorplot(x="Diet", y="WeightLoss", data=data, kind="bar", ci=None)
plt.xlabel('Diet Type')
plt.ylabel('Mean Weight Loss in pounds')


sub2=data[(data['Exercise']=='Cardio')]
sub3=data[(data['Exercise']=='Weights')]

print ('association between diet and weight loss for those using Cardio exercise')
model2 = smf.ols(formula='WeightLoss ~ C(Diet)', data=sub2).fit()
print (model2.summary())

print ('association between diet and weight loss for those using Weights exercise')
model3 = smf.ols(formula='WeightLoss ~ C(Diet)', data=sub3).fit()
print (model3.summary())

print ("means for WeightLoss by Diet A vs. B  for CARDIO")
m3= sub2.groupby('Diet').mean()
print (m3)
print ("Means for WeightLoss by Diet A vs. B for WEIGHTS")
m4 = sub3.groupby('Diet').mean()
print (m4)


#OUTPUT
 OLS Regression Results                            
==============================================================================
Dep. Variable:             WeightLoss   R-squared:                       0.240
Model:                            OLS   Adj. R-squared:                  0.220
Method:                 Least Squares   F-statistic:                     12.00
Date:                Wed, 24 Aug 2016   Prob (F-statistic):            0.00133
Time:                        00:00:00   Log-Likelihood:                -119.06
No. Observations:                  40   AIC:                             242.1
Df Residuals:                      38   BIC:                             245.5
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
================================================================================
                   coef    std err          t      P>|t|      [95.0% Conf. Int.]
--------------------------------------------------------------------------------
Intercept       14.6550      1.089     13.457      0.000        12.450    16.860
C(Diet)[T.B]    -5.3350      1.540     -3.464      0.001        -8.453    -2.217
==============================================================================
Omnibus:                        2.489   Durbin-Watson:                   0.394
Prob(Omnibus):                  0.288   Jarque-Bera (JB):                1.352
Skew:                          -0.031   Prob(JB):               # #          0.509
Kurtosis:                       2.101   Cond. No.                         2.62
==============================================================================

Warnings:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
means for WeightLoss by Diet A vs. B
      WeightLoss
Diet            
A         14.655
B          9.320
standard deviation for mean WeightLoss by Diet A vs. B
      WeightLoss
Diet            
A       6.302086
B       2.779360
``