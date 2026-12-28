# Q09 — Train / Validation / Test Splits

**Category:** Evaluation · **Difficulty:** Easy

## Question
Why do we need three separate sets (train, validation, test)? What goes wrong if we tune hyperparameters on the test set?

## Expected talking points
- Train: fit parameters
- Validation: select hyperparameters / model family
- Test: final unbiased estimate of generalization
- Data leakage through repeated test-set peeking

## Reference answer (English)
- **Training set** is used to learn the model parameters.
- **Validation set** is used to choose hyperparameters and make modeling decisions.
- **Test set** is touched only once at the very end to report the final performance.

If you repeatedly evaluate on the test set while tuning, you indirectly fit to it. The reported number becomes optimistically biased and no longer reflects true generalization.

## پاسخ مرجع (فارسی)
- **آموزش**: یادگیری پارامترهای مدل
- **اعتبارسنجی**: انتخاب ابرپارامترها و تصمیم‌های مدل‌سازی
- **آزمون**: فقط یک‌بار در انتها برای تخمین بدون‌تعصب عملکرد

اگر هنگام تنظیم مدل چندبار از مجموعه آزمون استفاده کنید، عدد نهایی خوش‌بینانه می‌شود و دیگر نشان‌دهنده تعمیم واقعی نیست.

## Follow-ups
- What is nested cross-validation?
- How do you handle time-series splits?
