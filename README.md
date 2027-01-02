# Praneel Sahu

I build machine learning models and market data systems. I’m interested in what changes when you give a model fewer features, lower precision or less time to make a decision.

I’m a **Computer and Data Engineering** student at **City University of Hong Kong**, expecting to graduate in February 2027. At **WildFaces**, I implemented computer vision models from research papers and worked on real-time tracking for mobile and IoT devices.

[LinkedIn](https://www.linkedin.com/in/praneel-sahu/) · [Email](mailto:praneel.arc8@gmail.com) · [All repositories](https://github.com/PegasusArc?tab=repositories)

## Selected work

### [From order book updates to trading signals](https://github.com/PegasusArc/Accelerator_FYP)

My final-year project explores how to process market data as a stream. The C++ pipeline filters order book updates, classifies market regimes and computes risk and momentum signals. I built configurations for **32 and 128 assets** using Vitis HLS.

[Explore the design](https://github.com/PegasusArc/Accelerator_FYP#key-components) · [Read the 128-asset run script](https://github.com/PegasusArc/Accelerator_FYP/blob/main/design_n128/run.sh)

### [Image classification without convolutions or attention](https://github.com/PegasusArc/Image-Recognition-using-Cifar-10-dataset-using-MLP)

I trained an MLP-Mixer in PyTorch to classify CIFAR-10 images. One set of layers mixes information across patches, while another mixes channels within each patch. The model reached **82.4% accuracy on 5,000 test images**. I used the other 5,000 images from the original test set for validation.

[Open the training notebook](https://github.com/PegasusArc/Image-Recognition-using-Cifar-10-dataset-using-MLP/blob/main/2025A_IMG_MLP_MIXER_Praneel_Final_v2.ipynb) · [What I’d test with 4-bit weights](https://www.linkedin.com/feed/update/urn:li:share:7545025755882139648/)

### [Can 50 features outperform 561?](https://github.com/PegasusArc/PegasusArc-human-activity-recognition)

I grouped smartphone sensor features with k-means, then sampled one feature from each cluster. In an exploratory run, Gaussian Naive Bayes accuracy rose from **73.15% to 81.31%**.

The split came after scaling and clustering, so the test data influenced feature selection. To test whether the gain holds for unseen people, I’d fit both on the training subjects only and compare against random sets of 50 features on held-out subjects.

[Inspect the experiment](https://github.com/PegasusArc/PegasusArc-human-activity-recognition/blob/main/human_activity_recognition.ipynb)

## Quantitative research

My team placed **1,172nd out of more than 18,000 teams** in IMC Prosperity 4. I also reached **Gold** in the WorldQuant Challenge. I’m interested in how trading signals behave on new data and how execution latency affects their usefulness.

## More code

[QLoRA fine-tuning for Mistral 7B](https://github.com/PegasusArc/LoRa-Finetuning-Mistral-with-Dolly15K) · [Polar coding and CRC in SystemVerilog](https://github.com/PegasusArc/Polar-Code-plus-CRC-16-ECC-Subsystem) · [LSTM time series experiment](https://github.com/PegasusArc/stock_predictions_using_lstm)
