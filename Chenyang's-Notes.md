# This is Chenyang's notes for issue #120.


***

## inference with tutorial image:
![inf_tutor](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/inf_tutorial.png)

## inference with validation image:
![inf_val](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/inf_validation.png)

## inference with test image:
![inf_test](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/inf_test.png)

***

## 2D (xy-axis) version of groundtruth (z 0~249):

### z=10

![z=10](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/groundtruth1.png)

### z=125

![z=125](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/groundtruth2.png)

### z=240

![z=240](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/groundtruth3.png)

## 2D (xy-axis) version of inference results (z 0~249):

### z=10

![z=10](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/sample_result1.png)

### z=125

![z=125](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/sample_result2.png)

### z=240

![z=240](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/sample_result3.png)

## 2D (xy-axis) version of provided results (z 0~249):

### z=10

![z=10](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/default_result1.png)

### z=125

![z=125](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/default_result2.png)

### z=240

![z=240](https://github.com/NeuroDataDesign/brainlit/blob/lcy/docs/notebooks/notes/default_result3.png)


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
