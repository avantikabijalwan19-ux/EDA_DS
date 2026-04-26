# EDA_DS


The project involved an extensive Exploratory Data Analysis (EDA) of the Global Terrorism Dataset from 1970 to 2017. The main goal was to understand trends, patterns, and characteristics of terrorist attacks to help inform security strategies, risk assessment, and policy-making.

Key steps included:

Data Loading and Initial Inspection: The dataset was loaded, relevant columns identified, and initial checks on shape and data types performed.
Data Wrangling: Missing values were handled by imputing killed and wounded with 0, city with 'Unknown', latitude and longitude with their medians, and property_value (including -99 placeholders) with 0. This ensured a clean dataset for analysis.
Feature Engineering: New features like total_casualties, attack_lethality, date, day_of_week, quarter, is_weekend, and property_damage_indicator were created to enrich the dataset.
Data Visualization and Storytelling: The data was explored through various charts (count plots, bar plots, line plots, heatmaps, box plots, and correlation heatmaps) to understand:
    Temporal Trends: A significant rise in attacks and casualties occurred post-2000, peaking in the mid-2010s.
    Geographical Hotspots: The Middle East & North Africa and South Asia were the most affected regions.
    Attack Methods: 'Bombing/Explosion' and 'Armed Assault' were the most common and successful tactics.
    Targets: 'Private Citizens & Property' and 'Business' were the most frequent targets.
    Perpetrators: Highly active groups such as the Taliban and ISIL were identified.
    Casualty Analysis: High human cost was associated with successful and suicide attacks, despite the latter being less frequent.
    Correlations: Relationships between various factors like year, casualties, success, and property damage were examined.

The analysis concluded with actionable recommendations for clients (governments, NGOs, businesses) to prioritize resources in high-risk regions, focus on countering prevalent attack tactics and key terrorist groups, protect vulnerable targets, and prepare for high-impact casualty events. These insights aim to facilitate strategic planning for security, aid allocation, and risk mitigation, ultimately contributing to improved public safety and economic stability.
