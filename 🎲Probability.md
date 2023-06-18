# 🔰 Notation
- Discrete RVs $\rightarrow$ **probability mass function**  $P_X(x)$
  - CDF: $$\sum_{i=1}^{n}{P_X(x_i)} =1$$    

- Random RVs $\rightarrow$ **probability distribution function**  $f_X(x)$
  - CDF: $$\int_{-\infty}^{\infty}{f_X(x)dx} =1$$  

# 🟣 Bayes' Theorem
$$ P(A|B) = \frac{P(B|A)P(A)}{P(B)}  $$

# 📒 Counting 
- $n!=$ number of ways to arrange $n$ distinct objects into an ordered sequence
- **Permutation** = number of ways to choose an ORDERED sample of $k$ elements from a set of $n$ distinct objects WITHOUT replacement
$$\frac{n!}{(n-k)!}$$ 
- **Combination** = number of ways to choose an UNORDERED sample of $k$ elements from a set of $n$ distince objects WITHOUT replacement
$$\binom{n}{k}=\frac{n!}{k!(n-k)!}$$
- **Multiplicity** $\Omega=$ number of ways to split $n$ items into $m$ groups of size $k_i$; number of macrostates 
$$\Omega = \frac{n!}{k_1! \cdots k_m!}$$  where $\displaystyle\sum_{i=1}^{m}{k_i}=n$