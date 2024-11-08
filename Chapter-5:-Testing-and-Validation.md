# 5.1 Introduction

This chapter focuses on testing and validating the multilingual invoice extractor. Testing ensures that the system is working properly and meets the requirements, while verification confirms that the system is achieving its intended purpose. This chapter describes various test methods, test cases, results, and evaluation metrics used to evaluate system performance and accuracy.

![invoice](https://github.com/user-attachments/assets/4f014682-b42d-4a97-abd7-80f1204435a1)

# 5.2 Test Methods

We use different test methods to ensure full coverage and thorough evaluation of the system. These include unit testing, integration testing, system testing, and user acceptance.

##  5.2.1 Unit Testing
 
Unit Testing involves testing individual components or modules of a system individually to ensure that they function properly. Each module (eg OCR module, NLP module, and data extraction module) is tested independently.

Goal:
1.     Ensure that each module performs its intended function correctly.
1.     Identify and fix bugs at the module level.

Scope:
1.     OCR module: Tests the accuracy of extracting text from various formats.
1.     NLP module: Test language detection, called entity recognition and translation.
1.     Data extraction module: Test the accuracy of extraction of key fields such as invoice number, date, and total amount.

##  5.2.2 Integration testing 

involves testing the interactions between different modules to ensure that they work together as expected. This phase focuses on the data flow and interaction between input, OCR, NLP, data extraction, and storage modules.

Goal:
1.      Check that modules integrate smoothly and data flows correctly in the system.
1.      Make sure combo functions work as expected.

Scope:
1.     Interaction between OCR and NLP modules for text extraction and processing.
1.     Interaction between data extraction and storage modules for accurate data storage.

## 5.2.3 System Testing 

System testing involves the overall testing of the entire system to ensure that it meets specified requirements. This includes end-to-end testing of all features.

![confusion matrix](https://github.com/user-attachments/assets/0f2469ad-28c3-474b-8c77-ffd2b7760a18)

Purpose:
1.     To check the functionality of the entire system.
1.     Ensure systems meet performance, availability, and reliability requirements.

Scope:
1.     End-to-end testing from invoice upload to data extraction and CSV generation.
1.     Performance testing to ensure the system can handle multiple invoices and large amounts of data.
1.     Usability testing to ensure the user interface is intuitive and user-friendly.

## 5.2.4 User Acceptance Testing (UAT)

User Acceptance Testing involves testing the system with real users to ensure that the system meets their needs and expectations. This phase involves feedback from potential users and stakeholders.

Goal:
1.     Verify that the system meets user requirements and expectations.
1.     Identify any issues or improvements from a user perspective.

Scope:
1.     Test sessions with real users.
1.     Collect feedback on functionality, usability, and overall user experience.
1.     Make necessary adjustments based on user feedback.

#  5.3 Test Cases and Results

Detailed test cases have been developed for each test phase to ensure comprehensive coverage. Each test case includes input data, expected results, and actual results.

##  5.3.1 Example test cases

Unit test: OCR module
1.     Test case: Extract text from a high-resolution PDF invoice.
1.     Expected results: Correct extraction of text with high accuracy.

Integration Test: OCR and NLP Modules
1.     Test Case: Extract and process text from multilingual invoices.
1.     Expected results: Correct language detection and device recognition.

System test: End-to-end functionality
1.     Test case: Upload invoice and generate CSV file with extracted data.
1.     Expected results: Accurate extraction and generation of CSV.

User acceptance test: Ease of use
1.     Test case: The user uploads an invoice and retrieves extracted data.
1.     Expected results: Users find the process intuitive and efficient.

#  5.4 Evaluation metrics

Evaluation metrics have been established to evaluate system performance and accuracy. These metrics include accuracy, precision, recall, and user satisfaction.

Accuracy:
1.      Measures the accuracy of text extraction and data extraction.

Precision and Recall:

1.     Precision: Measures the number of correct entities extracted from all extracted entities.
1.     Recall: Measures the number of correct units drawn from all associated units.

User Satisfaction:
1.     Through user surveys and gathering feedback during UAT.

#  5.5 Test results and analysis

The results of the different test phases were analyzed to identify any problems and improvements.

![accuracy](https://github.com/user-attachments/assets/b6597d71-cfbf-45ca-87c7-06bc33ae2c1b)

Key Findings:
1.     High accuracy for text extraction with combined OCR engine.
1.     Effective language detection and device recognition with minimal errors.
1.     Seamless integration between modules ensures smooth data flow.
1.     Positive user comments about the interface and overall functionality.

Improvement:
1.    Finally configure OCR settings for specific invoice formats.
1.    Improvements to NLP models to better recognize entities in different languages.
1.    Improve UI based on feedback.

# Testcases

## Image processing TestCases:

1. preprocessed images with contour

![image](https://github.com/user-attachments/assets/c41eba3e-0b7c-47c1-b25f-029effc05bbf)

1. Conversion of the image from RGB to Greyscale

![image](https://github.com/user-attachments/assets/8ea0e616-d2bc-47c8-af33-0aa742700b91)

1. Analysis of image using regex function

![image](https://github.com/user-attachments/assets/fafbaca7-a477-43c8-b13f-7acd0b8e7180)

1. File upload Functionality in the Streamlit interface

![image](https://github.com/user-attachments/assets/8c5bb1a7-4bd8-408a-9fa9-35446e3aa307)

1. Analysis output display on the interface

![image](https://github.com/user-attachments/assets/b636ed30-43e9-4972-bf6b-b3639d3392c2)

![image](https://github.com/user-attachments/assets/cbfdc383-0406-4c54-9bd5-9c871fc50431)

