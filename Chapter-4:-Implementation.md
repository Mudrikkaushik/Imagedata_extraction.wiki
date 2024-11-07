# 4.1 Introduction 

This chapter describes the implementation of the multilingual invoicer in detail, covering the development process of each module, the integration of various tools and technologies, and the overall system architecture. It also focuses on the practical aspects of system building, including algorithms, workflows, and technical challenges during development.  

# 4.2 System Architecture

The system architecture is designed to be modular and extensible, including several key components: an input module, an OCR module, an NLP module, a data extraction module, a storage module, and a user interface. This modular approach allows flexibility in development and maintenance.
  
## 4.2.1 Architecture diagram 

![architecture](https://github.com/user-attachments/assets/9175e1e2-88ed-4560-9953-f9c34fa42ff3)


# 4.3 Input module 

The input module is responsible for processing invoices in various formats. It provides a user-friendly interface for uploading invoices and ensures that subsequent modules handle uploaded files correctly. 

## 4.3.1 Features 

1.     Allows users to upload invoices in PDF, image, and scanned documents. 
1.     Check uploaded files to ensure they conform to supported formats. 

## 4.3.2 Algorithm 

1. Start:   - Initialize the system and load the user interface. 
1. File Upload:- Asks the user to upload the invoice file. 
1. File Validation: Check if the uploaded file is in a supported format (PDF, PNG, JPG, JPEG). If not, show an error message. If the file format is supported, proceed to the next step. 
1. Save file:   - Saves the uploaded file in the specified folder.  
   
# 4.4 OCR Module 

The OCR module uses optical character recognition technology to convert uploaded invoices into machine-readable text. The module uses commercial and open-source OCR engines to ensure high accuracy.

## 4.4.1 Functions 

Convert scanned invoices and images to text. - Handles text extraction in multiple languages.

## 4.4.2 Algorithm 

1. Start: Load the uploaded invoice file. 
1. Choose OCR Engine: Choose between Google Cloud Vision OCR and Tesseract OCR as per availability and requirements. 
1. Text Extraction: Use the selected OCR engine to convert the invoice image to text. 
1. Extracted Text:  Retrieves extracted text from the OCR engine. 

# 4.5 NLP module 

The NLP module processes the extracted text for language detection, called entity recognition (NER) and translation (if necessary). This module ensures accurate identification and classification of extracted data.

## 4.5.1 Function 

1.     Register the language in extracted text. 
1.     Identify key entities such as invoice number, date, and total amount. 
1.     Translate the text if it is in an unsupported language.

## 4.5.2 Algorithm 

1. Start:  Load extracted text from the OCR module. 
1. Language detection:- Use a language detection tool to identify the language of the text. 
1. Translate (if needed): If the detected language is not supported, use the Translate API to translate the text to a supported language. 
1. Named Entity Identification:- Use the NER tool to identify key entities like invoice number, date, total amount, and supplier details. 
1. Extracted entities:- Save the identified entities for further processing. 

# 4.6 Data extraction module 

The data extraction module identifies and extracts key fields from the processed text. This includes the invoice number, date, total amount, supplier information, and line items

## 4.6.1 Features 
 
Extract key fields using regular expressions and NLP techniques. - Handle changes in invoice format and language.

## 4.6.2 Algorithm 

1. Start:   - Load the text of the recognized entity from the NLP module. 
1. Extract invoice number:- Use regular expression to find and extract the invoice number. 
1. Extract date:- Find and extract dates using regular expressions. 
1. Extract total amount:- Use regular expression to find and extract the total amount. 
1. Extract Supplier Information:- Find and extract supplier information using regular expressions and NER techniques. 
1. Extract Line Items:- Use NLP technology to identify and extract line items from invoices. 
1. Extracted data:   - Save extracted data in a structured format. 

# 4.7 Storage module 

The storage module is responsible for saving the extracted data in a structured format (CSV). This module ensures that the data is organized and easy for further analysis.

## 4.7.1 Function 

Save extracted data in CSV format. - Ensure data integrity and security during storage.

## 4.7.2 Algorithm 

1. Start: Load the extracted data from the data extraction module. 
1. Data Formatting: Format the data into a structured format suitable for CSV storage. 
1. Save as CSV: Saves the formatted data into a CSV file. 

# 4.8 User Interface 

The user interface provides a seamless experience for users to upload invoices, view statement progress, and download statement data.     

## 4.8.1 Features 

Allow users to upload invoices.
Show mining progress and results. - Allows downloading extracted data in CSV format.

## 4.8.2 Algorithm
 
1. Start:   Load the user interface. 
1. File Upload: Allows users to upload invoice files. 
1. Process invoice: Shows the status of invoice processing. 
1. Show Results:During the implementation process, several technical challenges were encountered including:  
     1. Handling different invoice formats and developing flexible extraction logic to handle different invoice layouts and designs. 
     2. Solution: Implement a modular extraction algorithm that can be easily adapted to different formats. 
     3. Ensure high OCR accuracy: Combine multiple OCR engines and adjust their settings to improve text recognition accuracy.
     4. Solution: Use pre-processing techniques such as image enhancement and noise reduction to improve OCR accuracy.
1. Handles multilingual data: Integrate reliable translation services and ensure accurate language detection.  Show the extracted data to the user. 
1. Download CSV:  Provides a download link to the CSV file containing the extracted data. 