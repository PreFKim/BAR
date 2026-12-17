# BAR: End-to-End Framework for Human Pose Similarity via Bone-wise Angular Regression [WACV 2027 · Algorithms Track]

[Project page](https://prefkim.github.io/BAR/)

![BAR overview](static/img/overview.jpg)

Pose similarity does not need 3D coordinates. Learn the metric, then compare with one inner product.

## Abstract

Accurately measuring 3D human pose similarity requires capturing the structural relationships among body parts and is essential for downstream applications such as motion retrieval and posture analysis. The prevailing paradigm relies on computationally expensive multi-stage pipelines that first estimate 3D joint coordinates through 3D Human Pose Estimation (3D HPE) and subsequently derive bone-level geometric representations for similarity computation. Alternatively, Metric Learning approaches learn to discern overall pose similarity discretely (Pair/Non-Pair), rendering them unsuitable for detailed analysis.

To address these limitations, we propose a framework that learns a shared embedding space in which the angle between bone-wise embeddings (from image and pose modalities) directly regresses a continuous, bone-wise angular metric function defined for the target task, such as the 3D angle between corresponding bones. To achieve this, we incorporate an Angular Regression Loss for learning precise embeddings and a Bone-wise Attention Pool (BAP) module to more effectively extract bone-wise features from images. By learning the target metric directly in the embedding space, our approach compresses the complex, sequential 3D HPE pipeline into a single embedding pass, and similarity under that metric reduces to an inner product between embeddings.

We further introduce the Mean Angular Similarity Error (MASE), a metric that quantifies how well the predicted continuous similarity matches the target metric function for a pair of poses. Under MASE, our method attains highly competitive similarity accuracy with 3D HPE-based pipelines on Human3.6M at a fraction of their GPU inference cost, and leads among single-frame methods on the challenging MPI-INF-3DHP.

## Citation

```bibtex
@inproceedings{kim2027bar,
  title     = {{BAR}: End-to-End Framework for Human Pose Similarity
               via Bone-wise Angular Regression},
  author    = {Kim, Tae Hoon and Kim, Kyung Heun and Ko, Ju Won},
  booktitle = {Proceedings of the IEEE/CVF Winter Conference on
               Applications of Computer Vision (WACV)},
  year      = {2027}
}
```
