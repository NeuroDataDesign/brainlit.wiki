# Running Algorithms

## 10/07/2020 - Plotting Segmentation Labels with Napari:

Otsu Segmentation:

[![otsu-labels-napari3.png](https://i.postimg.cc/tgGKg6G7/otsu-labels-napari3.png)](https://postimg.cc/JsK66GnW)

- The following line transforms the label outputs into a format that can be plotted using napari: 

- `labels_plot = np.transpose(np.nonzero(labels))`

## 10/01/2020 - Plotting Segmentation Labels in matplotlib3D:

[![labels-matplotlib-plots.png](https://i.postimg.cc/tTjp8f4S/labels-matplotlib-plots.png)](https://postimg.cc/d74by5dr)

We can roughly see how each of the segmentations look, but it's difficult to assess the performance without the original image as a reference.

## 9/28/2020
