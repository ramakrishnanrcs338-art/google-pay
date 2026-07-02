# google-pay
google pay expense sharing

GOOGLE PAY-INSPIRED EXPENSE SHARING SYSTEM REPORT

1. Objective
The goal of this project is to build a simple and fair expense sharing system that can split expenses among users like Google Pay-style group settlements.

2. Methodology
The system accepts transaction records with date, payer, category, amount, split type, participants, and optional weights.
Equal split divides the amount equally among all participants.
Weighted split divides the amount based on user weights.
Refunds are treated as negative transactions and reversed across participants.
Final balances are calculated as paid minus share.

3. Data Processing Steps
Converted date values into datetime format.
Converted amount values into numeric format.
Split participant and weight fields into Python lists.
Removed missing critical records.
Standardized text fields for consistent processing.

4. Fairness Logic
Each user contributes according to the selected split rule.
If weights are invalid, the system falls back to equal split.
Overpayment and underpayment are resolved using a settlement plan.
This ensures that the system is fair even when some users pay more initially.

5. Edge Case Handling
Uneven contributions: handled through weighted splitting.
Missing payments: shown in the final balance summary.
Refunds: processed as negative expenses.
Invalid weight counts: handled by fallback equal split.
Zero weights: handled safely.

6. Key Insights
Users with positive balances should receive money.
Users with negative balances owe money.
Category-wise analytics show where most money is spent.
The settlement plan reduces the number of manual payments needed.

7. Challenges and Improvements
The current version uses sample data; real-world input can be added through CSV upload.
Future improvements can include authentication, database storage, and automatic transaction import.
Additional analytics can detect spending patterns over time and across groups.

8. Sample Result
- Total group expense: 8800.0
- Balance consistency check: 0.0
