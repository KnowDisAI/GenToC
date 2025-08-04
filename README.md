# A Framework for Leveraging Partially-Labeled Data for Product Attribute-Value Identification

### D. Subhalingam, Keshav Kolluru,  Mausam, Saurabh Singal

## Abstract
In the e-commerce domain, the accurate extraction of attribute-value pairs (e.g., Brand: Apple) from product titles and user search queries is crucial for enhancing search and recommendation systems. A major challenge with neural models for this task is the lack of high-quality training data, as the annotations for attribute-value pairs in the available datasets are often incomplete. To address this, we introduce GenToC, a model designed for training directly with partially-labeled data, eliminating the necessity for a fully annotated dataset. GenToC employs a marker-augmented generative model to identify potential attributes, followed by a token classification model that determines the associated values for each attribute. GenToC outperforms existing state-of-the-art models, exhibiting upto 56.3% increase in the number of accurate extractions. Furthermore, we utilize GenToC to regenerate the training dataset to expand attribute-value annotations. This bootstrapping substantially improves the data quality for training other standard NER models, which are typically faster but less capable in handling partially-labeled data, enabling them to achieve comparable performance to GenToC. Our results demonstrate GenToC's unique ability to learn from a limited set of partially-labeled data and improve the training of more efficient models, advancing the automated extraction of attribute-value pairs. Finally, our model has been successfully integrated into IndiaMART, India's largest B2B e-commerce platform, achieving a significant increase of 20.2% in the number of correctly identified attribute-value pairs over the existing deployed system while achieving a high precision of 89.5%.

**Read the paper at:**
https://dl.acm.org/doi/10.1145/3690624.3709427

## Code

The code accompanying this work will be released by the end of August 2025.
We apologize for the delay and appreciate your patience.
Rest assured, we remain fully committed to making the code publicly available at the earliest possible date.

## Citation
```
@inproceedings{10.1145/3690624.3709427,
author = {Subhalingam, D. and Kolluru, Keshav and Mausam and Singal, Saurabh},
title = {A Framework for Leveraging Partially-Labeled Data for Product Attribute-Value Identification},
year = {2025},
isbn = {9798400712456},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3690624.3709427},
doi = {10.1145/3690624.3709427},
booktitle = {Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.1},
pages = {2560–2571},
numpages = {12},
keywords = {attribute-value extraction, e-commerce search, partially-labeled data, recommendation systems},
location = {Toronto ON, Canada},
series = {KDD '25}
}
```






