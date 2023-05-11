# Liquor recognition
## 1. Detection

We used YOLOv5s.
After detecting an object with a Bottle class using Yolo, we performed classification by croping it.
We thought that this would overcome the disadvantage of learning a dataset consisting of only white backgrounds by removing the background as much as possible.

Alternatively, classification is also possible when the user does not detect an object by pressing a button.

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