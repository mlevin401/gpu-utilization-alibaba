# GPU Utilization in an AI Data Center

QST843 Big Data Analytics for Business, Team 2 final project: how generative-AI training, online inference and offline inference use GPUs in Alibaba's GPU cluster trace, and whether better scheduling could delay buying more capacity.

## Team

- Roberto Albornoz (project manager)
- Angela Liou
- Max Levin
- Muhannad Alsahaf
- Shengqi (Charles) Wei

## Project

- **Notebook:** [`QST2-GPU-Utilization-in-an-AI-Data-Center-Final.ipynb`](QST2-GPU-Utilization-in-an-AI-Data-Center-Final.ipynb)
- **Data:** [Alibaba Cluster Trace GPU v2026](https://github.com/alibaba/clusterdata/tree/master/cluster-trace-gpu-v2026), days 0–6 and 178–184 plus the job execution summary (~535M rows, 27 GB). The data itself is not included in this repo.
- **Stack:** PySpark on Google Cloud Dataproc, pandas, scikit-learn.

## Key findings

**Allocated GPUs are lightly used, and online inference least of all.** GPU-hour-weighted SM utilization is 38–42% for training, 29–38% for offline inference and only 10–14% for online inference.

![Chart 1: GPU-hour-weighted SM utilization by workload](images/chart1-utilization-by-workload.png)

**Low utilization follows the workload, not the GPU model.** On every GPU model, 70–95% of online-inference GPU-hours run below 20% utilization.

![Chart 4: share of GPU-hours below 20% utilization by GPU model and workload](images/chart4-low-utilization-heatmap.png)

**Most of the unused-GPU cost is GPUs that pods hold but do not use**, rather than GPUs that are never allocated.

![Chart 13: annual cost of unused GPU capacity by GPU model](images/chart13-unused-gpu-cost.png)

**Consolidation could free 31–58% of the measurable GPUs**, depending on how busy the remaining GPUs are allowed to run at peak, worth roughly $575 million to $1.1 billion a year at rental-equivalent prices.

![Chart 14: GPUs needed after consolidation](images/chart14-consolidation.png)
