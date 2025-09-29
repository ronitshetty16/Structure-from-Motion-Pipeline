Underwater Image Mosaicing with Factor Graph Optimization
Overview
This project implements an underwater image mosaicing pipeline that combines SIFT feature detection, RANSAC-based homography estimation with Levenberg-Marquardt refinement, and GTSAM factor graph optimization for robust pose estimation. The implementation follows the methodology described in Pizarro & Singh (2003).
Features:-

CLAHE Normalization: Adaptive histogram equalization to enhance underwater image contrast
SIFT Feature Detection: Dense keypoint extraction with optimized parameters (20,000 features, σ=1.3)
FLANN Matching: Efficient k-NN matching with Lowe's ratio test (threshold=0.79) for robust correspondences
RANSAC + LM Refinement: Initial homography estimation followed by Levenberg-Marquardt optimization on inlier sets
Factor Graph Optimization: GTSAM-based pose graph optimization with adaptive covariance weighting
Loop Closure Detection: Automatic detection of non-sequential image overlaps
Progressive Mosaicing: Step-by-step visualization of mosaic construction


Datasets
The project processes two underwater image datasets:

6 images: Small dataset for testing and validation
29 images: Large-scale dataset organized in four columns for extensive mosaicing
