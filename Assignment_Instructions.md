In this assignment, you'll enhance the Fashion MNIST image classifier by implementing batch normalization (Week 11), exploring proper inference techniques, and experimenting with different optimizers.
Dataset: Fashion MNIST

Fashion MNIST is a dataset of clothing and accessory images that serves as a more challenging alternative to the classic MNIST digit dataset. It contains:

    60,000 training images (28×28 grayscale pixels)
    10,000 test images (28×28 grayscale pixels)
    10 classes representing different fashion items:
        0: T-shirt/top
        1: Trouser
        2: Pullover
        3: Dress
        4: Coat
        5: Sandal
        6: Shirt
        7: Sneaker
        8: Bag
        9: Ankle boot

Each image is a 28×28 grayscale image with pixel values ranging from 0 to 255. The dataset is already split into training and test sets, and we further split 5,000 images from the training set for validation.
Assignment Tasks
Task 1: Add Batch Normalization (25 points)

Modify the ImageClassifier class to include batch normalization layer as we explored in Week 11

    Train the model and compare the training curves with and without batch normalization

Questions to answer:

    How does batch normalization affect training speed (convergence)?
    What differences do you observe in the training vs. validation accuracy curves?

Task 2: Research Proper Inference with Batch Normalization (25 points)

Batch normalization behaves differently during training and inference. Research and explain:

Questions to answer:

    What is the difference between batch normalization during training vs. inference (eval mode)?
    What statistics does batch normalization track, and why are they important for inference?
    Why do we use model.eval() and model.train() when working with batch normalization?
    What would happen if you forgot to call model.eval() before making predictions on the test set?

Deliverable: Write a brief report (200-300 words) explaining these concepts. Include code examples showing proper usage of model.train() and model.eval().
Task 3: Experiment with Different Optimizers (25 points)

Train your batch-normalized model using at least three different optimizers and compare their performance.

Required optimizers to test:

    SGD
    Adam
    RMSprop 

Requirements:

    Train each optimizer for 20 epochs
    Use the same learning rate (0.01) initially for fair comparison
    Record training loss, training accuracy, and validation accuracy for each epoch
    Create comparison plots showing the training curves for all three optimizers

Questions to answer:

    Which optimizer achieved the best validation accuracy?
    Which optimizer converged fastest?
    Did any optimizer show signs of overfitting? How can you tell?

Task 4: Use CNN we explored in week 12 (25 points)

Train the CNN architecture we explored in week 12 on Fashion MNIST dataset (you need 10 classes) as output.
Compare your result with previous results