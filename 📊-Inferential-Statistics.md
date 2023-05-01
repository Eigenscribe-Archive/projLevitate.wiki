# Sample Mean$

$$ \bar{x} = \frac{1}{n}\sum_{i=1}^{n}{x_i} $$
- Also denoted $\mu$ (double check)

# Standard Deviation
Two Definitions:

$$
\begin{align}
s_1 &= \frac{1}{n-1}\Bigg(\sum_{i=1}^{n}{(x_i-\bar{x})^2}\Bigg)^{1/2} \\  
\\ 
\\
s_2 &= \frac{1}{n}\Bigg(\sum_{i=1}^{n}{(x_i-\bar{x})^2}\Bigg)^{1/2} 
\end{align}
$$ 

***
📝 In MATLAB, `std(x,1)` returns the standard deviation of a sample data vector `x` according to the second definition  
- [ ] Figure out when to use which definition (5/1/23)

# Confidence Intervals