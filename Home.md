Welcome to the financial_sentiment_analysis wiki!

1. A SaaS-based Django Project named 'FinSentiments' that can be used for financial sentiment analysis. The super admin must have the privilege to create new users with limited or full access. To achieve this task Django admin panel can be used.
2. The application shall be able to upload and store multiple datasets in multiple formats and store them in the directory while their paths are saved in the database. The titles of the dataset files shall be like this: (username)_(date_time)_(custom_title_by_user).
3. The user must have the privilege to select a dataset on which he wants to perform experiments.
4. The user must have the option to select different preprocessing techniques significantly used for financial data that he wants to apply to the dataset using a form.
5. The user must have the option to extract sentiment analysis using single or multiple machine learning classifiers using a blending approach.
6. Upon submitting a POST request, a progress bar shall be displayed on the front end but the script shall be executed on the server so that if the user's browser connection is lost, the script keeps on executing.
7. Once the compilation has been completed the results shall be stored in the database that can be used for reporting purposes. The results shall include all the performance metrics including (accuracy, precision, recall, F1-score, and Kappa) and any other. Moreover, additional parameters like timestamp, and classifiers' execution time, CPU & RAM consumed, OS, logged-in user, path to dataset used for analysis, etc.
8. The application shall have a role-based Dashboard that will be used for reporting purposes. It will be used for business intelligence. 
9. This dashboard must have the privilege to compare multiple results and present insights to the user. 
10. The Super Admin must have access to all the reports and datasets of the user.
11. The system shall have the option to export results in multiple formats with watermark and white labelling.
12. The reporting dashboard must have a graphical representation of the data. Almost all types of business intelligence reports must be there.
13. The application must have a system to extract financial data using NEWsAPI against specified Financial Symbols or any other instruction that API takes from the user.
14. The front end of the application shall be in REACT.
15. Do care about the security measures for such a critical application that includes financial data.
16. The user interface shall be attractive and relate to the subject matter. Moreover, the theme colour of this project is NAVY BLUE.