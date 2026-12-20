# Deepfake Video Detection Using CNN–LSTM: An Empirical Evaluation

**Muneeb Rashid**, **Muhammad Ishtiaq** · Department of Computer Science, FAST National University of Computer and Emerging Sciences (FAST-NUCES), Islamabad, Pakistan

**Status:** Manuscript (December 2026). Not yet peer reviewed. It builds on the first author's MS thesis, *Deepfake Video Detection Using Neural Network* (FAST-NUCES, 2023), supervised by the second author. The audit, experiments and analysis were carried out in 2026; no thesis text, figure or result is reused.

📄 **[Read the paper (PDF)](Rashid_Ishtiaq_2026_Deepfake_CNN_LSTM_Evaluation.pdf)**

## Abstract

Detectors that combine a convolutional neural network (CNN) with a long short-term memory (LSTM) network are widely used to detect deepfake videos and are credited with learning temporal inconsistencies between frames. We examine this claim for a widely reused public ResNeXt50–LSTM implementation; we do not propose a new detector. An implementation audit with executable tests shows that its LSTM runs across the videos of a mini-batch instead of across the frames of each video, and that a video scored alone is classified from its last frame. We then trained five classification heads, including the faulty head, a corrected LSTM and an order-invariant head of equal size, on identical frozen features of FaceForensics++ videos, with three seeds and a protocol fixed before testing. The fault is confirmed, but the performance comparison is inconclusive: the corrected LSTM was shown neither to outperform nor to be equivalent to the order-invariant head, although an advantage larger than 0.081 AUC was excluded, and it was not shown to depend on frame order or to differ from the faulty head. Performance dropped for all heads on Celeb-DF v2. Temporal claims for such detectors require a verified implementation; correcting this one did not demonstrate a statistically reliable improvement in detection.

**Keywords:** deepfake video detection, CNN–LSTM, temporal modelling, implementation audit, FaceForensics++, Celeb-DF.

## Citation

Rashid, M., & Ishtiaq, M. (2026). *Deepfake Video Detection Using CNN–LSTM: An Empirical Evaluation.* Manuscript.
