# Q04 — Cross-Validation Strategies

**Category:** Evaluation · **Difficulty:** Medium

## Question
Explain k-fold, stratified k-fold, and time-series cross-validation. When is each appropriate?

## Expected talking points
- Purpose of CV: estimate generalization error and tune hyperparameters
- Stratification preserves class ratios
- Time-series must respect temporal order (no future leakage)

## Reference answer (English)
- **k-fold**: randomly split into k folds; train on k-1, validate on the remaining. Good default for i.i.d. data.
- **Stratified k-fold**: same as k-fold but keeps the percentage of samples for each class. Essential for imbalanced classification.
- **Time-series CV** (e.g. walk-forward): training set always precedes the validation set in time. Using ordinary k-fold would leak future information and produce overly optimistic scores.

Nested cross-validation is used when both model selection and performance estimation are required.

## پاسخ مرجع (فارسی)
- **k-fold**: داده را تصادفی به k بخش تقسیم می‌کند. برای داده‌های i.i.d. مناسب است.
- **Stratified k-fold**: نسبت کلاس‌ها را در هر fold حفظ می‌کند و برای داده‌های نامتعادل ضروری است.
- **Time-series CV**: همیشه مجموعه آموزش از نظر زمانی قبل از اعتبارسنجی است تا نشت اطلاعات آینده رخ ندهد.

## Follow-ups
- What is nested cross-validation?
- How does Leave-One-Out relate to k-fold?
