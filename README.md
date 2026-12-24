cd iris-azure-ml
```
 
**2. Create and activate a virtual environment**
 
```bash
python -m venv .venv
 
# macOS / Linux
source .venv/bin/activate
 
# Windows
.venv\Scripts\activate
```
 
**3. Install the packages and train**
 
```bash
pip install -r requirements.txt
python train.py
```
 
This creates:
 
- `outputs/model/`: the trained model in MLflow format
- `outputs/predictions.csv`: predictions for the flowers in `flowers.csv`
 
### Options
 
| Option | Default | Description |
|---|---|---|
| `--C` | `1.0` | Inverse regularisation strength |
| `--test-size` | `0.2` | Share of the data held back for testing |
| `--flowers` | `flowers.csv` | CSV of flowers to classify |
| `--output-dir` | `outputs` | Where results are saved |
 
Example: `python train.py --C 0.5 --test-size 0.3`
 
## Results
 
With the default settings, the model reaches **93.3% accuracy** on 30 test flowers.
 
| Species | Precision | Recall | F1-score |
|---|---|---|---|
| setosa | 1.00 | 1.00 | 1.00 |
| versicolor | 0.90 | 0.90 | 0.90 |
| virginica | 0.90 | 0.90 | 0.90 |
 
## Run in Azure Machine Learning
 
You need an Azure ML workspace, a compute cluster, and the Azure CLI with the `ml` extension.
 
1. In `train-job.yml`, change `cpu-cluster` to the name of your compute cluster.
2. Sign in and submit the job:
 
```bash
az login
az ml job create --file train-job.yml --resource-group <resource-group> --workspace-name <workspace>
```
 
The job's metrics and output files appear in Azure Machine Learning studio.
 
## Security
 
Credentials, virtual environments and trained models are excluded through `.gitignore`. Never commit keys, passwords or connection strings.
 
