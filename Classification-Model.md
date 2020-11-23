# Automatic Sleep Scoring Model Diagram

Currently, the standard for sleep stage classification in the medical field is manual classification of signals over time according to the [AASM](https://github.com/PolyCortex/polydodo/wiki/Glossary#aasm) classification guide. As mentioned in the context of the project, the certification rate among technicians who perform this work is 82.6% [Rosenberg and Van Hout, 2013]. This relatively low certification rate may explain why automatic classification methods have not yet been able to penetrate this field.

However, some algorithms do attempt to improve the results. SleepEEGNet is an example of an artificial neural network that approaches the state of the art.  It implements a convolutional neural network to perform automatic feature extraction on [EEG](https://github.com/PolyCortex/polydodo/wiki/Glossary#eeg) data. Then, a bidirectional recurrent neural network is used to take into account the temporal information of the signals. This type of network obtains an accuracy of 84.26% [Mousavi et al., 2019] when compared to the same data set we used. However, random tree forests are recognized as the most efficient for this type of classification which can reach up to 93% accuracy [Fiorillo et al., 2019].

Like most of the papers mentioned above, the classification algorithm provided for this project uses only the EEG channels of the data provided in Sleep-EDF. The objective is to address a classification method that takes less time to realize than the present clinical standard and that facilitates the process of biosignal acquisition. In the following sections we will try to explain how the classification algorithm we have developed works and analyse its performance.
![fpz_recording](img/fpz-cz.png)
!
![pipeline_schema](img/pipeline_schema_part_1.png)
![pipeline_schema](img/pipeline_schema_part_2.png)
