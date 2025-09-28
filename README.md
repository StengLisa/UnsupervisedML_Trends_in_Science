# Unsupervised Machine Learning - Categorizing Trends in Science

This case study is based on the [arXiv dataset from Kaggle](https://www.kaggle.com/Cornell-University/arxiv) which represents an archive of recently published papers. The aim is to provide a comprehensive quantitative overview on current topics in science with the help of unsupervised machine learning / clustering.

---

## Data Selection

To achieve a manageable data volume, data is limited to the arXiv category of "Machine Learning" within the subject of "Computer Science" (cs.LG).

---

## Methodology

- **Vectorization**  
  TF-IDF on the raw text of titles and abstracts.  
- **Dimensionality Reduction**  
  UMAP applied to the TF-IDF vectors.  
- **Clustering**  
  K-Means performed on the UMAP-reduced embeddings.  

Evaluating various combinations, TF-IDF → UMAP → K-Means yielded the best clustering metrics.

---

## Results

The final clustering solution resulted in 15 distinct clusters. 
Multiple visualizations and evaluation steps were used to assess their content and interpretability, quality as well as development over time.  

## Visualizations

**2D UMAP Cluster Visualization** <br>
The 2D UMAP visualization provides an intuitive representation of the document distribution, highlighting clear separations between clusters with only minor overlaps. 

![2D UMAP Cluster Visualization](visualizations/2D%20UMAP%20Cluster%20Visualization.png)


**Cluster Labels and Categorization** <br>
Reviewing the top 20 words per cluster helped in identifying the thematic focus of each cluster as shown in the following table.

![Cluster Labels + Categorization](visualizations/Cluster%20Labels+Categorization.png)


**Cosine Similarity Heatmap** <br>
The Cosine Similarity Matrix confirms that clusters are generally well separated with some clusters being thematically more related than others.

![Cosine Similarity Heatmap](visualizations/Cosine%20Similarity%20Heatmap.png)


**Document Count per Cluster** <br>
While some clusters are significantly larger (e.g. Optimization & Statistical Learning), others represent niche areas (e.g. Quantum Computing & Variational Simulation). This distribution reflects the natural dominance of certain research topics.

![Document Count per Cluster](visualizations/Document%20Count%20per%20Cluster.png)


**Monthly Growth of Document Count per Cluster** <br>
Analyzing the development of the different clusters over time from 2022 to 2024 revealed clear growth patterns across clusters. Especially the second cluster – Large Language Models & Prompting – grew explosively with a growth rate of 150% over the two years. This further confirms that the investigation of trends within the category "Computer Science / Machine Learning (cs.LG)" was a meaningful approach.

![Monthly Growth of Document Count per Cluster](visualizations/Monthly%20Growth%20of%20Document%20Count%20per%20Cluster.png)

