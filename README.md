# MapReduce with Hadoop and Parallel Linear Fitting

> Two big-data exercises on an astronomy corpus: word-frequency analysis with Hadoop MapReduce (Python streaming),
> and a linear fit between star formation rate and 144 MHz radio luminosity parallelised with `multiprocessing`
> and submitted to a cluster with a `.qsub` batch script.

## Part 1 - Word frequency with Hadoop MapReduce
| Task | What it does | Code |
|---|---|---|
| 1. Cleaning | Removes stop words, paper vocabulary (section, table, figure(s), plot(s), panel(s), shows, presents, demonstrates...), citations such as "Jones et al. (2019)" and numbers; acronyms like AGN keep their capitals | `part1_mapreduce/clean_text.py` |
| 2. MapReduce job | Hadoop Streaming word count: the mapper emits `word<TAB>1`, the reducer sums the counts | `mapper.py`, `reducer.py`, `run_hadoop.sh` |
| 3. Documentation | Steps, challenges and lessons learned | `docs/report_template.md` |
| 4. Table | Most used and least used words with their counts | `word_table.py` |
| 5. Word cloud | Word cloud from the cleaned document | `wordcloud_plot.py` |

```bash
python3 part1_mapreduce/clean_text.py data/document.txt data/cleaned.txt

# test locally (same logic as Hadoop: map, sort, reduce)
cat data/cleaned.txt | python3 part1_mapreduce/mapper.py | sort | python3 part1_mapreduce/reducer.py > results/word_counts.tsv

# or on a Hadoop cluster
bash part1_mapreduce/run_hadoop.sh data/cleaned.txt

python3 part1_mapreduce/word_table.py results/word_counts.tsv 20
python3 part1_mapreduce/wordcloud_plot.py results/word_counts.tsv
```

## Part 2 - Parallel linear fit
`part2_parallel_fit/fit_parallel.py`
1. **Loads** the dataset (CSV, Parquet or FITS) and the two relevant columns; missing or infinite values are removed
   (they make the fit return `nan`).
2. **Linear function** `linear(x, m, c) = m * x + c`, fitted with `scipy.optimize.curve_fit`.
3. **Parallelisation**: the data are split into chunks, each chunk is fitted in its own process with
   `multiprocessing.Pool`, and slopes and intercepts are averaged (weighted by chunk size). A single fit on all the
   data is run for comparison.
4. **Batch script**: `submit_fit.qsub` (PBS/Torque).
5. **Results table**: points used, slope, intercept and duration, saved in `results/fit_results.md`.

```bash
python3 part2_parallel_fit/fit_parallel.py --data data/catalogue.csv --x-col SFR --y-col L144 --workers 1 2 4 8
qsub part2_parallel_fit/submit_fit.qsub        # on the cluster
```
Use `--log-x` / `--log-y` if your columns are not already logarithmic.

## Results
<!-- Paste your own results after running the code, for example: -->
| Method | Processes | Points used | Slope | Intercept | Fit time (s) |
|---|---:|---:|---:|---:|---:|
| ... | ... | ... | ... | ... | ... |

![Word cloud](results/wordcloud.png)
![Linear fit](results/linear_fit.png)

**Reading the timings:** a straight-line fit is very cheap, so on a small data set the cost of starting processes
can outweigh the gain. Speed-up appears with large catalogues or heavier models.

## Tech stack
Python, Hadoop (HDFS, Streaming), multiprocessing, NumPy, SciPy, pandas, Matplotlib, WordCloud, PBS/Torque

## Author
Ismaël Zang - [LinkedIn](https://www.linkedin.com/in/ismaelzang)
