# Q02 — L1 vs L2 Regularization

**Category:** Fundamentals · **Difficulty:** Medium

## Question
Compare L1 (Lasso) and L2 (Ridge) regularization. When would you prefer one over the other?

## Expected talking points
- L2: quadratic penalty → shrinks weights but rarely zeros them
- L1: absolute penalty → encourages sparsity (feature selection)
- Geometric intuition (diamond vs circle constraint)
- Elastic Net as a combination

## Reference answer (English)
Both add a penalty term to the loss to prevent large weights.

- **Ridge (L2)** adds λ‖w‖₂². It shrinks coefficients smoothly toward zero but keeps all features. Useful when most features are relevant and multicollinearity exists.
- **Lasso (L1)** adds λ‖w‖₁. The diamond-shaped constraint region tends to produce sparse solutions (many exact zeros). Preferred when we believe only a subset of features matter.

Elastic Net combines both and often works better when features are correlated.

## پاسخ مرجع (فارسی)
هر دو یک جمله جریمه به تابع هزینه اضافه می‌کنند تا وزن‌های بزرگ جریمه شوند.

- **Ridge (L2)** وزن‌ها را به‌صورت نرم به سمت صفر می‌کشد ولی معمولاً صفر مطلق نمی‌کند. وقتی تقریباً همه ویژگی‌ها مفیدند مناسب است.
- **Lasso (L1)** باعث خلوت‌شدن (sparsity) می‌شود و عملاً انتخاب ویژگی انجام می‌دهد. وقتی فقط زیره‌ای از ویژگی‌ها مهم‌اند ترجیح داده می‌شود.

## Follow-ups
- What happens when λ → ∞?
- How do you choose λ in practice?
