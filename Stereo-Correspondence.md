### Algorithm
* Extract SIFT features
* Extract feature matches
* Estimate Essential matrix (E) given correspondence matches
* Reconstruct Camera matrices 1 and 2 given E (or F equivalently)
* Estimate 3D points by point triangulation
* Estimate Cam3 given 3D points and 2D projections
* Re-estimate Cam3 using RANSAC
### Details
* In/Outliers are measured by reprojection errors.
### Results
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/orig-stereo.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-stereo.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-ransac.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-ransac-m.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-ransac-m-bad.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-ransac-s.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-ransac-s-bad.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-ransac-l.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-ransac-l-bad.png" height="400"></img></p>
<p align="center"><img src="https://github.com/spacehorseL/computer-vision/blob/master/ex9-motion-est/figure/corr-ransac-l-good.png" height="400"></img></p>
