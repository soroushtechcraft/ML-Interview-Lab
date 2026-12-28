# Q03 — Classification Metrics

**Category:** Evaluation · **Difficulty:** Easy–Medium

## Question
When would you prefer Precision, Recall, F1, ROC-AUC, or PR-AUC? Give concrete scenarios.

## Expected talking points
- Class imbalance changes the usefulness of accuracy
- Precision vs Recall tradeoff and business cost
- ROC-AUC vs PR-AUC under imbalance

## Reference answer (English)
- **Precision** matters when false positives are expensive (e.g. spam filter that blocks legitimate email).
- **Recall** matters when false negatives are expensive (e.g. cancer detection).
- **F1** balances both when you need a single number.
- **ROC-AUC** is threshold-independent and works well when classes are balanced.
- **PR-AUC** is more informative under strong class imbalance because it focuses on the positive class.

Always ask: “What is the cost of each type of error in this business?”

## پاسخ مرجع (فارسی)
- **Precision** وقتی مهم است که مثبت نادرست هزینه بالایی دارد (مثلاً فیلتر اسپم که ایمیل‌های واقعی را مسدود می‌کند).
- **Recall** وقتی مهم است که منفی نادرست هزینه بالایی دارد (مثلاً تشخیص سرطان).
- **F1** تعادل بین این دو را نشان می‌دهد.
- **ROC-AUC** مستقل از آستانه است و وقتی کلاس‌ها متعادل‌اند خوب کار می‌کند.
- **PR-AUC** در داده‌های بسیار نامتعادل اطلاعات بیشتری می‌دهد.

## Follow-ups
- How do you choose a threshold after looking at the ROC curve?
- What is the relationship between F1 and the confusion matrix?
