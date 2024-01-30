# Project Name: FinSentiments

## Type: SaaS-based Django Project for Financial Sentiment Analysis

## Key Features and Requirements:

## User Management:

* Super Admin functionality using Django's admin panel.
* Ability to create new users with varying access levels (limited/full).

## Data Handling:

* Upload and storage of multiple datasets in various formats.
* Datasets stored in a directory; paths saved in the database.
* Dataset file naming convention: (username)_(date_time)_(custom_title_by_user).

## User Privileges:

* Users can select a dataset for analysis.
* Users can choose from various preprocessing techniques for financial data through a form interface.

## Sentiment Analysis:

* Extraction of sentiment analysis using single/multiple machine learning classifiers with a blending approach.

## Processing and Feedback:

* Display a progress bar for user POST requests.
* Server-side script execution to maintain process continuity even if the user's browser connection is lost.

## Result Management and Reporting:

* Store results in database, including performance metrics (accuracy, precision, recall, F1-score, Kappa, etc.).
* Record additional parameters (timestamp, execution time, CPU & RAM usage, OS, logged-in user, dataset path).
* Role-based dashboard for business intelligence and reporting.
* Capability for comparing multiple results and presenting insights.
* Super Admin access to all reports and datasets.

## Export Features:

* Option to export results in multiple formats with watermark and white labeling.

## Dashboard and Visualization:

* Graphical representation of data.
* Comprehensive business intelligence reporting capabilities.

## Data Extraction:

* System to extract financial data using NewsAPI based on specified financial symbols or other user instructions.

## Front-end Development:

* Development using React.
* Attention to an attractive, subject-relevant user interface.
* Theme colour: Navy Blue.
* The application with a base template structure which means generic files for the header, footer, main body, nav bar, etc.

## Security Considerations:

* Implement robust security measures for handling sensitive financial data.