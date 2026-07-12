=================================================
Azure Cloud Fundamentals and Data Pipeline Implementation using ADF
=================================================

Submitted by: Yashashree Jena
Internship: Data Engineering Intern
Company: Celebal Technologies

-------------------------------------------------
Objective:
-------------------------------------------------
To understand Azure cloud concepts and build a complete 
end-to-end data pipeline using Azure Storage Account 
and Azure Data Factory (ADF).

-------------------------------------------------
Steps Completed:
-------------------------------------------------
1. Created Resource Group: celebal-adf-project

2. Created Storage Account (celebaladfstorage01) and 
   Blob Container (csvdata); uploaded the Superstore 
   dataset (Sample - Superstore.csv)

3. Created Azure Data Factory: celebal-adf-pipeline01
   Explored the ADF UI (Author, Monitor, Manage)

4. Created a Linked Service (BlobStorageLinkedService) 
   to connect ADF with Blob Storage

5. Created Source Dataset (SourceCSVDataset) and 
   Destination Dataset (DestinationCSVDataset)

6. Added a Get Metadata activity to check whether 
   the source file exists (Field: Exists)

7. Built a Copy Data pipeline (CopyPipeline) to move 
   data from Blob Storage to a destination folder

8. Executed the pipeline using Debug mode -- both 
   activities (Get Metadata and Copy Data) completed 
   with status: Succeeded

9. Assigned IAM roles (Reader and Contributor) to the 
   Data Factory's managed identity on the Storage Account, 
   to allow access between ADF and Storage

-------------------------------------------------
Result:
-------------------------------------------------
The pipeline executed successfully. The CSV file was 
copied from the source container (csvdata) to the 
destination folder (output) within the same container.

-------------------------------------------------
Screenshots:
-------------------------------------------------
All supporting screenshots are provided in the 
"Screenshots" folder, numbered in the order of task 
completion (01 to 06).