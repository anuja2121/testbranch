import scipy.stats as stats
import math

# H0 -> sample mean = population mean
# Ha -> sample mean != population mean

# Significance Level = 0.05

# Sample data (exam scores)
scores = [78, 82, 79, 85, 88, 92, 95, 76, 80, 85] # sample mean=84 -> B

# Assumed population mean under the null hypothesis
population_mean = 82 # [1: 78, 2: 79, 3:86........100: 89] -> A

# Calculate sample mean and sample standard deviation
sample_mean = sum(scores) / len(scores)
sample_standard_deviation = math.sqrt(sum((x - sample_mean) ** 2 for x in scores) / (len(scores) - 1))

# Calculate t-statistic
t_statistic = (sample_mean - population_mean) / (sample_standard_deviation / math.sqrt(len(scores))) # 9/

# Degrees of freedom
degrees_of_freedom = len(scores) - 1

# Calculate p-value using the cumulative distribution function (CDF) of the t-distribution
p_value = 2 * (1 - stats.t.cdf(abs(t_statistic), df=degrees_of_freedom))

# Compare p-value with significance level
alpha = 0.05
if p_value < alpha:
    print("Reject the null hypothesis: There is enough evidence that the mean score is different from 75.")
else:
    print("Fail to reject the null hypothesis: Insufficient evidence that the mean score is different from 75.")

# Output the calculated t-statistic and p-value
print(f"Calculated t-statistic: {t_statistic}")
print(f"P-value: {p_value}")
print(f"Sample Mean: {sample_mean}, Std: {sample_standard_deviation}")
Fail to reject the null hypothesis: Insufficient evidence that the mean score is different from 75.
Calculated t-statistic: 1.0170952554312158
P-value: 0.33566918282736924
Sample Mean: 84.0, Std: 6.2182527020592095
