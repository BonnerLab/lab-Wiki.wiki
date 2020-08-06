**
# Combining ideas from topographic wiring cost minimization and recurrent connections in ANN to see how representations are effected
Idea credit: Eric

The paper "Topographic deep artificial neural networks reproduce the hallmarks of the primate inferior temporal cortex face processing networks" explored the idea of giving fully-connected layers in ANNs a spatial topography and adding an additional training objective to minimize wiring cost. However, we were dissapointed with their loss function, which just discouraged the correlation of neurons as a function of increasing spatial distance, since this was guaranteed to yield clusters of similarly-tuned neurons. Furthermore, it was not clear that the learned representations were more similar to visual cortex than those of an non-topographic ANN, or that there were other computational advantages.

Relatedly, a proposed result of minimizing wiring cost is that topograhic category-selective regions will emerge as a result of lateral connections between neurons that respond to related features. However, the above paper has no lateral connections. The paper "Recurrence is required to capture the representational dynamics of the human visual system" added recurrent and lateral connections to AlexNet and found that it was a better model of visual cortex. It would be interesting to give the fully-connected layers in this network a topography and train with an additional objective to minimize wiring cost accross the network. What we might see is that the lateral connections end up primarily being between nearby neurons, from which topographic organization of feature selectivity would naturally fall out (if neurons in a layer are laterally connected to close by neurons, then they become more correlated). We might also see that feedforward bottom-up and feedback top-down connections have the same distribution of short- and long-range connections as we see in the brain if we specify the actual biological pairwise distances between neurons of different layers (i.e. we might get similar conenctivity patterns to what we actually observe between brain regions).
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
# Probing for scene information by stripping away features
Idea credit: Eric

## Overview
To rigorously test what information is encoded in a brain region, we can design models that take in the whole image as input but enforce that they only encode certain aspects of it. This is a novel approach where we don’t just take deep learning models pre-trained on unrelated tasks such as classification, but rather train the models to encode only specific pieces of information in a theoretically driven way. The goal is to design the training task, dataset, and architecture such that the model representation should contain the same information that a theory predicts is relevant to a brain function/region.

For instance, to test what information is encoded in the OPA, we can train an variational auto-encoder (VAE) that takes an input image and then generates certain properties. Here are a few examples:
- The entire image (all information)
- The image with a specific constant texture for all surfaces (no texture information or privileged surface identity information such as floor vs. wall)
- The image with specific textures depending on the surface identity (no texture, but privileged surface identity such as floor vs. wall)
- The image without the objects
- The image with a constant lighting source
- A summary texture representation (no scene structure)

## Framework for testing theories about representations
This method allows us to test specific theories about brain regions. If we think that the OPA represents scene structure, then we should see that the texture-invariant model explains just as much variance in fMRI as the texture-dependent model.

Rough theories can be formed through fMRI experiments (e.g. OPA represents scene structure), but it is difficult to figure out the nuance just through fMRI data. For instance, how are the representations computed, or what specific features are necessary to compute it (e.g. maybe texture is actually used to represent scene structure in some way). Using a model where we have fine-grained control over the information in the representation, we can find the minimal information necessary to explain fMRI data and then probe the model further to understand the nature of these representations.

## Ensuring model representations do not contain information about a feature
If we train an auto-encoder to regenerate frames with a constant texture scheme, how can we still be certain that the original texture information is not in the model representation? Perhaps the information is there, but is just not being used by the decoder?

We can address this problem in a few ways. One is to inspect the model’s representations after training. We can freeze the encoder, and then train a new decoder to generate the original images with all the original textures from the frozen encoder’s output. If the decoder is not able to do this, that must be because the texture information is not present in the encoder’s representation.

If we find that the decoder is able to recover the original texture, however, we must address this issue during training. We need to train the model in a way that discourages it from representing information that is irrelevant to the task. One simple way is to make the encoding vector smaller so that less information can be contained in it. By doing this, information irrelevant to the task will come with a penalty. Another way is to train a model that takes in the representation and predicts something that requires the original texture information from it. This can be the entire original image, or something less extreme such as a classification that necessitates the texture information. We essentially want to have a secondary objective that penalizes encoder representations that permit this other model to do a good job. It is also important to note that ideally the other model’s task should not be dependent on any information that we do want the encoder to represent, otherwise there would be a conflict and learning would be less stable. It might be a good idea to revisit FaderNetwork which had some related ideas.

## Egocentric vs. allocentric representations
We can investigate if a model has egocentric vs. allocentric representations by training something like an auto-encoder and comparing it to a GQN.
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
# Statistics for joint vs. independent distribution of texture statistics
Idea credit: Eric

Investigate the mechanisms of ensemble perception, which posits that we represent ensembles such as textures by their summary statistics. Specifically, given certain low-level features that go into texture representation, are the summary statistics for these textures relative to a) the joint distribution of all the low-level features or b) the distributions of each of the low-level features independently?

For instance, for the low-level features of:
- Colour
- Speed

People are able to say, for a bunch of circles of 2 different colours and speeds, what the average speed is. But, if the 2 different colours have different means, are they able to accurately give the mean of each colour group independently? 

Can compare the case where the two colours have different speed distributions to the control case where they have the same speed distribution.

Can also ask how the number of elements in the ensemble affects the performance. Perhaps the larger the number of elements, the more the ensemble, and the less joint statistics are perceivable. This would indicate that ensemble perception has more independent distribution statistics, and perhaps the joint ability is coming from some remaining single element perception using working memory.
***