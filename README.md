# C207 Final Project

Final machine-learning project for C207. This repository holds the Bitcoin transaction data used by the project.

## Files

| File | Description |
|---|---|
| `transactions.json` | Raw Bitcoin transactions, as pulled from Google BigQuery's public Bitcoin dataset. Each record has `size`, `block_timestamp`, `is_coinbase`, the full `inputs` / `outputs` (addresses and values in satoshi), `input_value`, `output_value` and `fee`. |
| `transactions_transformed.json` | Flattened feature table built from the raw data for model training: value and fee fields plus engineered features such as `input_count`, `output_count`, encoded `input_address` / `output_address`, `day_of_week` and `hour_of_day`. |

## Using the data

```python
import json
import pandas as pd

raw = json.load(open("transactions.json"))["transactions"]
features = pd.DataFrame(json.load(open("transactions_transformed.json")))
```

The model code itself is not in this repository.
