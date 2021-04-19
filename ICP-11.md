#  ICP IS ABOUT CREATING A MODEL USING HYPER PARAMETERS
## Introduction:
### Deep Learning is becoming a very popular subset of machine learning due to its high level of performance across many types of data. A great way to use deep learning to classify images is to build a convolutional neural network (CNN). The Keras library in Python makes it pretty simple to build a CNN.
### Performed the following tasks
### 1)Use the source code for CIFAR10 and run it on a different data set and reported the following:
### a)accuracy of the model
### b)Describe the Data set
### c)Hyperparameters that you have used
### d)Any other observation that you have made
## a)accuracy of the model
<img src="https://user-images.githubusercontent.com/77987081/115298792-88718380-a123-11eb-966a-96a36a933eee.png" alt="alttext" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77987081/115298905-b48d0480-a123-11eb-94e9-988aa51ccde1.png" alt="alttext" width="700" height="350">

The accuracy of the model is comparatively less when we use the cifar10 data set.

# b)Describe the Data set
CIFAR-10 is an established computer-vision dataset used for object recognition. It is a subset of the 80 million tiny images dataset and consists of 60,000 32x32 color images containing one of 10 object classes, with 6000 images per class. It was collected by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton.

The CIFAR-10 dataset consists of 60000 32x32 color images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.

The dataset is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.

The classes are completely mutually exclusive. There is no overlap between automobiles and trucks. "Automobile" includes sedans, SUVs, things of that sort. "Truck" includes only big trucks. Neither includes pickup trucks.

# IMPLEMENTATION
## Importing dataset from keras.io
<img src="https://user-images.githubusercontent.com/77987081/115299429-675d6280-a124-11eb-8aca-862381e4de60.png" alt="alttext" width="700" height="350">

Reduce our input from 3072-> 1024->784 -> 512 -> 256 -> 128 -> 64, encoder path then expand it back up 64 -> 128 -> 256 -> 512 -> 784, decoder path

<img src="https://user-images.githubusercontent.com/77987081/115299884-f5d1e400-a124-11eb-971c-6ee4d788f50e.png" alt="alttext" width="700" height="350">

Changed Parameters according to the model
# Creating Encoder
reducing our input from 3072-> 1024-> 784 -> 512 -> 256 -> 128 -> 64 (encoder path), then expand it back up 64 -> 128 -> 256 -> 512 -> 784(decoder path).

<img src="https://user-images.githubusercontent.com/77987081/115300401-8c9ea080-a125-11eb-8b12-cc5d0ba35722.png" alt="alttext" width="700" height="350">

# ADAM optimizer
<img src="https://user-images.githubusercontent.com/77987081/115310244-1bfe8080-a133-11eb-8cb1-190641f36042.png" alt="alttext" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77987081/115310325-3d5f6c80-a133-11eb-85a5-4997ebe25096.png" alt="alttext" width="700" height="350">


## We’ll be using the simpler Sequential model since our CNN will be a linear stack of layers.
Changed accordingly num_filters = 10 filter_size = 7 pool_size = 5

<img src="https://user-images.githubusercontent.com/77987081/115310410-641da300-a133-11eb-9137-54f24b1cc3a4.png" alt="alttext" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77987081/115301521-ec497b80-a126-11eb-8a13-9e5cae292ecc.png" alt="alttext" width="700" height="350">
<img src="https://user-images.githubusercontent.com/77987081/115301548-f4a1b680-a126-11eb-92f8-9f6d98ae75d0.png" alt="alttext" width="700" height="350">

## Model Predictions:
<img src="https://user-images.githubusercontent.com/77987081/115302305-ea33ec80-a127-11eb-9cdb-e82fa9936da0.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77987081/115302330-f15afa80-a127-11eb-8597-a481ca9c2c54.png" alt="alttext" width="700" height="350">

## Challenges faced:
If we are Predicting 20 Images, Corresponding labels are not matching with the prediction labeling.

## Video Url:

