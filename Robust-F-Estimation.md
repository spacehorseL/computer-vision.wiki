F is estimated using RANSAC algorithm. 
### Algorithm
* Extract SIFT feature 
* Extract feature matches
* Compute best F estimate using RANSAC
* Filter inlier matches
* Re-estimate F using inlier matches
### Measurements
* In/Outliers are measured by **Sampson Distances**. 
* F is measured by **Cosine Similarity**.
### Results
* Cosine Sim before refinement: -0.92655
* Cosine Sim after refinement: 0.96645
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex8-est-fund/figure/corr-none.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex8-est-fund/figure/corr-robust-f.png" height="400"></img></p>