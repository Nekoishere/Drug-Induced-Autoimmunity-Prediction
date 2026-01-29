# Drug-Induced Autoimmunity Prediction System

A machine learning-based system for predicting drug-induced autoimmunity (DIA) risk using molecular descriptors and cheminformatics. This project applies computational toxicology techniques to identify high-risk drug candidates early in the development pipeline.

## Overview

Drug-induced autoimmunity presents a significant challenge in pharmacovigilance, where therapeutic compounds can trigger immune-mediated adverse effects. This project develops predictive models using molecular structure analysis to assess DIA risk, offering a scalable alternative to traditional animal testing and post-marketing surveillance.

## Key Features

- **Molecular Descriptor Analysis**: Leverages 200+ RDKit-generated physicochemical, structural, and topological features
- **Intelligent Feature Engineering**: Custom-designed descriptors capturing molecular flexibility, binding potential, and surface properties
- **Advanced Feature Selection**: Hill-climbing algorithm for optimal feature subset identification
- **Dual Model Approach**: Comparative analysis of K-Nearest Neighbors (KNN) and Decision Tree classifiers
- **Robust Validation**: 10-fold cross-validation with hyperparameter optimization
- **Pharmacological Integration**: Incorporates Lipinski's Rule of Five and Veber's criteria

## Technical Stack

- **Language**: Python 3.x
- **Core Libraries**: 
  - Data Processing: `pandas`, `numpy`
  - Visualization: `matplotlib`, `seaborn`
  - Machine Learning: `scikit-learn`
  - Statistical Analysis: `scipy`
  - Cheminformatics: RDKit descriptors

## Dataset

- **Training Set**: 477 compounds with molecular descriptors
- **Test Set**: 120 compounds with molecular descriptors
- **Features**: ~200 RDKit-generated molecular descriptors (reduced to 60 after feature selection)
- **Target**: Binary classification (DIA-positive / DIA-negative)
- **Class Distribution**: 75:25 ratio (imbalanced dataset)

## Model Performance

### Optimized K-Nearest Neighbors (KNN) - Selected Model
- **Test F1-Score**: 0.72
- **Training F1-Score**: 0.90
- **Cross-Validation Score**: 0.78
- **Configuration**: n_neighbors=3, weights='distance', metric='euclidean'
- **Advantages**: Consistent generalization, reduced overfitting risk, aligns with molecular similarity principles

### Decision Tree
- **Test F1-Score**: 0.72
- **Training F1-Score**: 0.89
- **Cross-Validation Score**: 0.78
- **Configuration**: criterion='entropy', max_depth=10, min_samples_split=2, min_samples_leaf=4

## Project Structure

```
drug-autoimmunity-prediction/
│
├── dia_prediction_model.ipynb      # Main analysis and modeling notebook
├── training_data.csv               # Training dataset (RDKit descriptors)
├── test_data.csv                   # Test dataset (RDKit descriptors)
├── technical_report.pdf            # Detailed analysis and findings
└── README.md                       # Project documentation
```

## Installation & Usage

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

### Running the Analysis
1. Clone this repository
2. Ensure all data files are in the same directory
3. Open `dia_prediction_model.ipynb` in Jupyter Notebook or JupyterLab
4. Run all cells: `Kernel → Restart & Run All`

### Expected Outputs
- Exploratory data analysis visualizations
- Feature importance rankings
- Model training and evaluation metrics
- Performance comparison between KNN and Decision Tree
- Cross-validation results

## Methodology

### 1. Data Exploration & Preprocessing
- Comprehensive EDA with univariate and bivariate analysis
- Integration of pharmacological thresholds (Lipinski's Rule, Veber's Rule)
- Statistical significance testing (chi-square, Mann-Whitney U tests)

### 2. Feature Engineering
- Created normalized molecular descriptors:
  - **Flexibility Metrics**: RotatableBondsRatio, RingAtomRatio
  - **Efficiency Indices**: Surface Efficiency, Lipophilicity Efficiency
  - **Binding Properties**: Hydrogen Bonding Potential
- Aggregated correlated descriptor groups (VSA_EState, SlogP_VSA, Chi, etc.)

### 3. Feature Selection
- Hill-climbing algorithm implementation
- Iterative feature evaluation using KNN baseline
- Dimensionality reduction from 200+ to 60 optimal features

### 4. Model Development
- Baseline model training (KNN and Decision Tree)
- 10-fold cross-validation
- Hyperparameter tuning with grid search
- Weighted F1-score as primary metric (addresses class imbalance)

## Key Findings

1. **Structural Insights**: Compounds with balanced lipophilicity (LogP 0-5) and medium TPSA (60-140 Ų) show varied DIA risk
2. **3D Character Matters**: Low 3D character combined with low aromaticity shows 35.59% DIA-positive rate
3. **Flexibility Factor**: Decreased molecular flexibility relative to ring structure correlates with elevated autoimmunity risk
4. **Model Selection**: KNN preferred for consistent generalization and alignment with molecular similarity principles

## Limitations & Future Work

### Current Limitations
- Dataset represents limited chemical space sampling
- Binary classification may oversimplify autoimmune response complexity
- Molecular descriptors alone don't capture clinical factors (dosage, patient genetics, demographics)
- ~27% error margin indicates room for improvement

### Proposed Enhancements
- Expand training set with additional verified compounds
- Integrate post-market surveillance data
- Incorporate fingerprint-based descriptors and deep learning embeddings
- Develop multi-class framework for autoimmune response types
- Add pharmacokinetic properties and immune pathway knowledge

## Applications

- **Early Drug Discovery**: Rapid screening of compound libraries for DIA risk
- **Lead Optimization**: Guide structural modifications to reduce autoimmunity potential
- **Regulatory Support**: Provide computational evidence for safety assessments
- **Research Tool**: Investigate structure-activity relationships in immune-mediated toxicity

## References

This project builds upon established computational toxicology and medicinal chemistry principles, including:
- Lipinski's Rule of Five for drug-likeness
- Veber's criteria for oral bioavailability
- RDKit molecular descriptor framework
- Machine learning applications in toxicity prediction

## License

This project is available for educational and research purposes.

## Contact

For questions or collaboration opportunities, please reach out through GitHub issues.

---

**Note**: This system is intended for research and early-stage screening. Clinical decisions should always involve comprehensive testing and expert medical judgment.
