# Exploratory-Data-Analysis-of-Mental-Health-Survey


## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Mental Health in Tech Survey (2014) dataset to uncover insights related to mental health prevalence, workplace support systems, employee perceptions, and barriers to seeking help in the technology sector. The goal is to transform raw survey data into actionable business insights that support HR policy design, employee well-being initiatives, and the creation of psychologically safe work environments.

---

## Business Objectives
The key objectives of this analysis are:
- Assess mental health prevalence and treatment-seeking behavior in the tech workforce  
- Evaluate the effectiveness and awareness of workplace mental health policies  
- Identify barriers to open communication such as stigma and lack of anonymity  
- Measure the impact of mental health on work productivity  
- Compare perceptions of mental vs physical health support  
- Support data-driven HR decision-making  
- Promote a healthier and more sustainable work culture  

---

## Dataset Description
The project uses the Mental Health in Tech Survey (2014) dataset containing responses from professionals working in the technology industry.
- Records: 1,259 survey responses  
- Features: 27 attributes including demographics, employment details, mental health history, workplace policies, and employee perceptions  
- Data Type: Predominantly categorical survey data with one numerical attribute (Age)

The dataset was accessed from Google Drive and analyzed using Google Colab.

---

## Tools & Technologies Used
- Python  
- Google Colab  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

---

## Methodology

### Data Loading
- Mounted Google Drive  
- Loaded the dataset using Pandas  

### Data Cleaning & Wrangling
- Checked dataset structure, duplicates, and missing values  
- Removed unrealistic age values  
- Standardized inconsistent gender entries  
- Handled missing values using context-based logic  
- Removed columns with excessive missing data  
- Verified changes using before-and-after comparisons  

### Exploratory Data Analysis
- Univariate analysis: Age, Gender, Treatment, Family History, Work Interference, Benefits, Care Options, Wellness Programs, Anonymity, Willingness to Discuss  
- Bivariate analysis:
  - Treatment vs Family History  
  - Treatment vs Work Interference  
  - Benefits vs Care Options Awareness  
  - Anonymity vs Seek-Help Resources  

Multivariate analysis was intentionally limited due to the predominantly categorical nature of the dataset to ensure clarity and interpretability.

### Visualization
- Bar charts and histograms  
- Grouped bar charts for bivariate analysis  
- Visualization-driven insights prioritized over forced statistical techniques  

---

## Key Insights
- Mental health concerns are common among tech employees and often affect work productivity  
- Employees tend to seek treatment when mental health begins to interfere with work  
- Awareness of mental health benefits and care options is significantly low  
- Mental health is often excluded from formal wellness programs  
- Uncertainty around anonymity is a major barrier to seeking help  
- Employees show selective openness when discussing mental health, indicating persistent stigma  

---

## Business Recommendations
- Improve communication and awareness of mental health benefits and care options  
- Clearly define and communicate anonymity and confidentiality policies  
- Integrate mental health into employee wellness programs  
- Encourage early intervention rather than reactive support  
- Foster psychologically safe and inclusive workplace cultures  
- Use data-driven insights to design effective HR mental health strategies  

---

## Conclusion
This project demonstrates how exploratory data analysis can uncover meaningful insights into mental health challenges within the tech industry. The findings emphasize that effective mental health support requires not only policy availability but also awareness, trust, and clear communication. By adopting data-driven HR strategies, organizations can improve employee well-being, reduce attrition, and promote long-term organizational sustainability.

---

