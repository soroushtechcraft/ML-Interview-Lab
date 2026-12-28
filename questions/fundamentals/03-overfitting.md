# Q05 — Overfitting & Underfitting

**Category:** Fundamentals · **Difficulty:** Easy–Medium

## Question
What is overfitting and underfitting? How do you detect and mitigate each?

## Expected talking points
- Overfitting: low training error, high validation error
- Underfitting: high error on both train and validation
- Detection via learning curves
- Mitigation techniques

## Reference answer (English)
**Overfitting** occurs when a model captures noise instead of the underlying pattern. Training loss is low while validation loss is high. Common causes: too many parameters, insufficient data, no regularization.

**Underfitting** occurs when the model is too simple to capture the pattern. Both training and validation errors stay high.

**Detection:** plot learning curves (error vs. training set size or vs. epochs).

**Mitigation for overfitting:** more data, regularization (L1/L2/dropout), early stopping, simpler model, cross-validation.
**Mitigation for underfitting:** richer features, more complex model, reduce regularization, train longer.

## پاسخ مرجع (فارسی)
**بیش‌برازش** وقتی رخ می‌دهد که مدل نویز را به‌جای الگوی اصلی یاد بگیرد. خطای آموزش پایین و خطای اعتبارسنجی بالاست.

**کم‌برازش** وقتی مدل بیش از حد ساده است و هر دو خطا بالا می‌مانند.

**تشخیص:** رسم منحنی‌های یادگیری.

**کاهش بیش‌برازش:** داده بیشتر، منظم‌سازی، early stopping، مدل ساده‌تر.
**کاهش کم‌برازش:** ویژگی‌های غنی‌تر، مدل پیچیده‌تر، کاهش منظم‌سازی.

## Follow-ups
- What does a learning curve that plateaus at high error indicate?
- How does dropout help with overfitting in neural networks?
