Welcome to the fastai wiki!

I would like to share my notes or hight light about what did I learned from Fastai Course 2020. Thank you for Jeremy Howard and his team.

# Lesson One
about one hour and 20 minutes
Aug 22, 2020 

Highlights:
1. Universal Approximation Principle and background of ML
2. The chart[GV] explaining machine learning and deep learning
3. Key terminology explanation
4. Limitation of machine learning -- it is very helpful to think through this as we decide our ML projects.
5. What six lines of codes in fastai in vision -- practice.

# 1st Meetup

6-8 pm, GMT+8, Sep 3rd, 2020

What are the differences between the biases of human learning and the overfittings of machine learning?

I think they are very similar, if not the same. Biases can be some kinds of overfitting in human mind, based on the pre-trained models or inherited models in the brains. The models are coming with the default world views and presuppositions, which would probably allow the feedback mechanism to modify the model in the brain cells. I assume that no one has all the data in the universe and the power to test/analyze all the data. Thus, I think we can assume overfitting and different degree of biases in the human mind is inevitable. In such a case, what is the implication of how should we learn and perceive others and the world? 
 
The outcome of the fastAI(September 5th 2020)

#caption Results from the following code of FATAI:


```# CLICK ME
from fastai.vision.all import *
path = untar_data(URLs.PETS)/'images'

def is_cat(x): return x[0].isupper()
dls = ImageDataLoaders.from_name_func(
    path, get_image_files(path), valid_pct=0.2, seed=42,
    label_func=is_cat, item_tfms=Resize(224))

learn = cnn_learner(dls, resnet34, metrics=error_rate)
learn.fine_tune(1)
```
## Comapring loss and Error with resnet34,50 and 101:

```
epoch	train_loss	valid_loss	error_rate	time
with resnet34
0	0.174371	0.021575	0.005413	00:47
0	0.060978	0.011289	0.006766	00:52
With resnet50
0	0.094480	0.017229	0.004736	00:56
0	0.051758	0.015762	0.004060	01:13
with resnet101
0	0.084284	0.012888	0.003383	01:25
0	0.052609	0.013262	0.002706	02:00


```
### Is the more layer of the same model the better performance? 
Not always as 
Answered from Quora:

https://www.quora.com/Does-adding-more-layers-always-result-in-more-accuracy-in-convolutional-neural-networks#:~:text=Not%20necessarily.,accuracy%20on%20the%20test%20data.&text=Hence%2C%20increasing%20depth%20need%20not%20be%20your,to%20option%20for%20increasing%20accuracy. 

### What strategy to choose a model with different layers? 
There used to be a formula to calculate, recently tend to have the opinion of trial and error.
https://www.researchgate.net/post/How_to_decide_the_number_of_hidden_layers_and_nodes_in_a_hidden_layer

### Then how often more layers mean longer training time?
I guess so. 