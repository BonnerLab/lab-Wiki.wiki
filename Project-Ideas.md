***
# Are mid-level features encoded by visual cortex tuned to semantic dimensions, or to strictly visual properties (e.g. image statistics)

## Overview
What is the relationship between mid-level feature representations and higher-level semantic properties? The logic for this idea is something like this:
- Think of some computational model (e.g. layer of a CNN) as a dictionary of mid-level visual features. We could actually use variety of different computational models for this, not just ImageNet-trained CNNs.
- We can train an encoding model to predict neural data from these mid-level features.
- The encoding model identifies a subset of these features (or more accurately, a subspace of latent dimensions).
The question then is whether the encoding-model subspace has higher correspondence to semantic dimensions than other subspaces that were not identified using fMRI data from visual cortex.

## Ideas for baseline mid-level visual feature substances not explicitly tuned to semantic dimensions

### Random projection of original mid-level features
Instead of projecting some computational model's mid-level visual features to voxel space, we can try random projections to a space of the same size. If the fMRI space really is a set of mid-level visual features tuned to semantic dimensions, then projecting a set mid-level features to voxel space should yield higher correspondence to semantic dimensions that what is obtained by random projections of those same mid-level features.

### Auto-encoder using mid-level features
An auto-encoder (or variational auto-encoder, for having more smooth feature-like dimensions) has latent dimensions that presumably encode the most important features for preserving image-pixel statistics of the dataset it was trained on, since this is what would give it the best performance in reconstructing the original images. Therefore, we could try something like this:
1. Build a VAE with an encoder whose weights are fixed. This is the same encoder that provided the regressors for the fMRI data. Let's call this layer X.
2. Add a fully connected linear layer that maps from  layer X to a low-dimensional encoding layer Z (same size as the effective dimensionality of the fMRI data). We wouldn't want any nonlinearities here, to make it comparable to the fMRI encoder.
3. Add a decoder to reconstruct images.
4. Train the VAE to learn the weights from layer X to layer Z.
5. The objective function is to minimize reconstruction error.
***