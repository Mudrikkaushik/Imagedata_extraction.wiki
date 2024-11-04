# 2.1 Overview

An overview of current studies and technological advancements in the fields of invoice data extraction, optical character recognition (OCR), natural language processing (NLP), and multilingual data handling is given in the literature review chapter. The approaches and tools that have been created to overcome the difficulties of extracting data from invoices—especially in a multilingual context—are covered in this chapter. The objective is to ascertain the advantages and disadvantages of existing methodologies and how they contribute to the advancement of our invoice extractor which is multilingual.

# 2.2 Data Extraction from Invoices

In many firms, automating the process of extracting important data from invoices is a crucial step in the invoice data extraction process. Fields like the invoice number, date, total amount, vendor information, and line items are the main focus. To do this, several strategies have been put forth, such as rule-based systems, machine-learning models, and template-based solutions.

## 2.2.1 Methods Based on Templates

Template-based approaches use pre-made templates to get data out of invoices. These techniques function best when the invoices have a standard format. They have trouble, though, with bills that have different layouts and styles. Among the notable works are:
1.     Algorithms for Template Matching: These algorithms compare pre-made templates with the invoice's structure and extract data according to the template placements.
2.     Cons: Limited adaptability, expensive template upkeep, and subpar results with a variety of invoice formats.

## 2.2.2 Models for Machine Learning

Because machine learning models can learn from data and adapt to varied forms, they are being utilized more and more for the extraction of invoice data.
1.   Supervised Learning Models: To identify and extract particular fields, these models are trained on labeled invoice data. Neural networks, Random Forests, and Support Vector Machines (SVM) are examples of common algorithms.
2.   Deep Learning Models: Convolutional and recurrent neural networks, two types of deep learning approaches, have demonstrated promising results in processing intricate invoice patterns and reliably retrieving information.
3.   Limitations: computationally demanding, needs a lot of labeled training data, and might not work well with invoice types that haven't been seen before.

## 2.2.3 Systems Based on Rules

Rule-based systems retrieve data from invoices according to a predetermined set of rules. OCR technology is frequently used in conjunction with these systems to recognize and extract text based on particular patterns or keywords.
1.     Heuristic rules, decision trees, and regular expressions are a few examples.
2.     Limitations include limited scalability, expensive maintenance requirements for rule updates, and challenges managing a variety of invoice types.

# 2.3 Recognition of Optical Characters (OCR)

OCR technology turns scanned invoice images into machine-readable text, making it essential to extracting invoice data. Numerous OCR engines exist, each with advantages and disadvantages.

## 2.3.1 OCR engines for commerce

Google Cloud Vision OCR is renowned for its excellent accuracy and multilingual support. To increase recognition rates, it makes use of machine learning models.
1.     ABBYY FineReader: Supports a large number of languages and document types and has strong OCR capabilities with excellent precision.
2.     Google created Tesseract OCR, an open-source OCR engine. For printed language, it offers good accuracy; however, it might not work well for handwritten or badly scanned materials.

## 2.3.2 OCR Engines Available for Free

1.     Tesseract OCR: Because of its large community support and open-source nature, it is widely used. Its accuracy for a range of languages is respectable, but it needs to be adjusted for best results.
2.     Another open-source OCR program for high-performance OCR on scanned documents is called OCRopus.

## 2.3.3 Limitations of OCR Accuracy Issues: 

1.     Document quality, typeface changes, and text alignment are a few examples of the issues that can affect OCR accuracy.
2.     Language Support: Certain languages, particularly those with intricate scripts, are only partially supported by some OCR engines.

# 2.4 NLP, or natural language processing

NLP is essential for deciphering and processing the text that has been taken out of invoices. Multilingual invoice extraction requires the use of techniques like machine translation, named entity recognition (NER), and language identification.

## 2.4.1 Identification of Named Entities (NER)

Entities in the extracted text, such as dates, amounts, and vendor names, must be recognized and categorized using NER. Well-liked NER instruments consist of:
1.     An NLP package called spaCy provides trained models for multilingual entity recognition.
2.     Stanford NER: A well-known NER program that supports custom model training for other languages and has good accuracy for English text.

## 2.4.2 Parse Recognition

The technique of determining the language of the retrieved text is known as language detection. Choosing the right translation and processing tools requires careful consideration of this phase.
1.     Over 90 languages are supported by the lightweight language identification program Langid.py.
2.     Google Cloud Translation API: Offers translation services in addition to language recognition.

## 2.4.3 Machine Translation

Text retrieved from several languages is translated into a common language for processing by machine translation.
1.     Google Translate is a popular tool due to its wide language coverage and accurate translations.
2.     Another well-known translation service with competitive accuracy and language coverage is Microsoft Translator.

# 2.5 Handling Multilingual Data

Text normalization, translation quality, and character encoding are some of the difficulties associated with handling multilingual data. To guarantee precise and consistent data extraction across several languages, effective procedures are required.

## 2.5.1 Encoding of Characters

To prevent data corruption and guarantee that the retrieved text is accurately understood, character encoding must be handled properly. Common encoding standards include ISO-8859-1 and UTF-8.

## 2.5.2 Normalization of Text

Text normalization is the process of putting text into a common format so that processing can be done consistently. This involves doing things like changing text to lowercase, eliminating diacritical marks, and standardizing date and number formats.

## 2.5.3 Quality of Translation

Ensuring reliable data extraction requires high-quality translations. This can be accomplished by choosing trustworthy translation providers and consistently assessing and enhancing translation accuracy.

# 2.6 Synopsis

The literature study outlines the many methods and tools used for multilingual data management, OCR, NLP, and invoice data extraction. Rule-based systems and template-based approaches are straightforward, but they are not flexible or scalable. While deep learning and machine learning models are more accurate and adaptable, they need a large amount of training data. Even with its drawbacks, OCR technology is still a mainstay of text extraction, and advancements in the field are constantly improving its functionality. Processing multilingual data requires the use of natural language processing (NLP) techniques such as machine translation, NER, and language detection. By comprehending the advantages and disadvantages of these techniques, we can create a multilingual invoice extractor that is more efficient and addresses the issues raised by the literature.
The development of our project is guided by this thorough review, which helps us choose the right tools and techniques to accomplish our goals of accurately and effectively extracting multilingual invoice data.