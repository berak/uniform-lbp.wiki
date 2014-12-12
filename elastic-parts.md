some stupid attempt at a deformable, elastic parts model.

instead of using a regular grid for sampling lbp histograms, train some rectangles to find the optimal position, which increases the distance between 'same' distance and 'not-same' distance.


penalize clumping/coagulation using a heatmap