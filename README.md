# Pricing Turbo Options on Bitcoin

Analysis notebook that prices deep-in-the-money barrier ("turbo") options on Bitcoin and explores Greek behavior using binomial and trinomial pricing models.

## Repository contents
- `IEDA_4331_PROJECT_BARRIER.ipynb`: Colab research notebook containing data ingestion, pricing functions, experiments, and validation checks.
- `Turbo - Options Crypto.docx`: Supporting write-up/notes for the project.

## Highlights
- **Market data**: Pulls BTC price history from Yahoo Finance and computes annualized log-return volatility to drive scenarios.
- **Multiple pricing engines**: Implements Black-Scholes closed-form formulas plus binomial and trinomial tree pricers for European and American-style options.
- **Barrier/turbo coverage**: Extends the trees to handle barrier-style turbo structures and runs parity/convergence checks to benchmark accuracy.
- **Model validation**: Includes convergence sweeps, put-call parity tests, and accuracy comparisons against vanilla prices to show rigor.

## Quick start
Click the "Open in Colab" badge at the top of the notebook to run it in the cloud or:
1. **Set up a virtual environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
2. **Install dependencies:**
   ```bash
   pip install yfinance numpy pandas scipy matplotlib seaborn
   ```
3. **Run the notebook locally:**
   ```bash
   jupyter notebook IEDA_4331_PROJECT_BARRIER.ipynb
   ```
   
