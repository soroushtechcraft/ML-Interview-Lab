# Q07 — Feature Importance

**Category:** Interpretability · **Difficulty:** Medium

## Question
How can you measure feature importance? Compare impurity-based importance, permutation importance, and SHAP.

## Expected talking points
- Impurity / Gini importance (fast but biased toward high-cardinality features)
- Permutation importance (model-agnostic, more reliable)
- SHAP values (game-theoretic, local + global explanations)

## Reference answer (English)
**Impurity-based importance** (used in Random Forest / GBM) measures how much a feature reduces impurity across all splits. It is fast but can overstate the importance of features with many unique values.

**Permutation importance** randomly shuffles one feature and measures the drop in model score. It is model-agnostic and respects interactions better, but is computationally heavier and can be misleading under correlated features.

**SHAP** (SHapley Additive exPlanations) attributes the prediction of each instance to its features using cooperative game theory. It provides both local (per-sample) and global explanations and is currently one of the most trusted methods, though more expensive to compute.

## پاسخ مرجع (فارسی)
**اهمیت مبتنی بر ناخالصی** در درخت‌ها سریع است ولی ممکن است ویژگی‌های با کاردینالیتی بالا را بیش از حد مهم نشان دهد.

**اهمیت جایگشتی** با به‌هم‌ریختن تصادفی یک ویژگی و اندازه‌گیری افت امتیاز کار می‌کند. مدل‌آگنوستیک است و قابل‌اعتمادتر، ولی هزینه محاسباتی بیشتری دارد.

**SHAP** با نظریه بازی سهم هر ویژگی را در پیش‌بینی مشخص می‌کند و هم توضیح محلی و هم سراسری می‌دهد.

## Follow-ups
- What happens to permutation importance when two features are highly correlated?
- How do you explain a single prediction to a non-technical stakeholder?
