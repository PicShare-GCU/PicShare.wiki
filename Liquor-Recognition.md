# Liquor recognition
## 1. Detection

We used YOLOv5s.
After detecting an object with a Bottle class using Yolo, we performed classification by croping it.
We thought that this would overcome the disadvantage of learning a dataset consisting of only white backgrounds by removing the background as much as possible.

Alternatively, classification is also possible when the user does not detect an object by pressing a button.

# YOLO: Real-Time Object Detection
reference : https://pjreddie.com/darknet/yolo/

You only look once (YOLO) is a state-of-the-art, real-time object detection system. On a Pascal Titan X it processes images at 30 FPS and has a mAP of 57.9% on COCO test-dev

## Comparison to Other Detectors
YOLOv3 is extremely fast and accurate. In mAP measured at .5 IOU YOLOv3 is on par with Focal Loss but about 4x faster. Moreover, you can easily tradeoff between speed and accuracy simply by changing the size of the model, no retraining required!

![](https://pjreddie.com/media/image/map50blue.png)

## How It Works

Prior detection systems repurpose classifiers or localizers to perform detection. They apply the model to an image at multiple locations and scales. High scoring regions of the image are considered detections.

We use a totally different approach. We apply a single neural network to the full image. This network divides the image into regions and predicts bounding boxes and probabilities for each region. These bounding boxes are weigh
Our model has several advantages over classifier-based systems. It looks at the whole image at test time so its predictions are informed by global context in the image. It also makes predictions with a single network evaluation unlike systems like [R-CNN](https://github.com/rbgirshick/rcnn) which require thousands for a single image. This makes it extremely fast, more than 1000x faster than R-CNN and 100x faster than [Fast R-CNN](https://github.com/rbgirshick/fast-rcnn). See our [paper](https://pjreddie.com/media/files/papers/YOLOv3.pdf) for more details on the full system.ted by the predicted probabilities.

## How to load YOLO in Android
We use YOLOv5s download weight file in [here](https://pytorch-mobile-demo-apps.s3.us-east-2.amazonaws.com/yolov5s.torchscript.ptl)

add this lines in gradle 
```java
implementation 'org.pytorch:pytorch_android_lite:1.10.0'
implementation 'org.pytorch:pytorch_android_torchvision_lite:1.10.0'
```
load asset file using litemoduleloader 
```java
mModule = LiteModuleLoader.load(MainActivity.assetFilePath(getApplicationContext(), "yolov5s.torchscript.ptl"));
```
## 2. Classfication
-  [Dataset](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=64):
We used the liquor category of the product image dataset created by Lotte Information and Communication and released through AIhub.
In the liquor category of this dataset, 496 alcohols are taken from 3 heights (0 degrees, 30 degrees, 60 degrees) and 24 angles. 
It consists of a total of 71,424 images, including images taken at the same angle by listing several products.

-  preprocessing :
Since the data is built for use in the store, the product name of the labeling is not simple, so after a brief change, the images with the same simplified product name are placed in the same folder
We built a dataset using [imageFolder](https://pytorch.org/vision/main/generated/torchvision.datasets.ImageFolder.html) of pytorch.
-  test dataset :
In addition, for the test of the model, we built a test data set through crawling through the product name.

-  training :The [efficientnet_b3](https://pytorch.org/vision/main/models/generated/torchvision.models.efficientnet_b3.html) pre-trained model was used by transfer learning.
The feature of the last classifier was changed to fit the dataset and used.
We converted the trained model into TorchScript module so that it can be run on Android pytorch.
[torch.jit.script(model)](https://pytorch.org/docs/stable/generated/torch.jit.script.html)

resnet18 has a parameter of 11.7M
The efficientnet_b3 has a parameter of 12.2M, and the performance of efficientnet_b3 is much better.