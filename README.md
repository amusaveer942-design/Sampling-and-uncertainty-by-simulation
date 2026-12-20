# Sampling and Uncertainty by Simulation

Workora Data Science internship, Task 1. This project uses random numbers to show why averages of samples behave predictably, and how sure we can be about an average worked out from one small sample.

All data is generated inside the notebook (made-up waiting times from an exponential distribution with an average of 10 minutes), so there is nothing to download.

## Files

| File | What it is |
|---|---|
| `simulation-completed.ipynb` | The completed notebook with code, charts, outputs and written explanations |
| `simulation_completed.py` | The same code as a plain Python script |

## What the project does

1. **Fair die:** rolls a die 10,000 times and compares the share of each face with 1 in 6.
2. **Sample means:** takes 1,000 samples each of size 5, 30 and 100 from a skewed distribution and plots a histogram of the sample means for each size.
3. **Central limit theorem:** explains how the centre, spread and shape of the means change as samples grow.
4. **Bootstrap:** builds a 95% bootstrap interval for the mean of one sample of 40 waits, using 5,000 resamples.
5. **Interpretation:** five plain sentences on what the interval tells you and what it does not.

## Key results

| Check | Result |
|---|---|
| Die shares | All within 0.005 of 1/6 (0.167) |
| Spread of sample means, n = 5 / 30 / 100 | 4.29 / 1.87 / 1.02, close to 10 / square root of n (4.47 / 1.83 / 1.00) |
| Centre of sample means | About 10 minutes for every sample size |
| Shape | Lopsided at n = 5, close to a bell at n = 30, a narrow bell at n = 100 |
| Sample of 40 | Mean 9.63, median 5.05, longest wait 64.0 minutes |
| 95% bootstrap interval for the mean | **6.60 to 13.46 minutes** |

## Main takeaways

- Single waits are skewed, but averages of larger samples centre on the true mean, get narrower by about 1 / square root of n, and become bell-shaped (the central limit theorem).
- The bootstrap treats one sample as a small copy of the population and shows how much the mean could move if the data were collected again.
- A 95% interval does not mean there is a 95% chance the true mean is inside it. It means that about 95% of intervals built this way would contain the true mean.
- The interval is about the average, not about single waits, which vary far more.
- Only more real data narrows the interval. More resampling does not.

## How to run

**Google Colab (easiest):**
1. Go to https://colab.research.google.com
2. Choose **File, then Upload notebook**, and pick `simulation-completed.ipynb`.
3. Click **Runtime, then Run all**.

**On your own computer:**

```bash
pip install numpy pandas matplotlib
python simulation_completed.py
```

For the notebook, also run `pip install notebook`, then `jupyter notebook`.

## Tools

Python, NumPy, pandas, Matplotlib.

## Notes

Random generators use fixed seeds, so the results are the same every time the code is run. The practice material was created by Workora, and the people, patients, companies and events in it are made up.
