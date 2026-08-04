## Merging  and Processing netCDF file using R.  
                                                                            
Four separate R scripts were executed, each designed to perform a specific data-processing task. These workflows included merging multiple TSG (Thermosalinograph) NetCDF (Network Common Data Form) files, processing SURFMET (Surface Meteorological) data, processing GPS (Global Positioning System) data, and synchronizing the processed datasets into a single integrated underway dataset. All R scripts used for these processes are stored in the following directory:  

R:\Science\BIODataSvc\IN\JC291\Scripts\

Before running the scripts in R, the required directory structure must be established, including the creation of a working directory and a data directory. The working directory serves as the main location for storing the generated output files, while the data directory contains subfolders designated for the processed datasets produced by each workflow (e.g., TSG, SURFMET , and GPS Data). Establishing these directories prior to script execution ensures that the scripts can correctly access input files and save the processed outputs in their designated locations.

### 1. Merging JC291 Thermosalinograph (TSG) Data.

#### Objective

To merge all JC291 TSG netCDF files into a single dataset and save the merged output as an .rda file.

##### Step 1: Locate the TSG Data.

The JC291 TSG data are available in two formats on the shared network drive:  
• netCDF: ...\Ship_Systems\Data\TechSAS\NetCDF\TSG  
• CSV: ...\Ship_Systems\Data\TechSAS\NMEA\sbe45

##### Step 2: Update the Directory Paths.

Open R, load the script, and update the input and output directory paths before running the workflow.   
• The mission directory was set to the location containing the JC291 TSG netCDF files:  
`R:/Science/BIODataSvc/SRC/2020s/2026/JC291/`  

• The working directory was set to the local folder where the processed output files would be saved. For this task, the working directory was configured as:  
`C:/Users/Name/Documents/output/`

Configuring these directories before execution ensured that the script could locate the input files and save the processed output to the appropriate location.

##### Step 3: Run the Script

After the input data and directory paths were verified, the script was executed. During processing, all .TSG netCDF files in the mission directory were read, the mission time values were converted to standard UTC (Coordinated Universal Time) date and time, the required variables (salinity, hull temperature, remote temperature, and conductivity) were extracted, and the data from all files were merged into a single dataset.

##### Step 4: Save the Output

Upon completion of the processing, the merged dataset was then saved as tsg_all_JC291.rda in the specified working directory. The output file contains the complete JC291 TSG dataset. 

### 2. Processing and Merging JC291 SURFMET Data

#### Objective

To process and merge all JC291 SURFMET netCDF files into a single calibrated dataset and save the processed output as an .rda file.

##### Step 1: Locate the SURFMET Data.  

The SURFMET netCDF files for the JC291 mission were first located on the shared network drive. These files contain the raw sensor measurements collected during the cruise.  
• netCDF files: ...\Ship_Systems\Data\TechSAS\NetCDF\SURFMETV3
• CSV files: ...\Ship_Systems\Data\TechSAS\NetCDF\SURFMETV3

##### Step 2: Update the Directory Paths  

Before running the script, the input and output directory paths must be updated.  
• The mission directory should be set to the location containing the JC291 SURFMET netCDF files. For example:  
`mission_dir <- "R:/Science/BIODataSvc/SRC/2020s/2026/JC291/"`

• The working directory should be set to the location where the processed output will be saved. For example:  
`working_dir <- "C:/Users/Name/Documents/output/"`

Updating these paths ensures that the script can locate the input files and save the processed output to the correct directory.

##### Step 3: Run the Script  

Once the script is executed, it automatically:  
• Reads all SURFMET netCDF files in the mission directory.  
• Converts the recorded time values to standard UTC date and time.  
• Extracts the chlorophyll fluorescence, transmissometer, and flow-rate measurements.  
• Merges the data from all files into a single dataset.

##### Step 4: Save the Output

The processed and calibrated dataset was saved as surf_all_JC291.rda in the specified working directory. This output file contains the complete merged JC291 SURFMET dataset.

### 3. Processing and Merging JC291 GPS Data

#### Objective

To process and merge the POSMV GPS (Position and Orientation System for Marine Vessels Global positioning system) netCDF files from the JC291 mission into a single dataset and save the processed data as an .rda file.

##### Step 1: Locate the GPS Data

Locate the POSMV GPS netCDF files for the JC291 mission on the shared network drive. These files contained the vessel's GPS positioning data collected during the mission.

`netCDF: ...\Ship_Systems\Data\TechSAS\NetCDF\ GPS`  
`csv: ... \Ship_Systems\Data\TechSAS\ NMEA\mvpos-`  

##### Step 2: Update the Directory Paths

Before running the script, update the input and output directory paths.  
• The mission directory was set to the location containing the JC291 GPS netCDF files and in this case was:  
`mission_dir <- "R:/Science/BIODataSvc/SRC/2020s/2026/JC291/"`  

• The working directory was set to the location where the processed output would be saved and for this task my working directory was set to:  
`working_dir <- "C:/Users/Name/Documents/output/"`  

Updating these paths ensures that the script can locate the input files and save the processed output to the correct directory.

##### Step 3: Run the Script

The script automatically located all GPS netCDF files containing  POSMV_GPS, read each file individually, converted the recorded time values into standard UTC date and time, extracted the latitude, longitude, and ground speed measurements, and added the name of the original source file to each record.

##### Step 4: Merge, Sort, and Save the Output

After all GPS files had been processed, the extracted data were merged into a single dataset and sorted chronologically using the datetime field to create a continuous GPS record for the entire JC291 mission. The final dataset was saved as gps_all_JC291.rda in the specified working directory.

### 4. Joining and Visualizing JC291 Underway Data

#### Objective

To synchronize the processed JC291 TSG, SURFMET, and GPS datasets using a common timestamp, merge them into a single integrated underway dataset, and export the combined dataset as a CSV file.

##### Step 1: Load the Processed Datasets

Create a  data directory and load the three processed .rda datasets generated from the previous workflows:
> Load RDA data:
```
data_dir <- "C:/Users/Name/Documents/Data"
load(paste(data_dir, 'tsg_all_JC291.rda', sep = '/'))
load(paste(data_dir, 'surf_all_JC291.rda', sep = '/'))
load(paste(data_dir, 'gps_all_JC291.rda', sep = '/'))
```

These datasets served as the input for creating the final collated underway dataset.

##### Step 2: Run the Script

After loading the datasets, run the R script to prepare them for merging. During execution, the script checked the number of records in each dataset and identified any duplicate timestamps. It then synchronized the datasets by rounding the timestamps to the nearest second, ensuring that observations from the TSG, SURFMET, and GPS datasets could be accurately matched using a common datetime value.

##### Step 3: Merge and Export the Combined Dataset

Once the datasets had been synchronized, the script merged the TSG, SURFMET, and GPS datasets using the rounded datetime field, with the TSG dataset serving as the primary dataset. This produced a single collated underway dataset containing synchronized measurements from all three systems. The merged dataset was then exported as JC291_CollatedUnderwayData.csv. 
