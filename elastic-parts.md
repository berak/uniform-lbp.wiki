some stupid attempt at a deformable, elastic parts model.

instead of using a regular grid for sampling lbp histograms, train some rectangles to find the optimal position, which increases the distance between 'same' distance and 'not-same' distance.

![](https://github.com/berak/uniform-lbp/raw/master/img/gen010.png)

penalize clumping/coagulation using a heatmap

![](https://github.com/berak/uniform-lbp/raw/master/img/heat010.png)