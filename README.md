# NovaSphere delivery analysis

Our UConn team's work on the NovaSphere Logistics case for the 2025 Iowa Graduate Business Analytics Case Competition. The question was how to make deliveries faster, cheaper and cleaner.

## What the data shows

There are 350 deliveries, each with a time, weight, cost and carbon emissions. You'd expect heavier packages to cost more. In this file they don't. The strongest link between any two columns is about 0.09, which is close to nothing. So the averages are usable, but you can't predict cost from weight here.

## Files

| Folder or file | What it is |
|---|---|
| `Analysis_Using _Python/IOWA Competition.ipynb` | Cleaning and charts |
| `Analysis_Using _Python/NovaSphere_logistics_raw_data.csv` | The raw data |
| `LLM_IMPLEMENTATION/ai_data_analyst.py` | A Streamlit app where you upload a file and ask about it in plain English |
| `IOWA Case Study Competition.pdf` | The case |

## Run the app

```
pip install -r LLM_IMPLEMENTATION/requirements.txt
streamlit run LLM_IMPLEMENTATION/ai_data_analyst.py
```

You need your own OpenAI key. The data came with the competition case.
