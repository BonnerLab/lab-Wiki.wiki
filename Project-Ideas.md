***
# Are mid-level features encoded by visual cortex tuned to semantic dimensions, or to strictly visual properties (e.g. image statistics)
Idea credit: Mick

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
# GQN as a model of human scene representation and it's dynamics
Idea credit: Eric

## Overview
Generative-Query-Networks (GQNs) are trained to predict future observations about an environment given past observations. This is an unsupervised training objective that can yield a schematic representation of environments, and therefore might have relevance for how the human brain represents scenes. If we compared the model to human fMRI data, here are the main findings we might expect to see based on properties of the GQN and its training objective, if it is indeed a good model of human scene ROIs:
1. Human scene representations become gradually more stable during exploration
2. When stable, human scene representations are independent of viewpoint
3. Human scene representations contain similar information to GQN representations
4. The dynamics of human scene representations during exploration through multiple environments mirror the dynamics of a GQN that resets at a bayesian surprise threshold
5. The dynamics should serve as a plausible mechanism for write-to-memory signals and boundary event encoding
6. Units in the representation network and final representation may have analogs in the human brain (e.g. place cells, grid cells, head direction cells, boundary cells, object cells)

## Current status
- A GQN model has successfully been trained on a simple dataset of Blender rooms with varying floor plans and surface colors. Reach out to Eric Elmoznino for more details and to obtain the model
- A more biologically-plausible model of human scene representation which uses a sequence of vestibular input as opposed to ground truth location/head-direction inputs has been explored with (Visuo-Vestibular GQN), but has yet to be successfully trained. More investigation is needed to get this model to work. Contact Eric Elmoznino to get his training code for this model if you want to try and get it to work.
- A Unity game that allows players to navigate in the same types of environments the GQN was trained on and outputs their exploration paths has been built, and could be used in an fMRI experiment with minimal additions. Contact Eric Elmoznino to get the code for this game, as well as an explanation of what's left to be done.
***
# Saccade version of VVGQN (or just GQN)
Idea credit: Eric

## Overview
Input is 
- A sequence of fovealy-dilated images (higher resolution where fovea is, with resolution dropping off as distance from the fovea increases)
- A sequence of heat maps over the field of view specifying where foveal attention is currently directed

Output is
- A vector/tensor that represents the current content of the image (mainly coarse features, such as textures/object identities and their locations)

Trained by
- Minimizing prediction loss over future saccades given the model output

To be able to solve this task, the model would need to represent features and their locations across the image. The more precisely it can do this, the more precisely it represents the visual scene. Chances are that for a large field of view and a small fovea, what ends up being optimal to represent is a map of feature statistics and object identities such that things in the periphery are approximated. This can potentially be a good representation of texture and layout/scene statistics.

We might also be able to modulate how much it learns abstract features such as texture vs. precise detail by varying the objective function. The objective function can, for instance, minimize the full reconstruction loss (optimized for detail). Alternatively, it can minimize some higher-level feature loss such as reconstruction of a layer from a pre-trained neural network, or it can minimize some feature statistics prediction error (optimized for abstraction).

## Experiments
Does it exhibit typical behavioural and neural data associated with human peripheral/focal vision? For instance, does it’s representation have visual crowding in the periphery, where local regions are primarily represented as textures or abstract concepts (e.g. buildings, without specifying details about those buildings).

## Datasets
Cityscapes might be a great dataset for this.
The images are high resolution, so we could fovealy dilate them.
The object content and textures are complex, but very limited. Streets, buildings, people, skies, etc.
There is a clear spatial pattern where streets are in the centre, buildings are on the sides, and the sky is on top. This could make it easier for the model to learn priors about what kind of content is likely to be at different spatial locations, and these priors could interact with the likelihood in interesting ways that mirror human behaviour. For instance, if we put a giraffe in the periphery, both the model and people might fail to represent it, or might represent it as something more consistent with their priors (e.g. a street light).
***
# VAE trained to selectively reconstruct only specific properties
***
# Collecting behavioural pathfinding data
Idea credit: Eric

## Overview
How do we map the hard and soft boundaries of the environment, and then how do we subsequently use this environment map to find good paths towards our goals? Extension of Emalie’s MTurk experiment where subjects are being asked to give a binary answer about which terrain is easier to walk across. We can create game environments in Unity that vary across features we think are important for navigability. Add different terrain heights, difficult terrain regions, easy terrain regions, areas with lakes or rocks, etc. We then tell people to navigate to a goal in the distance and the game records the path that they took. It’s similar to Mick’s path annotations heatmap, but we can actually put people in larger environments where they have first-person perspective and can also discover new obstacles during navigation (e.g. when they get past a large occluder). We can deploy this on MTurk through an external link, and Unity games are very easy to deploy to web. We can eventually make models that try to capture the heuristic pathfinding algorithms people use and how they represent the environment with respect to navigability.

## Action items
- Decide which aspects of navigation we want to explore (e.g. materials, terrain roughness, etc.).
- Make the Unity environments by hand, or make algorithms to automatically generate Unity environments according to certain statistics like average terrain roughness.
- Code other parts of the Unity game, like how the person can navigate and how their paths are stored.
- Deploy an MTurk experiment.
- Write algorithms or train models to try and capture how people navigate.
***