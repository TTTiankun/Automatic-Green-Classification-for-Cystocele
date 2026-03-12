# Automatic-Green-Classification-for-Cystocele
An automatic deep learning framework for Green classification of cystocele from dynamic transperineal ultrasound videos, featuring structure-aware ROI localization and attention-based temporal modeling.

This repository contains the official implementation of our project on automatic Green classification for cystocele using dynamic transperineal ultrasound (TPUS) videos. The framework is designed to mimic the clinical workflow by first localizing the anatomically important region of interest (ROI) around the urethrovesical junction (UVJ), and then performing temporal modeling over the Valsalva sequence for case-level classification.

Our method integrates:

a structure-aware ROI localization module for stable UVJ-centered region extraction,

a temporal consistency strategy for robust ROI tracking across frames,

and an attention-based temporal classifier (Green-AttGRU) for dynamic phenotype modeling.

This project aims to provide an interpretable and clinically relevant pipeline for automated Green classification in pelvic floor ultrasound.

Status: The codebase is currently being organized and cleaned up. We are preparing a more complete release with training, inference, evaluation, and documentation. Some modules may be updated further for better readability and reproducibility.
