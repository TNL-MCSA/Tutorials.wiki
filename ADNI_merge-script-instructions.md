# Merging ADNI tables with adni_merge

This page shows how to attach ADNI (LONI) tables to your own rows (scans, blood draws, visits...) by date, without writing a new merge script for each project. The merge script and readme (adni_merge.zip) are in <> Code

## Table of contents

1. What adni_merge does
2. Getting started
3. Writing your config  
   3.1 The anchor  
   3.2 Attaching tables  
   3.3 Choosing a rule and a window  
4. Running it and checking the report
5. Asking an LLM to write your config
6. Common problems

## 1. What adni_merge does

For the amygdala tau-PET project, I had to match 2075 tau scans with the nearest visit of 8 LONI tables (GDS, neuropsych battery, NPI, NPI-Q, diagnosis, MMSE, MoCA, CDR). I didn't want to rewrite that script for the next project, so I made it general.

You choose an anchor: the rows your analysis is about. It can be amyloid scans, MRIs, plasma draws, every visit of a cognitive test, or the csv from your own pipeline. For each anchor row, the script finds the matching record in each LONI table you list and adds its columns. You get exactly one row per anchor row, plus a report of everything it did.

It also adds a few things you would otherwise compute yourself: age at the anchor date, sex and education from PTDEMOG, the order of each row within a participant, and a diagnosis (CN/MCI/Dementia) harmonised across ADNI phases.

## 2. Getting started

You need R and the data.table package (already on anton). Put your LONI downloads in one folder and keep the names LONI gives them, e.g. MMSE_27Oct2026.csv. If there are several downloads of the same table, the most recent one is used. Also download DATADIC: the script uses it to describe every column.

The script, the example configs and README_FOR_LLM.md are in adni_merge.zip, in the Code tab of this repository. Download it, or get it from the command line:

```
git clone https://github.com/TNL-MCSA/Tutorials.git
unzip Tutorials/adni_merge.zip -d ~/tools     # creates ~/tools/adni_merge
ls ~/tools/adni_merge/configs                 # example configs to start from
```

In the example configs, `loni_dir` points to a placeholder folder: change it to wherever your LONI downloads are.

## 3. Writing your config

Everything about your project goes in a small R file, the config. You never need to edit adni_merge.R itself. Start from the example closest to your project:

   ```
   cp ~/tools/adni_merge/configs/amyloid_pet.R ~/my_project/my_config.R
   # other examples: mri_own_pipeline.R, plasma.R, longitudinal_cognition.R, tau_amygdala.R
   ```

A config looks like this:
```
CONFIG <- list(
  project  = "my_project",                  # name of the output files
  loni_dir = "/path/to/LONI/downloads",
  out_dir  = "output",

  anchor = list(
    name  = "amy",                          # anchor columns become amy_COLUMN
    table = "UCBERKELEY_AMY_6MM",           # a LONI table...
    # file = "/path/to/my_file.csv",        # ...or your own csv instead of table
    date  = "SCANDATE"
  ),

  sheets = list(
    mmse = list(table = "MMSE",    window_days = 180),
    dx   = list(table = "DXSUM",   window_days = 365, date = "EXAMDATE"),
    apoe = list(table = "APOERES", rule = "once")
  )
)
```

### 3.1 The anchor

The anchor can be a LONI table (`table = "..."`) or any csv (`file = "/path/to/file.csv"`). Tell it which column holds the participant ID (`id`, PTID or RID) and which holds the date (`date`). If you don't, it picks them and writes its choice in the report.

You can keep only some rows with `filter = "TRACER == 'FBP'"`, and only some columns with `columns = c(...)`. If a participant can have several timelines, for example two tracers, use `group_by = "TRACER"` so they are counted separately.

If your own file needs reshaping first (for example one column per tracer instead of one row per scan), you can do it in the config with `prepare`. The tau_amygdala.R example shows how.

### 3.2 Attaching tables

Each entry under `sheets` attaches one table. Its name becomes the prefix of its columns: `mmse = list(table = "MMSE")` gives `mmse_MMSCORE`. You can attach the same table twice under different names, for example once before and once after the scan.

Some options I use often:

- `columns = c("MMSCORE")` keeps only some columns (all are kept by default)
- `date = "EXAMDATE"` chooses the date column when a table has several. For NPI and DXSUM, I use EXAMDATE.
- `optional = TRUE` skips the table instead of stopping if its file is missing
- `missing_codes = NULL` keeps negative values. ADNI codes missing values as -4 and -1, and these become NA by default. That's wrong for z-scores or change scores, where negative values are real.

### 3.3 Choosing a rule and a window

The rule decides which record is picked:

- `nearest` (default): the closest record, before or after
- `before`: the most recent record on or before the anchor date, when you don't want information from the future
- `after`: the first record on or after the anchor date, for follow-up
- `once`: one record per person regardless of date, for APOE and other fixed traits
- `all`: every record within the window, written to a separate file, for slopes or visit counts

`window_days` is the maximum distance allowed (365 by default). Records farther away are not attached, but you still get the distance to the nearest one in `<name>_gap_days`. So you can see what a wider window would add without rerunning. A positive gap means the record is after the anchor date.

## 4. Running it and checking the report
```
Rscript /path/to/adni_merge/adni_merge.R my_config.R
```

It takes seconds to a minute. In your output folder you get the merged table (`my_project_merged_<date>.csv`), a report (`my_project_report.txt`), a dictionary describing every column (`my_project_dictionary.csv`), and a copy of your config. out_dir and loni_dir can be full paths. A relative path like output is relative to the folder you run the command from.

I recommend reading the report before using the table. It says which date column was used for each table, how many duplicate records were dropped, how many anchor rows found a match and how far away the matches are. It also lists any warning (search for WARNING). A low match rate is usually a window that's too narrow, or a table that doesn't cover your participants or years.

## 5. Asking an LLM to write your config

The tool was written so that an LLM can adapt it. Give it:

1. README_FOR_LLM.md and adni_merge.R from adni_merge.zip
2. the example config closest to your project
3. the first line (header) of each csv you want to use, so it uses the real column names

Then ask, for example: "I use the ADNI merging tool described in README_FOR_LLM.md. Write a config where my rows are [anchor and date column], attaching [tables] with [windows, or choose sensible ones and explain why]. Here are the headers: [paste]. Do not invent column names."

Always run what it gives you and read the report: an LLM can easily pick a plausible but wrong date column. If you need your own derived variables, they go in the config (`custom`), not in adni_merge.R. If you think the script itself should change, tell me or run the tests after your change (from inside the adni_merge folder: Rscript tests/run_tests.R).

## 6. Common problems

If it stops with "cannot find ... Available columns", a column name in your config is wrong; the right one is in the printed list. "no file found" means `loni_dir` or the table name is wrong (the table name is the part before _DDMonYYYY.csv). "no date column found" means you need to set `date` for that table.

Matching is by date, not by visit code (VISCODE and VISCODE2 are kept as columns if you need them). Table and column names sometimes change between ADNI releases, so check DATADIC if a config that used to work stops finding a column.

```
Rscript ~/tools/adni_merge/adni_merge.R my_config.R      # run
grep WARNING output/my_project_report.txt                # anything to check
cd ~/tools/adni_merge && Rscript tests/run_tests.R       # after changing adni_merge.R
```