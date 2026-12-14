# Data Drift Report (v1 vs v2)

- Rows v1: 1200, Rows v2: 1500
- Common columns: ['customer_id', 'tenure_months', 'contract', 'internet_service', 'support_calls', 'churn']

## tenure_months
- v1 mean: 36.179, std: 21.258
- v2 mean: 36.381, std: 21.374
- mean diff: +0.202

## support_calls
- v1 mean: 1.414, std: 1.174
- v2 mean: 1.465, std: 1.208
- mean diff: +0.051

## churn
- v1 mean: 0.296, std: 0.457
- v2 mean: 0.313, std: 0.464
- mean diff: +0.018

## customer_id (distribution)
- v1: {'C100000': 0.001, 'C100001': 0.001, 'C100002': 0.001, 'C100003': 0.001, 'C100004': 0.001, 'C100005': 0.001, 'C100006': 0.001, 'C100007': 0.001, 'C100008': 0.001, 'C100009': 0.001}
- v2: {'C110000': 0.001, 'C110001': 0.001, 'C110002': 0.001, 'C110003': 0.001, 'C110004': 0.001, 'C110005': 0.001, 'C110006': 0.001, 'C110007': 0.001, 'C110008': 0.001, 'C110009': 0.001}

## contract (distribution)
- v1: {'month-to-month': 0.53, 'one-year': 0.242, 'two-year': 0.228}
- v2: {'month-to-month': 0.582, 'one-year': 0.228, 'two-year': 0.19}

## internet_service (distribution)
- v1: {'fiber': 0.436, 'dsl': 0.364, 'none': 0.2}
- v2: {'fiber': 0.46, 'dsl': 0.337, 'none': 0.203}
