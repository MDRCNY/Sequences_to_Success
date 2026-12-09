# Mapping Student Pathways: Workshop Guide

**WERA preconference workshop · Wednesday, December 9, 2026 · 1:00 to 4:00 p.m.**

Welcome! This page has everything you need to get your laptop ready for the coding part of the workshop. You don't need to type anything: every link and script below can be clicked or copied.

**Working with a partner is encouraged but optional.** Pairing up is a great way to learn, and a pair only needs one working laptop between them. You're also welcome to work on your own.

---

## Step 1: Start the downloads (now, at the start of the workshop)

Start these right away. They will finish in the background during the first two parts of the workshop.

1. **Install R** (version 4.3 or later)
   - Windows: [Download R for Windows](https://cran.r-project.org/bin/windows/base/)
   - Mac: [Download R for macOS](https://cran.r-project.org/bin/macosx/) (choose the Apple silicon version for newer Macs, or Intel for older ones)
2. **Install RStudio Desktop**, after R is installed: [Download RStudio Desktop](https://posit.co/download/rstudio-desktop/)
3. **Download the workshop files:** [Download the workshop files (ZIP)](https://github.com/MDRCNY/Sequences_to_Success/archive/refs/heads/main.zip)

   **Unzip the file before opening anything in it.** On Windows, right-click the ZIP file and choose **Extract All**. On a Mac, double-click it. Save the folder somewhere easy to find, such as your desktop. You'll get a folder called `Sequences_to_Success-main`.

   > ⚠️ Don't open the code by double-clicking into the ZIP file. Windows will let you, but R won't be able to find the data. If you see `.zip` anywhere in the folder path, you haven't unzipped it yet.

> **Already have R and RStudio?** Skip to step 3 of this list, then go straight to Step 2.
>
> **Can't install software on your laptop?** That's fine. Team up with a neighbor whose laptop works.
>
> **Slow Wi-Fi?** Ask a facilitator for a USB drive with the installers and workshop files.

---

## Step 2: Run the setup check (at the first break)

Open RStudio. Copy this script (use the copy button at the top right of the box), paste it into the **Console** (the lower-left pane), and press Enter.

```r
# Packages used in the workshop modules
pkgs <- c("tidyverse", "scales", "knitr", "kableExtra", "TraMineR",
          "cluster", "WeightedCluster", "ggridges", "RColorBrewer")
missing <- pkgs[!pkgs %in% rownames(installed.packages())]
if (length(missing) > 0) install.packages(missing)

# Build and plot a small example sequence object
library(TraMineR)
data(mvad)
test_seq <- seqdef(mvad, 17:86)
seqIplot(test_seq, sortv = "from.start")

message("Setup check passed. You're ready!")
```

The first run can take several minutes while packages install. You're ready when you see a colorful plot and the message **Setup check passed**.

Put a **green** sticky note on your laptop if it worked, or a **red** one if it didn't, and a facilitator will come to you.

---

## Step 3: Open the code (when the coding starts)

1. In RStudio, select **File**, then **Open File**.
2. Go to your `Sequences_to_Success-main` folder, open the `code` folder, and open the module we're working on. We'll go through four, in order:
   - Module 0, building the states: `00_building_your_analysis_file.Rmd`
   - Module 1, exploring the data: `01_data_prep_and_visualization.Rmd`
   - Module 2, building sequences: `02_sequence_analysis.Rmd`
   - Module 3, finding pathways: `03_cluster_analysis.Rmd`
3. Run the code one chunk at a time with the green arrow at the top right of each gray code box, following along with the facilitator on screen.

**If you see an error like "cannot open file" or "does not exist":** check that you unzipped the folder and opened the module from the `code` folder inside it. If you see `.zip` anywhere in the folder path at the top of RStudio's file pane, close the module, unzip the folder, and open it again from there.

---

## Checkpoint files (Module 3, and if you fall behind)

Checkpoint files are saved copies of the analysis at key points, so you can catch up with one line instead of rerunning everything. Two steps in Module 3 take several minutes to run, so **everyone will load checkpoints for those steps**. We'll hand out USB drives at the second break.

1. Copy the four `.rds` files from the USB drive into the `synthetic_data` folder inside your workshop folder, then pass the drive along.
2. Run the module's `load-data` chunk first, so R knows where the data folder is.
3. Paste the line for the step you need **into the module, not the Console**: click at the top of the code chunk for that step, paste the line, select it, and press **Ctrl+Enter** (Cmd+Enter on a Mac). The Console can't find the data folder, so the line won't work there.

```r
seqdata  <- readRDS(file.path(data_dir, "seqdata.rds"))   # the sequence object
dist_om  <- readRDS(file.path(data_dir, "dist_om.rds"))   # the distance matrix
hc       <- readRDS(file.path(data_dir, "hc_ward.rds"))   # the clustering
wc_stats <- readRDS(file.path(data_dir, "wc_stats.rds"))  # cluster quality statistics
```

---

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "Cannot open file" or "does not exist" | Check that you unzipped the folder (no `.zip` in the folder path) and opened the module from the `code` folder (see Step 3). |
| "There is no package called..." | Run the setup check script in Step 2 again. |
| "Could not find function..." | Run the first code chunk of the module (`load-packages`), then try again. |
| "Object not found" | Run the chunks above it in order, or load a checkpoint. |
| A step is taking a very long time | Click the red stop sign in the Console and load the checkpoint instead. |
| Anything else | Put up a red sticky note. If you're working with a partner, keep going on their laptop in the meantime. |

---

## Using your own data (experienced R users)

You're welcome to run each step on your own data while we demonstrate on the practice data. Your file needs one row per person and one column per time period, with each cell holding a state. See `synthetic_data/combined_seq_wide.csv` for the format, and Module 0 (`code/00_building_your_analysis_file.Rmd`) for how to build it from raw records.

- Use only data you're permitted to analyze on your laptop in a public setting. A de-identified extract is best.
- Work locally, and don't upload restricted or identifiable records to any online service.
- If you get stuck, switch to the practice data and keep going.

---

## After the workshop

Work through the modules in order, from Module 0 (building the states) to Module 3 (clustering and pathways). The [main repository page](README.md) describes each module.

Questions? Contact Brit Henderson ([brit.henderson@mdrc.org](mailto:brit.henderson@mdrc.org)) or Kasey Eickmeyer ([kasey.eickmeyer@mdrc.org](mailto:kasey.eickmeyer@mdrc.org)).
