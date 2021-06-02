## Open Datasets

* [Deepfakes: Medical Image Tamper Detection Data Set](https://archive.ics.uci.edu/ml/datasets/Deepfakes%3A+Medical+Image+Tamper+Detection): Attackers have the ability to intercept and add/remove medical evidence in medical imagery with high realism using deep learning.
* [Deepfake Detection Challenge](https://www.kaggle.com/c/deepfake-detection-challenge/overview): A kaggle challenge on detection of deepfake manipulation of video or audio. Very large dataset ~400 GB.
* [Deepfake Detection Challenge Dataset](https://ai.facebook.com/datasets/dfdc/?fbclid=IwAR1FTQsrXt6X9AuxrA2vdDBuNgr27kQZqLALTfwtQEqUGI50l_JJsQmsSA8): Small dataset of 5K videos, Large dataset of 100,000 videos.
  * > "We partnered with other industry leaders and academic experts in September 2019 to create the Deepfake Detection Challenge (DFDC) in order to accelerate development of new ways to detect deepfake videos. In doing so, we created and shared a unique new dataset for the challenge consisting of more than 100,000 videos. The DFDC has enabled experts from around the world to come together, benchmark their deepfake detection models, try new approaches, and learn from each others’ work."

## Methods/Algorithms

* [Deep Learning for Deepfakes Creation and Detection: A Survey](https://arxiv.org/pdf/1909.11573.pdf): Good starting point for viewing the landscape. Contains a nice set of notable deepfake tools.
  * > "By reviewing the background of deepfakes and state-of-the-art deepfake detection methods, this study provides a comprehensive overview of deepfake techniques and facilitates the development of new and more robust methods to deal with the increasingly challenging deepfakes"
  * July, 2020
* DCGANS (Deep Convolutional GANS) 
  * A kind of GAN with convolutions.
  * LeakyRelu and TanH are recommended.
* WGANS (Wasserstein GANs)
  * These use Wasserstein Distance which allows for a smoother gradient. 
  * When using Wasserstein GANS the discriminator is called the critic 
* SAGANS (Self-Attention GANs)
  * These include a “attention mechanism” which allows for global information to be used locally.
* CGAN (Conditional GANS)
  * Allows for the class or other attributes to be specified to the generator
  * [Tutorial](https://machinelearningmastery.com/how-to-develop-a-conditional-generative-adversarial-network-from-scratch/)
* cDCGAN (conditional deep convolutional GAN)
  * These have both convolutions and the ability for class or other attributes to be specified to the generator. 






## Open Code

* [Keras-GAN](https://github.com/eriklindernoren/Keras-GAN): Collection of Keras implementations of Generative Adversarial Networks (GANs) suggested in research papers.
* [PyTorch-GAN](https://github.com/eriklindernoren/PyTorch-GAN): Collection of PyTorch implementations of Generative Adversarial Network varieties presented in research papers.
* [TF-Tutorial: Deep Convolutional Generative Adversarial Network](https://www.tensorflow.org/tutorials/generative/dcgan): This tutorial demonstrates how to generate images of handwritten digits using a Deep Convolutional Generative Adversarial Network (DCGAN). The code is written using the Keras Sequential API with a tf.GradientTape training loop.

## Blogs

* [Detect DeepFakes: How to counteract misinformation created by AI](https://www.media.mit.edu/projects/detect-fakes/overview/)
  * Suggests some particular features for detecting deepfakes of facial images.
* [Using AI to Detect Seemingly Perfect Deep-Fake Videos](https://hai.stanford.edu/blog/using-ai-detect-seemingly-perfect-deep-fake-videos):
  * Suggests looking for inconsistencies between mouth formations and the phonetic sounds.
  * 8/13/2020
* [The Subtle Effects of Blood Circulation Can Be Used to Detect Deep Fakes](https://spectrum.ieee.org/tech-talk/computing/software/blook-circulation-can-be-used-to-detect-deep-fakes)
  * Suggests that deepfakes do not reproduce the blood circulation effects with high fidelity.
  * Sept., 2020
* [Facebook contest reveals deepfake detection is still an ‘unsolved problem’](https://www.theverge.com/21289164/facebook-deepfake-detection-challenge-unsolved-problem-ai)
  * Accuracy rates on unseen data ~ 68%
  * Related: [from FaceBook] [Deepfake Detection Challenge Results: An open initiative to advance AI](https://ai.facebook.com/blog/deepfake-detection-challenge-results-an-open-initiative-to-advance-ai)

## Papers

* [Deepfake detection paper: Facebook/Deep AI](https://arxiv.org/pdf/1910.08854v1.pdf)