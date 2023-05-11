# 1. Dataset We use 
## [Dataset link](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=64)
We used the liquor category of the product image dataset created by Lotte Information and Communication and released through AIhub.
In the liquor category of this dataset, 496 alcohols are taken from 3 heights (0 degrees, 30 degrees, 60 degrees) and 24 angles. 
It consists of a total of 71,424 images, including images taken at the same angle by listing several products.

## preprocessing
Since the data is built for use in the store, the product name of the labeling is not simple, so after a brief change, the images with the same simplified product name are placed in the same folder
We built a dataset using [imageFolder](https://pytorch.org/vision/main/generated/torchvision.datasets.ImageFolder.html) of pytorch.