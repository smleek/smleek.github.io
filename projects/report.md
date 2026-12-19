---
title: "Global Gaussian Oversampling: An Attempt at Improvement on SMOTE for Multi-Label Text Classification"
description: "A memoir that condemns modern psychiatry"
date: 2026-12-10
---

This is the presentation for my final project in STAT 486 (Machine Learning). The full repository is available[here](https://github.com/smleek/final_project)

<iframe
  src="slides/486finalpres.pdf"
  width="100%"
  height="500px"
  style="border: none;">
</iframe>


## What we learned and would do next

### What we learned

Perhaps the largest takeaway for our group was that text classification is, while somewhat time-consuming, simple for humans and difficult to replicate with classical machine learning models. Multi-label data offers an extra facet of complexity. However, oversampling and class weighting are effective methods for increasing classification metrics. 

Another lesson learned was the importance of good experimental design. Relying on one train/test split leaves ambiguity as to the reproducibility and effectiveness of a method. Designing a good experiment allows for more robust and communicable results. 

### Next steps

Future work on this project could go in many directions. SMOTE combined with Gaussian perturbation of points was one considered direction, and was even tested and found to outperform SMOTE on this dataset. However, the project requires a defensibly new method, and there are already published works on Gaussian perturbation-based SMOTE. 

Other possibilities that combine score optimization with computational resource management are incorporating undersampling as well as oversampling and testing the time spent on synthetic data creation between SMOTE and GGOS. 

Perhaps the most important next step would be to test GGOS versus SMOTE on different datasets and exploring non-text applications. 

Finally, one point of feedback brought up during project presentation was that the normal distribution may not be the best distribution for this application, and a Student’s t-distribution or other more variable distribution might offer better results. 

## Reproduction, contributions, and sources

### Reproduction

To reproduce the final results of this endeavor, follow the reproduction instructions in the repository's README.md. 

### Contributions

All teammates contributed equally. Sujin provided the initial classification setup as well as the GGOS framework, preliminary experiment, and final comparison. Alyssa helped verify the functions, specifically with MLSMOTE comparisons, and helped synthesize and organize findings. Brayden helped brainstorm the project direction, built reproducible Gaussian MLSMOTE, and helped created visuals. 

### AI assistance

OpenAI’s ChatGPT (GPT-6) was used throughout the project to assist with coding, brainstorming, understanding new concepts, data visualization, and finding sources. In regards to this report, OpenAI’s ChatGPT (GPT-6) was used to consolidate references. 

### References

#### Data

Battos. (n.d.). MyAnimeList anime data [Data set]. Kaggle. https://www.kaggle.com/datasets/battos/myanimelist-animes

#### Papers and Articles

Charte, F., Rivera, A. J., del Jesus, M. J., & Herrera, F. (2015). MLSMOTE: Approaching imbalanced multilabel learning through synthetic instance generation. Knowledge-Based Systems, 89, 385–397. https://doi.org/10.1016/j.knosys.2015.07.019

Lee, H., Kim, J., & Kim, S. (2017). Gaussian-based SMOTE algorithm for solving skewed class distributions. International Journal of Fuzzy Logic and Intelligent Systems, 17(4), 229–234. https://doi.org/10.5391/IJFIS.2017.17.4.229

Chawla, N. V., Bowyer, K. W., Hall, L. O., & Kegelmeyer, W. P. (2002). SMOTE: Synthetic minority over-sampling technique. Journal of Artificial Intelligence Research, 16, 321–357. https://doi.org/10.1613/jair.953

Niteshsukhwani. (2020, June 15). Handling data imbalance in multi-label classification (MLSMOTE). TheCyPhy. https://medium.com/thecyphy/handling-data-imbalance-in-multi-label-classification-mlsmote-531155416b87 

#### Code

Niteshsukhwani. (n.d.). MLSMOTE [Computer software]. GitHub. https://github.com/niteshsukhwani/MLSMOTE 

#### Packages 
All experiments were conducted in Python. Data manipulation and numerical computations were performed using pandas (McKinney, 2010) and NumPy (Harris et al., 2020). Feature extraction, dimensionality reduction, classification, and performance evaluation were implemented using scikit-learn (Pedregosa et al., 2011). SMOTE was implemented using imbalanced-learn (Lemaître et al., 2017), and multi-label stratification was performed using the iterative-stratification package, based on the methodology of Sechidis et al. (2011). Data visualizations were produced using Matplotlib (Hunter, 2007). Package versions and environment specifications are documented in the repository's [pyproject.toml](pyproject.toml) and [uv.lock](uv.lock) files. 
