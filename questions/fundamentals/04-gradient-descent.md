# Q08 — Gradient Descent vs Closed-Form Solution

**Category:** Fundamentals · **Difficulty:** Medium

## Question
When would you prefer gradient descent over a closed-form solution (e.g. normal equations) for linear regression?

## Expected talking points
- Computational complexity (O(n²p) vs iterative)
- Memory constraints
- Non-linear / non-convex objectives
- Online / streaming settings

## Reference answer (English)
The normal equation gives an exact solution in one step: θ = (XᵀX)⁻¹Xᵀy. It is great for small-to-medium problems, but inverting XᵀX costs roughly O(p³) and forming XᵀX costs O(np²).

Gradient descent (or its variants) only needs matrix-vector products and works well when:
- the number of features p is very large
- data does not fit in memory (mini-batch / streaming)
- the loss is not quadratic (logistic regression, neural nets, etc.)

In practice most modern models are trained with iterative optimizers.

## پاسخ مرجع (فارسی)
معادله نرمال جواب دقیق را در یک مرحله می‌دهد، ولی هزینه معکوس‌کردن ماتریس برای تعداد ویژگی زیاد سنگین است.

گرادیان نزولی وقتی ترجیح داده می‌شود که:
- تعداد ویژگی‌ها خیلی زیاد باشد
- داده در حافظه جا نشود
- تابع هزینه غیرخطی باشد (رگرسیون لجستیک، شبکه‌های عصبی و ...)

## Follow-ups
- What is the difference between batch, mini-batch and stochastic gradient descent?
- How does learning rate affect convergence?
