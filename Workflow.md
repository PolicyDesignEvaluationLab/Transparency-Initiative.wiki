At PDEL, our workflow is designed to meet the above goals, while allowing for flexibility based on the project's unique data and code. Note that this process is based mostly on experiences working with project files stored locally or in Dropbox without version control software (the current setup used by a majority of our PIs). However, many of the following steps would be faster, easier, or unnecessary with platforms like Open Science Framework OSF or Git, and we encourage researchers to make the switch for future projects!

## 1. Setup a separate folder for the replication files:
Good replication files will contain all the materials that are necessary reproduce the study results---including data merging, cleaning, and analysis---with few extraneous files. Rather than copying or cleaning out existing directories, we've found it best to create a new, clean folder, and then add to it only those files needed for replication. This helps preserve the original data and code and avoid extraneous material. This folder can be organized in a number of ways appropriate to type and number of files you will have, but the structure should be clear and logical. A simple template can be downloaded here <need to add example folder to wiki>.

- Create a new (empty!) replication folder (e.g., "RCT_replication_files"), within your project directory. [Note: if you're using Dropbox, see here for more tips on sharing folders with RAs in a way that protects PII data.]
- Create subfolders such as "/code", "/data_clean", "/data_raw", "/output", and "/extra".
- Add a "readme.txt" file, and as you go through the workflow below, document each file in the replication folder (ideally including its function and source), along with other info such as system and software requirements.

## 2. Initial replication:
Identify the source of any problems in the code is easiest if you do the replication iteratively, beginning with the original code and data---if you clean and restructure documents before replication, it's hard to know if any errors come from the original code or from your edits. I find that it's easiest to start with the final analysis and work your way backwards in the code through the cleaning and merging processes. In each case, the original code and data files are COPIED (not moved) into the replication folder. Absent a version control system, this is the best way to protect the original work.

- Check analysis:
    - Copy the original analysis script(s) into RCT_replication_files/code
    - Copy the dataset(s) used for analysis into RCT_replication_files/data_clean
    - Run code without making changes except for pointing the working directory to your new replication folder
    - Fix any bugs in the code and address any discrepancies with the paper's results
- Check data merge/cleaning:
    - If they are separate from the analysis scrript, copy the original merge/cleaning script(s) into RCT_replication_files/code
    - Copy the dataset(s) used for merging/cleaning into RCT_replication_files/data
    - Run code without making changes except for pointing the working directory to your new replication folder
    - Run the analysis file debugged above on the newly created data file
    - If you get different results than step #1, there is a problem with the merging/cleaning code

## 3. Clean and curate:

Once the original code has been cleaned and debugged, it's time to improve legibility and organization. If you've developed your files with public consumption in mind from the beginning, this process should go quickly. Other resources---see here or here[1]---give a more thorough set of coding best practices, but basic steps include:

- Anonymize data (if not already done):
    - Ensure that no PII is included in datasets that will be public, including name, email, phone number, etc.
    - Ensure that individuals are not identifiable based on a combination of other attributes (e.g., if you're surveying teachers and there is only one female, third-grade teacher aged 50-59 at a particular school, she is not anonymous in your data)
    - Move the anonymization process as early as feasible in the data merging/cleaning process, so that as much as possible of the data manipulation process can be made public
    - Even though the PII data cannot be shared, do include any code that manipulates this restricted data for transparency as long as the code itself doesn't compromise anonymity (e.g., censor code that sets the seed for a random draw to generate new ID numbers and could be used to reverse anonymization)
- Organize and format scripts:
    - Create separate scripts for analysis and merging/cleaning code
    - Move exploratory analysis or those not used in the paper to the end of the analysis file---preserving these is good for posterity, but it shouldn't obscure the main results
    - Add headers, including the paper and author's names, date and creator of code, the input files that the code requires, and the output files that it generates (template included in our example replication folder <add link>)
    - Format scripts so they're easily readable (e.g., indent code, standardize comment syntax)
- Document and annotate code:
    - Clearly label code that generates the tables and figures that appear in the paper
    - Keep output commands for papers and figures in the paper and appendix, as long as they all go to the "outputs" folder you've created, and comment-out output commands for tables and figures tables not used in the paper
    - Give output objects sensible names like "table1"
    - Add comments when needed to improve reader understanding; remove comments that are unhelpful (or embarrassing!)
    - Label variables and values in Stata
- Document folder contents:
    - Include codebook where necessary
    - Update the readme file as needed

## 4. Final replication:
Now that you have cleaned and reorganized script files, rerun the entire process---including data merging, cleaning and analysis---to make sure the results are consistent. Once discrepancies are addressed, the files are ready to send!