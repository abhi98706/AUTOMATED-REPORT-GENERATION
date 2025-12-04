# AUTOMATED-REPORT-GENERATION

*COMPANY*: CODTECH IT SOLUTIONS

*NAME*: ABHIJIT DAS

*INTERN ID*: CT06DR1737

*DOMAIN*: PYTHON PROGRAMMING

*DURATION*: 6 WEEKS

*MENTOR*: NEELA SANTOSH

## DESCRIPTION

Creating a PDF from a text file using Python involves several simple but important steps. The entire process can be divided into four main parts: preparing the environment, understanding how text files work, using ReportLab’s tools, and finally generating the PDF document. Each step plays a specific role, and understanding them makes it much easier to write and modify your own PDF-generating programs.
## 1. Preparing the Environment
Before writing any code, you need a library that can generate PDF files. Python by itself cannot create PDFs, so we install an external package. In this case, we use ReportLab, one of the most powerful and popular PDF-generation libraries. Installing it is done through the command line using:

*pip install reportlab*

This installs all the modules needed to create PDF documents, layout text, apply styles, and automatically handle things like page margins and page breaks. Once installed, ReportLab becomes available for import inside your Python script.
## 2. Understanding the Input Text File
The input .txt file can contain anything—numbers, words, sentences, or even multiple paragraphs. When Python reads this file, it processes the content line by line. This means that each line in the text file becomes a separate piece of content that will later be added to the PDF.
For example, if your data.txt file contains:

*Hello world
This is a PDF test
12345*

Each line is treated individually. This makes it easy for the program to convert the file’s contents into separate paragraphs or blocks inside the PDF. The script simply removes extra whitespace and prepares the text for the next step: rendering it as a Paragraph.
## 3. ReportLab’s Document Structure
ReportLab structures PDF creation using a concept called Flowables. A flowable is any element that can be placed into a document, such as a paragraph, image, or table. These elements flow naturally onto the page, and if they run out of space on the current page, they automatically continue onto the next page. This eliminates the need for manually managing coordinates or page breaks.
To build the PDF, we start with:

*SimpleDocTemplate* — the container representing the PDF file to be generated.
*ParagraphA* — the basic text element that supports fonts, styles, wrapping, and alignment.
*Spacer* — a small blank space added between paragraphs to avoid them touching each other.
We also load default text styles using getSampleStyleSheet(), which provides simple predefined font and formatting options so we don’t have to create our own style definitions.
## 4. Building the PDF
Once the input file is read and each line is converted into a Paragraph, everything is stored inside a list called story. This list represents the entire content of the PDF in order. Finally, the code calls:

*doc.build(story)*

This command tells ReportLab to go through every element in the story list, place them onto the page with proper spacing, and create additional pages when needed. The final result is a clean, readable PDF file without manually adjusting coordinates.
## 5. Running the Script
After writing the code, running it is as simple as executing the Python file. The script reads the text file, processes the content, and produces a PDF named report.pdf (or any name you choose). The entire generation is automatic, efficient, and customizable.

## OUTPUT

<img width="237" height="243" alt="Image" src="https://github.com/user-attachments/assets/a59f0dde-0a74-4fe5-aefa-49f721207bf7" />

<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/8a7f8fda-e76d-45c1-a251-711e54c12ddf" />
