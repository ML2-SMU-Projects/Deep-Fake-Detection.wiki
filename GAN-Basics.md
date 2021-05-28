GAN (generative adversarial network) is an architecture with two networks: the generator and the discriminator.
The objective of the generator (G(x)) is to create synthetic data that is good enough to fool the discriminator.
The objective of the discriminator (D(x)) is to distinguish between real and synthetic data.

The networks are trained based on the output of each other, which drives the optimization.

![basic GAN](./img/GAN.svg)