# This is Chenyang's notes for issue #120.


***

## 2D version of groundtruth:



***

## Data used: [neuroproof_examples](https://github.com/janelia-flyem/neuroproof_examples/tree/master/validation_sample)

### (i) [Training data](https://github.com/janelia-flyem/neuroproof_examples/tree/master/validation_sample): size 520\*520*520 (with groundtruth)

### (ii) [Testing data](https://github.com/janelia-flyem/neuroproof_examples/tree/master/training_sample2): size 250\*250*250
![training2_napari](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/training2_napari.png)

## The settings of Flood-filling Networks:
![setting](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/settings.png)

## The model:
![model](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/model.png)

## The inference result:
![inference](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/inference.png)

### (i) The single segmentation, starting from the specified origin point (zy-axis, yx-axis, xz-axis):
![single_segment](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/single%20segment.png)

### (ii) The segmentation from default function:
![seg_napari](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/seg_napari.png)

### (iii) The segmentation from seg-0_0_0.npz:
![output_napari](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/output_napari.png)
