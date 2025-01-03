# Bilateral Filter

# Depth Attenuation

The depth attenuation augmentation proposed by [Østvik et al. (2021)](https://ieeexplore.ieee.org/abstract/document/9335592) is designed to mimic the loss of energy of the ultrasound wave energy as it moves through the body, which results in a gradual drop in intensity with distance from the probe. In [Østvik et al. (2021)](https://ieeexplore.ieee.org/abstract/document/9335592), this is implemented as applying a "varying degree of intensity attenuation along the radial direction". Guided by the visualizations of the attenuation maps in their paper, and knowing that the intensity of the wave should decrease exponentially with distance, we implement the augmentation as follows. 

Assuming the ultrasound fan is oriented such that the probe is positioned at the middle-top of the image, our method creates an attenuation map, which is used to scale the intensity of each pixel. This is illustrated below.

[[https://github.com/adamtupper/usaugment/blob/main/figures/depth_attenuation.png|alt=An example of the depth attenuation augmentation.]]

The resulting output image, $I_o$ is calculated as

$$
I_o(x, y) = A(x, y) * I_s(x, y)
$$

The attenuation map $A$ is calculated as

$$
A(x, y) = (1 - \lambda)e^{-\mu d} + \lambda
$$

where $\lambda$ is the maximum attenuation, $\mu$ is the attenuation rate or absorption coefficient, and $d = \sqrt{(x - 0.5)^2 + y^2}$.

$\lambda$ and $\mu$ are configurable parameters. By default, $\mu$ is sampled uniformly from the range $[0, 3)$ and $\lambda$ is set to 0. The attenuation rates for different absorption coefficients are shown below.

[[https://github.com/adamtupper/usaugment/blob/main/figures/depth_attenuation_exponential_decay.svg|alt=Exponential decay rates for different absorption coefficients.]]

# Gaussian Shadow

# Haze Artifact