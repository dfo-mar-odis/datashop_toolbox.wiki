# Producing ODF files from Excel Spreadsheets for BBMP Data (1993-1998).

## Objective

To convert  Conductivity, Temperature and Depth (CTD) data stored in Excel (.xls) for Bedford Basin monitoring program (BBMP) files (1993–1998) into standardized Ocean Data Format (ODF) files by cleaning, organizing, and restructuring the datasets. The process aimed to group observations by sampling event, apply standardized parameter codes and metadata, and generate individual ODF files for each CTD cast to ensure consistent data formatting and facilitate future data processing and analysis.

### Step 1: Prepare the Working Environment

The Python conversion script provided by Jeff Jackson was saved within the same project folder used for the task, “Conversion of ODF Files to CSV Files in the CCHDO Exchange Format,” to ensure access to the required project dependencies. Alternatively, the required packages and supporting resources can be accessed through the datashop_toolbox repository: https://github.com/jeff-jackson-dfo/datashop_toolbox. The repository can be used to install the required dependencies and execute the conversion script. Before running the conversion script, the required packages were verified to ensure that they were correctly installed and available within the working environment. The xlrd package was required to read Excel (.xls) files, while the datashop_toolbox package provided the necessary functionality required to for process CTD data and generate standardized ODF files.

### Step 2: Run the Conversion Script

After the working environment was prepared, the conversion script was executed. The script processed the Excel files for each year (1993–1998), cleaned and organized the CTD data, grouped measurements according to individual sampling dates, assigned standardized parameter codes and associated metadata, and generated a separate ODF file for each CTD event. The output folder is predefined in the script, so the generated ODF files are automatically saved to the specified output directory.

### Step 3: Verify the Output

Upon successful completion of the conversion process, the generated ODF files were automatically saved to the folder predefined in the script. The output directory was then reviewed to confirm that the files were created successfully and that a separate ODF file was generated for each CTD event.
