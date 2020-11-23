Our server is composed of a single endpoint, that allows the classification of sleep stages based on EEG data. It is is therefore mainly composed of the data classification pipeline. You can find a detailed diagram of it's parts at the end of this page. Its architecture is described in length in the [Classification Model & Pipeline](https://github.com/PolyCortex/polydodo/wiki/Classification-Model-&-Pipeline) wiki page. 

In short, the stages of the pipeline are the following:
1. Loading of the raw data
2. Validation of the input data
3. Pre-processing
5. Feature extraction
6. Classification
7. Post-processing
8. Metrics calculation

Our architecture meets the need to support different acquisition boards (which have different sampling frequencies) and different data formats. In fact, since the first step in the pipeline is to standardize the data in the same format (i.e. an mne.RawArray object), the rest of the pipeline is agnostic of the original data format, platform and acquisition card. Again, for more information on the choices behind this classification pipeline, the [Classification Model](https://github.com/PolyCortex/polydodo/wiki/Classification-Model-&-Pipeline) wiki page contains detailed explanations of the steps taken to develop our model for classifying EEG data into sleep stages.

## Classification pipeline diagram

![pipeline_schema](img/pipeline_schema_part_1.png)
![pipeline_schema](img/pipeline_schema_part_2.png)