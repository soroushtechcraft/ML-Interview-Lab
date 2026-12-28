# Q06 — Bagging vs Boosting

**Category:** Ensemble Methods · **Difficulty:** Medium

## Question
Compare bagging and boosting. When would you choose Random Forest over Gradient Boosting (or vice versa)?

## Expected talking points
- Bagging: parallel, reduces variance
- Boosting: sequential, reduces bias
- Random Forest vs GBM trade-offs (speed, tuning, interpretability)

## Reference answer (English)
**Bagging** (Bootstrap Aggregating) trains multiple models independently on bootstrap samples and averages their predictions. It mainly reduces variance. Random Forest is bagging applied to decision trees with feature randomness.

**Boosting** trains models sequentially; each new model focuses on the residual errors of the previous ones. It mainly reduces bias. Examples: AdaBoost, Gradient Boosting, XGBoost, LightGBM.

**When to prefer Random Forest:** fewer hyperparameters, naturally parallel, robust out-of-the-box, less prone to overfitting on noisy data.

**When to prefer Gradient Boosting:** usually higher accuracy when carefully tuned, better for tabular competitions, handles heterogeneous features well.

## پاسخ مرجع (فارسی)
**Bagging** چند مدل را به‌صورت مستقل روی نمونه‌های بوت‌استرپ آموزش می‌دهد و پیش‌بینی‌ها را میانگین می‌گیرد. عمدتاً واریانس را کم می‌کند. جنگل تصادفی نمونه معروف آن است.

**Boosting** مدل‌ها را پشت‌سرهم آموزش می‌دهد؛ هر مدل روی خطای باقی‌مانده مدل قبلی تمرکز می‌کند. عمدتاً بایاس را کم می‌کند.

**ترجیح Random Forest:** تنظیم کمتر، موازی‌سازی آسان، پایدارتر روی داده نویزی.
**ترجیح Gradient Boosting:** دقت بالاتر با تنظیم دقیق، مناسب داده جدولی.

## Follow-ups
- Why does Random Forest use feature subsampling?
- What is the role of the learning rate in boosting?
