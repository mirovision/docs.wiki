Here we show info about models and how they work

Tasks:
- Monocular Depth Estimation
- Image Segmentation
- Object Detection

# Monocular Depth Estimation
https://huggingface.co/apple/coreml-depth-anything-small

How can you estimate the distance from an object to the camera it was captured? 
This is the question that the task of depth estimation tries to answer. It replicates the behavior a LiDar has where it creates a depth map by measuring the distance between the sensor and objects nearby with light pulses.
A depth map from an image is a vector where each value is the estimated distance between the camera and the object that is in that pixel from the image.

# Image Segmentation

https://huggingface.co/nvidia/segformer-b5-finetuned-ade-640-640

How can you classify different components in an image?

You could do so with image segmentation, where you have a dictionary of different groups of pixels representing various sections in the image and a vector containing the label referencing that group for each pixel in the picture.

# Object Detection

https://huggingface.co/facebook/detr-resnet-50

How can you identify a distinct semantic category in an image and know its location within it?

Object detection is the task for this question, where in a vector of dictionaries, each dictionary is a different object, and it contains the name of that object and the position of that object in the image bounded by a square.
