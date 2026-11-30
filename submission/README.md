# Final submission package

| Item | File |
|---|---|
| 1. Original research paper | `1_Original_Paper_Fan_Liang_ICPP2024.pdf` (local copy only, not in Git; see below) |
| 2. Final project report | `2_Project_Report.docx` |
| 3. Code demonstration video | `3_Code_Demo_Vishwa_64k_run.mp4` |

**Paper:** D. Fan and B. Liang, "Online Non-preemptive Multi-Resource Scheduling for Weighted Completion Time on
Multiple Machines," ICPP '24. [doi:10.1145/3673038.3673149](https://doi.org/10.1145/3673038.3673149) ·
[authors' PDF](https://www.comm.utoronto.ca/~liang/publications/ICPP2024_FL.pdf). Its copyright notice allows
personal and classroom copies, so the PDF is not committed to this public repository. Add it to the folder before
uploading the submission.

**Before submitting:** fill in the highlighted TTU email and R# blanks in the report. Do that in the copy you upload;
do not commit student ID numbers to this public repository.

## What the video shows (5 min 22 s, no narration)

1. Checksum of the Azure trace.
2. The 64,000-job, 20-machine run started with the same settings as the recorded run, writing to a new folder. It is
   **stopped after 90 seconds**; the complete run took 8 h 07 m.
3. The timing log and results of that completed run (`evidence/members/member1/`).
4. A smaller Figure 3 run (1,000 / 2,000 / 4,000 jobs, 2 samples), plotted with `scripts/plot_reduced_figures.py`.

The video was recorded on 2026-11-29 on an Apple M5 Mac with 16 GB. The recorded 8-hour run was made earlier on an
8 GB M2 MacBook Air. A small script typed out each command and ran it in Terminal.

Commands shown, from the repository root with `.venv` activated and `OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1`:

```sh
md5 -q experiments/data/packing_trace_zone_a_v1.sqlite
python scripts/azure_pilot.py --experiment jobs --factors 64 --machines 20 --resources 4 --runs 1 --max-jobs 64000 --max-rss-mb 3000 --output-dir results/member1-video/paper-64k
cat evidence/members/member1/logs/paper-64k.timing.txt
cat evidence/members/member1/README.md
python scripts/azure_pilot.py --experiment jobs --factors 4096 2048 1024 --runs 2 --output-dir results/member1-video/fig3-jobs
python scripts/plot_reduced_figures.py results/member1-video
open -a Preview results/member1-video/figures/fig3-jobs/3_scheduler_benchmark_jobs.png
```

The report's paper figures are reproduced from the paper above for comparison.
