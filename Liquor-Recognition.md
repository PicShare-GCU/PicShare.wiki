# Liquor recognition
## 1. Detection

We used YOLOv5s.
After detecting an object with a Bottle class using Yolo, we performed classification by croping it.
We thought that this would overcome the disadvantage of learning a dataset consisting of only white backgrounds by removing the background as much as possible.

Alternatively, classification is also possible when the user does not detect an object by pressing a button.

# YOLO: Real-Time Object Detection
reference : https://blog.roboflow.com/yolov5-improvements-and-evaluation/

What is YOLOv5?
YOLOv5 is a model in the You Only Look Once (YOLO) family of computer vision models. YOLOv5 is commonly used for detecting objects. YOLOv5 comes in four main versions: small (s), medium (m), large (l), and extra large (x), each offering progressively higher accuracy rates. Each variant also takes a different amount of time to train.


## Comparison to Other Detectors
![](https://blog.roboflow.com/content/images/size/w1000/2020/06/image-72.png)
In the chart above, you can see that all variants of YOLOv5 train faster than EfficientDet. The most accurate YOLOv5 model, YOLOv5x, can process images multiple times faster with a similar degree of accuracy than the EfficientDet D4 model. This data is discussed in more depth later in the post.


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
```
torch.jit.script(model)
```
[torch.jit.script(model)](https://pytorch.org/docs/stable/generated/torch.jit.script.html)

resnet18 has a parameter of 11.7M
The efficientnet_b3 has a parameter of 12.2M, and the performance of efficientnet_b3 is much better.