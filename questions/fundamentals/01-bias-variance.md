# Q01 — Bias-Variance Tradeoff

**Category:** Fundamentals · **Difficulty:** Easy–Medium

## Question
Explain the bias-variance tradeoff. How does model complexity affect bias and variance? Give a concrete example.

## Expected talking points
- Bias: error from overly simplistic assumptions (underfitting)
- Variance: error from sensitivity to small fluctuations in the training set (overfitting)
- Total expected error ≈ Bias² + Variance + Irreducible error
- As complexity ↑ → Bias ↓, Variance ↑

## Reference answer (English)
Bias measures how far the average prediction of a model is from the true value. High-bias models (e.g. linear regression on a non-linear problem) systematically miss the pattern.

Variance measures how much the prediction changes if we train on a different sample. High-variance models (e.g. a very deep decision tree) fit noise.

The classic illustration is polynomial regression: degree 1 has high bias, degree 20 has high variance. Cross-validation helps us find a sweet spot.

## پاسخ مرجع (فارسی)
بایاس نشان می‌دهد مدل به‌طور میانگین چقدر از مقدار واقعی فاصله دارد. مدل‌های با بایاس بالا (مثلاً رگرسیون خطی روی داده غیرخطی) الگوی اصلی را از دست می‌دهند.

واریانس نشان می‌دهد پیش‌بینی مدل با تغییر نمونه آموزشی چقدر نوسان می‌کند. مدل‌های با واریانس بالا (مثل درخت تصمیم خیلی عمیق) نویز را هم یاد می‌گیرند.

با افزایش پیچیدگی مدل، بایاس کم و واریانس زیاد می‌شود. هدف پیدا کردن تعادل مناسب است.

## Follow-ups
- How does bagging affect variance?
- How does regularization affect the tradeoff?
- What is the role of the irreducible error?
