# PyTorch tutorial by Eric Elmoznino
PyTorch is an easy-to-use deep learning framework for Python. Here are instructions on getting the tutorial up and running.
1. Open your command prompt
2. Navigate to the folder you want to put the project in (e.g. `cd ~/Desktop`)
3. Pull the code from GitHub `git clone https://github.com/EricElmoznino/PyTorch_Tutorial.git`
4. Navigate into the project folder `cd PyTorch_Tutorial`.
5. Switch to the branch used for the lab tutorial `git fetch & git checkout lab_workshop`
6. Read the project instructions in the README.md for the rest https://github.com/EricElmoznino/PyTorch_Tutorial/tree/lab_workshop#requirementsinstructions

# Beta-VAE training and fMRI analysis code by Eric Elmoznino
Variational-Auto-Encoders (VAEs) are useful for extracting latent dimensions of data in an unsupervised way by leveraging a reconstruction task and variational objective. Beta-VAEs add an additional parameter to the training objective in order to encourage the latent dimensions to be disentangled, such that they represent individual concepts and are more interpretable. Eric has made a repository for training such Beta-VAEs on arbitrary datasets (e.g. a folder of images) and comparing the representations learned by the trained model to those encoded by fMRI voxels. See the project here https://github.com/EricElmoznino/bvae_reconstruction_fmri