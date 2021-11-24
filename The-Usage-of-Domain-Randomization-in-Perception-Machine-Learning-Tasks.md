_[Link](https://docs.google.com/document/d/1jVXxrNgtOosZw_vAORzomSnmy45G3qK_mmk2B4oJtPg/edit?usp=sharing) to original document_

		Mark Cruz, Sapan Patel, Jibran Absarulislam
		CS301-101
		Professor Pantelis Monogioudis
		November 28, 2021

# The Usage of Domain Randomization in Perception Machine Learning Tasks
---

A world with infinite resources will still be limited by time. This is the main issue when it comes to machine learning: the ideal neural network would be formed by rich, real-world examples. The disparity (known as reality gap) between these real-world examples and the simulated environments can vary completely or even down to the finest detail. Therefore, the apparent inability for simulations to correctly represent the real-world requires a workaround. Domain randomization is the practice of training machine learning models with simulated images. These images are representative of real-world samples, so the model is expected to have an application that is effective toward these samples. 

Domain randomization is effective in developing a model that can distinguish entities from its environment. Image classification, and object localization combine to form object detection. (Understanding Object Localization with Deep Learning) Image classification refers to the process where a model is able to return a classification from an image input (i.e. an image of a cat returns the classification “cat”). Object localization takes an ambiguous step forward and is able to recognize a pattern in an image, and create a bounding box around such a pattern (i.e. an image of a bird returns the bounding box of what the model considers significant based on training data). Object detection combines the two; it localizes the subject as well as classifies it (i.e. an image of a cat and a dog returns  bounding boxes of what the model used to recognize each animal, as well as accompanying classification).

Segmentation is a step even further after object detection. While object detection can identify an entity from a sample (say, an image), segmentation refers to the practice of a model distinguishing a class from its background, detailing its outline and classification. In the below image, there is a progressive specificity when traversing from classification, to object detection, and finally to image classification. (Introduction to Image Segmentation for Machine Learning and AI)

![Classification shows that two birds are identified by the model
Object detection places boxes around what it identifies as birds
Image segmentation draws outlines the birds' shapes, a branch, and the background](https://i.imgur.com/miZN1LN.jpg)

		Figure 1. Growing precision of different ML models

Tasks like answering if an image contains a cat, or drawing lines around birds are easy for humans to learn and understand, but a machine must learn given examples. For example, consider a model that must identify if a color is a strict red or a strict blue, that is, the shades do not vary, with the constraint that the machine is assessing the image without RGB capabilities. Now, expand the model to identify shades, then hues with the intent of applying the model to some real-world device. 

<img src="https://i.imgur.com/dJrUNmG.jpg" width="200px"></img>

	Figure 2. Red vs. Blue and everything in between

While this example may seem trivial, the idea is that feeding the data manually is extensive and tedious. The following study details a scenario where a model must localize a targeted object from a group of distractors. Notice the variability that arises; no amount of time can be allocated for someone to create training data. Therefore, these environments must be simulated.

The following example of domain randomization and its usage in transferring simulations to the real word is a paper submitted to the 2017 IEEE/RSJ International Conference on Intelligent Robots and Systems. In their paper, they train a model by randomizing its simulations, exposing it “to a wide range of environments at training time” in an attempt to see if the model can generalize to the real world. (Tobin et al.)
The image to the below shows nine examples from the simulations and one real-world image.

<img src="https://i.imgur.com/00O2iIG.jpg" width="450px"></img>

	Figure 3. Simulated vs. real-world data

It is important to note a couple of things from the training data. At first glance, one will notice that in each image, the quantity, form, positions, and textures of the objects are varied. Diving deeper into the nuances, one will also notice that the differences in the tables, floor, walls, lighting, camera (position, angle, field of view), and noise are randomized. In performing their training, they were able to transfer the pipeline and found success in object detection and ignoring unseen distractors. 

Practicing domain randomization drastically decreases the turnaround time in the training of object detection and segmentation models. By invoking variability in the training data in a relatively infinite number of ways, a model can use the network constructed by this data in a real-world context. Domain randomization’s benefits do not stop in physics simulations; its capability in bridging the reality gap and its usage in constructing models can arguably contribute an edge of complexity that robotics will require when tackling precise tasks.   

### Appendix
---
#### Domain Randomization of Human Facial Features

There exists a website that gives users an image of a person that does not exist. [This link](https://thispersondoesnotexist.com/) brings users to a machine-generated image of a human. One difference between this method of generation and true domain randomization is the true domain randomization is like changing slider; attributes can be modified marginally. This generational model only creates a complete, random image. 

This model can be used as a pipeline to a model that needs to analyze something about a human face. The advantages with using the successfully generated images are that a ‘legal layer’ can be avoided since the people do not exist. We assume that the training data the model was trained on consists of consenting individuals, therefore a neural network of their features would not necessarily be expected to be able to generate someone with other features representative of someone non-consenting. Therefore, by creating and randomizing faces, a model can be trained at a low-cost with the generation model, as the faces of real people do not need to be captured.

### Works Cited
---
Borad, Anand. “Understanding Object Localization with Deep Learning.” EInfoChips, 20 Apr. 2021, https://www.einfochips.com/blog/understanding-object-localization-with-deep-learning/.<br>
“Introduction to Image Segmentation for Machine Learning and AI.” LabelBox, https://labelbox.com/image-segmentation-overview. Accessed 22 Nov. 2021.<br>
Tobin, Josh, et al. Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World. Mar. 2017. arxiv.org, https://arxiv.org/abs/1703.06907v1.<br>



