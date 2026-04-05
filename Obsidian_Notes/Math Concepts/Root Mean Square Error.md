In regression, you predict:
$$
\hat{y}_i  
$$

But the true value is:
$$y_i  $$
So the **error (residual)** is:
$$
e_i = y_i - \hat{y}_i  
$$

If you do:
$$
\frac{1}{n}\sum e_i  
$$

positives and negatives cancel → useless
Now we use:
$$
e_i^2 = (y_i - \hat{y}_i)^2  
$$
This:

- removes sign
- punishes big errors more!
That gives **Mean Squared Error (MSE)**:
$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2  $$
Problem:
- MSE is in **squared units** (e.g. dollars²  doesn't make sense)
So we take square root to bring it back:
$$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$

> RMSE = **typical size of your prediction error**

It's basically saying: 
> *“On average, how wrong am I?”*
### Example
If:
- RMSE = 2
Your predictions are typically off by about **2 units**
RMSE:
- heavily penalizes large mistakes
- prefers models with fewer big errors

So:
- 1 big mistake  hurts a lot
- many small mistakes = less bad
#  In regression specifically

Minimizing RMSE is equivalent to:

**finding the best-fitting line**

More precisely:
- Ordinary Least Squares (OLS) minimizes **MSE**
- which automatically minimizes **RMSE**
If your model is good:

$$
\text{RMSE} \approx \sigma  
$$

Where:
- ( $\sigma$ ) = standard deviation of the noise

So RMSE ≈ **noise level in your data**

RMSE tells you:
### 1. Model accuracy
- lower RMSE → better predictions
### 2. Signal vs noise
- if RMSE is high → data is noisy or model is bad
### 3. Overfitting clue
- low train RMSE + high test RMSE → overfitting
