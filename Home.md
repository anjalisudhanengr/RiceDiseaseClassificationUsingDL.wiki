AIM - This research intends to identify the diseases specific to rice plants and the proper remedies for curing or avoiding them. This also wants to determine the degree of appearance of the diseases in rice plants by the way of segmentation (disease localization).

The extensive study was conducted through the use of convolutional neural networks on classifying rice leaf diseases. The selected methodologies include rigorous image capturing, pre-process, data augmentation, transfer learning and building models. Results show that different diseases have been accurately detected. CNN selection and image segmentation proved very effective in identifying complex patterns that are necessary in the process of classifying diseases. The results show the power of deep learning in precision agriculture, providing a consistent tool for cultivation for years and helping to find diseases at an early stage.

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/15701769-d80c-4b14-b27c-1b59651d0a9a)

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/944b85cc-2b19-46f8-97c6-e23caa494600)

Identified Gaps

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/109d2c55-34bd-4115-95b4-b89cc7af9bd7)

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/d3379bcc-ce9f-47f5-85ef-8f386686ed16)

Agile Framework Adopted

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/74147762-f8f1-409c-b3e9-748a9030ecfa)

Image Aquisition

Having high quality images is critical for building a dataset portraying accurately the myriad of rice leaf diseases. At this point, many imaging tools including high-resolution cameras and drones are used. All images are gathered from different environmental conditions and at different stages of disease severity (Barbedo, 2019). As disease manifestations vary greatly with the stage of development of rice plant, special care is taken to ensure that images shows plants of different developmental stages are properly included. Further, for different regions, where the disease occurrence and severity can vary widely, all data collected belong to a variety of geographic and agro-climatic zones. In order to make the dataset balanced for both healthy and unhealthy leaf samples, strict data categorization and quality control procedures are to be followed. This might cover up some recognized diseases in rice plant namely sheath blight, bacterial leaf blight, hispa and others. Figure 6 shows the classification architecture.

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/20126e43-7fb9-45a9-be6b-b0d75b46763b)

Pre-processing stage is important as it is the first phase in preparing images for deep learning. Image scaling methods makes all images of same size in order to input it to the deep learning model. By using the process of pixel value normalization, any discrepancies caused by changes in lighting or camera parameters are removed. In order to eliminate visual distortion, noise reduction procedures are applied.

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/2c318c08-e2f7-48a3-be14-58c9bbfe7ea3)

Feature Extraction

Automatically identifying patterns and characteristics from previous processed images, is feature extraction. The challenge is to utilise features extracted from previous CNN trained models to find out disease and its detailed data hidden in rice leaf images. Thus, these trained algorithms might result in precision disease detection. The procedure also aimed to fine-tune these pre-trained models, to assure that the retrieved features were close to typical features of different rice leaf diseases. These features can then be used by deep learning model to recognize subtle differences in disease patterns and classify those diseases correctly.

Splitting Data

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/ec356fdd-a0e0-48cf-9846-64db47e7fe94)

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/b92db82f-3192-4e5f-a84b-dd230b7b70d7)

It defines the split ratios for training, validation and test sets. In this case, training set comprises of 70% and remaining 15 % each for validation and testing sets. Listing 3 and 4 explains about data splitting and path definition, respectively.

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/a9817553-3e34-405b-80db-ab51faab7020)

Dataset

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/98a58ff8-185a-43b0-a2c3-81872274be90)

Using Kaggle API, installing the dataset,

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/448f4a65-ce50-49d0-b2e6-feb15f26e3db)

Basic Model Compilation

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/6a0f665d-3b03-472b-9113-1d66fc257a68)

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/3567dc50-ffbe-4ccb-85e6-2b4355e179e7)

As the dataset data was limited, data augmentation was chosen as,

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/7ee55152-0df0-4a61-8a8b-5fed220bb1f5)

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/890c62d7-282e-4d83-b215-0d6b6f995e3f)

Results

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/e0a97c14-16df-483b-9e39-def9fb887944)

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/4b34ede5-4311-4ad1-816e-3bb00f712f15)

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/e80b1ab8-9cfa-462c-850a-7bffb5cca46c)

Image Segmentation

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/c4580734-ce0c-4597-8fc2-af45d1c6c62e)

![image](https://github.com/anjalisudhanengr/RiceDiseaseClassificationUsingDL/assets/173201280/cd009cb5-c2eb-457a-a23f-3798b2f89755)

Comparison

This research offers some ideas for future investigation. Highlights include the need for a lot of different datasets in agricultural machine learning. An alternative idea is collaboratively curating datasets, continuing research on the interpretability of AI decision-making and raising awareness about ethical issues in practical application.

