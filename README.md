# GPU Utilization in an AI Data Center

QST843 Team 2 final project: how generative-AI training, online inference and offline inference use GPUs in Alibaba's GPU cluster trace, and whether better scheduling could delay buying more capacity.

- **Notebook:** [`QST2-GPU-Utilization-in-an-AI-Data-Center-Final.ipynb`](QST2-GPU-Utilization-in-an-AI-Data-Center-Final.ipynb)
- **Data:** [Alibaba Cluster Trace GPU v2026](https://github.com/alibaba/clusterdata/tree/master/cluster-trace-gpu-v2026), days 0–6 and 178–184 plus the job execution summary (~535M rows, 27 GB). The data itself is not included in this repo.
- **Stack:** PySpark on Google Cloud Dataproc, pandas, scikit-learn.
