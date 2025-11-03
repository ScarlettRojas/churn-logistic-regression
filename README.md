cat > README.md << 'EOF'
# Churn – Logistic Regression (Baseline)

Notebook for customer churn prediction using Logistic Regression (clean baseline with clear metrics).

## File
- `notebooks/Churn_LogisticRegression.ipynb`

## Run
```bash
python -m venv .venv
# Windows:
source .venv/Scripts/activate
pip install numpy pandas scikit-learn jupyter matplotlib seaborn
jupyter notebook notebooks/Churn_LogisticRegression.ipynb
