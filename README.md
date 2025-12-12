Image feature extraction is the process of constructing derived values (features) that are intended to be informative and non-redundant. Image features include colors, gray
levels, shapes, textures and, more broadly, any piece of information which is relevant for solving a certain application.
When dealing with image classification, features should be most relevant for discrimination and have low intra-class variability and high between-class variability.

There are two principal aspects of image feature extraction: feature detection and feature description. Numerical feature descriptions are usually “packaged” in the form of a feature vector
(i.e., a 1 × n or n × 1 matrix) and can then be further processed.
The shape of an object is an important and basic visual feature for describing image content. Therefore, the first task of this lab is to learn how to extract different object
shape features, such as area, perimeter, aspect ratio, etc.
This is mainly done by extracting contours from images and then calculating the contour properties. The second task introduces the scale-invariant feature transform (SIFT) algorithm for local feature
detection.
