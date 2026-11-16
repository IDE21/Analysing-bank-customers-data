# Bank Customer Analysis

My first project in the SDA & INE Data Science Bootcamp: exploratory analysis of 10,127 credit-card customers, including who stays and who leaves (attrition).

## Data (`bank_customers.csv`)

13 columns, including `Attrition_Flag` (existing vs. attrited customer), age, gender, dependents, education, marital status, income category, card category, number of products held, credit limit, revolving balance, and transaction amount and count. The data is anonymised and has no names or account numbers.

## What the notebook does

- Cleans and inspects the data with **pandas**.
- Explores customer demographics, income, card type and transaction behaviour.
- Visualises the distributions with **matplotlib**.

## Run it

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook Project1_INE.ipynb
```

The notebook reads `/content/bank_customers.csv` (Colab). Locally, change it to `bank_customers.csv`.

## License

[MIT](LICENSE)
