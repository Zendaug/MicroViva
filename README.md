These are instructions for setting up the QR Micro Viva within a Qualtrics survey.

**You will need**: access to your Canvas unit and Qualtrics, plus three files: QRTemplate.csv, QR_Micro_Viva.qsf and QR Code Scores.xlsx.

Download the student list from Canvas
--

This list authenticates students in Qualtrics, so any QR token a student claims is linked to their credentials.
1.	In Canvas, open your teaching unit and go to **Course Analytics**.
2.	Click **Download** and extract students.csv from the downloaded .zip file.
3.	Open students.csv in Excel and create a new column called **Email**. A student's email address is their SIS Id plus @student.swin.edu.au. For example, if the SIS Id is in column L, use =L2&"@student.swin.edu.au" and fill it down. (Check which column holds "SIS Id" in your file.)
4.	Copy the Email column and **paste it as values** so the formulas become plain text.
5.	Delete every column except **Sortable name** and **Email**.
6.	Save as a CSV (e.g., Student List.csv).


Create the two contact lists in Qualtrics
--

You need two lists in Qualtrics' **Directories** section. One holds student credentials, and the other tracks each unique QR token.
Student list
1.	Go to **Directories**, click **Create a list**, and name it (e.g., "Students for MGT10000 HS1-2028").
2.	Choose **Upload a file** and upload your student CSV.
QR token list
1.	Go to **Directories**, click **Create a list**, and name it (e.g., "QR Codes for MGT10000 HS1-2028").
2.	Choose **Upload a file** and upload QRTemplate.csv. These placeholder records are used to generate the unique QR code links.

Set up the Micro Viva survey
--
1.	On the Qualtrics home page, click **Create a new project** and select **Survey**.
2.	Name your survey (e.g., "My Micro Viva").
3.	Under **How do you want to start your survey?**, select **Import a QSF file** and choose QR_Micro_Viva.qsf.
4.	Open **Survey Flow** and find the **Branch on Successful Authentication** block. Under **Authenticate Using Contact**, select your student list. Click Apply to save.
5.	Go to the **Distributions** tab and choose **Generate a trackable link** for each contact.
6.	In the **Generate Links** box, select your QR token list (not the student list). Set the expiry date to the end of semester, click **Generate Links**, and download the CSV of links.

Create the QR codes
--
1.	Go to https://tbednall.pythonanywhere.com, select the CSV of links, and click **Generate & download Word document**.
2.	Print the document and cut out the QR codes.
3.	Bring them to class and distribute them to students using your own criteria.

Grade the assignment
--
1.	When the assignment is complete (or you wish to provide the students with an interim score), download the survey responses from Qualtrics.
2.	In QR Code Scores.xlsx, replace the contents of the **QR Data** worksheet with the survey response data.
3.	In the **Settings** worksheet, adjust the following as needed: 
*	the maximum possible score
*	the maximum number of tokens a student can earn per week
*	the score associated with each token count
*	the feedback shown to students
*	Avg Score Calculated Over # Weeks: the final mark is the average of each student's top-scoring weeks, and this sets how many weeks are counted
4.	In the **Students** worksheet, enter the start date of each week of the semester. The spreadsheet uses these dates to count the tokens claimed in each week.
5.	Fill the formulas down to cover all students, then make any manual adjustments (e.g., capping contributions per week).
6.	Upload the final total score and the associated comments to Canvas (columns AA and AB).
