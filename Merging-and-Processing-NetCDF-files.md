## Introduction 

Four separate R scripts were executed, each designed to perform a specific data-processing task. These workflows included merging multiple TSG (Thermosalinograph) NetCDF (Network Common Data Form) files, processing SURFMET (Surface Meteorological) data, processing GPS (Global Positioning System) data, and synchronizing the processed datasets into a single integrated underway dataset. The R script associated with each task is provided within the corresponding task section, allowing the processing steps and scripts used for each workflow to be reviewed together. The scripts are also stored in the following directory: 
R:\Science\BIODataSvc\IN\JC291\Scripts\

Before running the scripts in R, the required directory structure must be established, including the creation of a working directory and a data directory. The working directory serves as the main location for storing the generated output files, while the data directory contains subfolders designated for the processed datasets produced by each workflow (e.g., TSG, SURFMET, and GPS Data). Establishing these directories prior to script execution ensures that the scripts can correctly access input files and save the processed outputs in their designated locations. Each step has its own specific objective.

## Purpose 

The goal of this task is to produce consolidated datasets for Thermosalinograph (TSG), Surface Meteorological (SURFMET), and Global Positioning System (GPS) data for archiving and future use. The processed datasets are reviewed to ensure that they are complete, properly structured, and consistently organized before being archived

## 1. Merging JC291 Thermosalinograph (TSG) Data.

### Objective

To merge all JC291 TSG netCDF files into a single dataset and save the merged output as an .rda file.

### Step 1: Locate the TSG Data.

The JC291 TSG data are available in two formats on the shared network drive:  
• netCDF: ...\Ship_Systems\Data\TechSAS\NetCDF\TSG  
• CSV: ...\Ship_Systems\Data\TechSAS\NMEA\sbe45

### Step 2: Update the Directory Paths.

Open R, load the script, and update the input and output directory paths before running the workflow.   
• The mission directory was set to the location containing the JC291 TSG netCDF files:  
`R:/Science/BIODataSvc/SRC/2020s/2026/JC291/`  

• The working directory was set to the local folder where the processed output files would be saved. For this task, the working directory was configured as:  
`C:/Users/Name/Documents/output/`

Configuring these directories before execution ensured that the script could locate the input files and save the processed output to the appropriate location.

### Step 3: Run the Script

After the input data and directory paths were verified, the script was executed. During processing, all .TSG netCDF files in the mission directory were read, the mission time values were converted to standard UTC (Coordinated Universal Time) date and time, the required variables (salinity, hull temperature, remote temperature, and conductivity) were extracted, and the data from all files were merged into a single dataset.

### Step 4: Save the Output

Upon completion of the processing, the merged dataset was then saved as tsg_all_JC291.rda in the specified working directory. The output file contains the complete JC291 TSG dataset. 

## R Scripts:  
### 1_JC291_ShipTSGData.R  
```R
library(ncdf4)
library(dplyr)
library(purrr)
library(lubridate)
library(readr)


################
##### TSG ######
################

# The TSG data from the JC291 mission can be found in the following formats:

# netCDF: \\ent.dfo-mpo.ca\ATLShares\Science\BIODataSvc\SRC\2020s\2026\JC291\Ship_Systems\Data\TechSAS\NetCDF\TSG
# csv: \\ent.dfo-mpo.ca\ATLShares\Science\BIODataSvc\SRC\2020s\2026\JC291\Ship_Systems\Data\TechSAS\NMEA\sbe45

# Let's work with the netcdf version.

working_dir <- "C:/DFO-MPO/DEV/AtSea/JC291/"
output_dir <- file.path(working_dir,"output")
mission_dir <- "Z:/IN/JC291/"
# mission_dir <- "R:/Science/BIODataSvc/SRC/2020s/2026/JC291/"

# Test to look at attributes of first file:
nc1 <- nc_open(paste0(mission_dir, "Ship_Systems/Data/TechSAS/NetCDF/TSG/20260521-180946-SBE45-SBE45.TSG")) #note that the size for the time field is 0.
print(nc1)
names(nc1$var)

# Collate all of them:
tsg_dir <- paste0(mission_dir, "/Ship_Systems/Data/TechSAS/NetCDF/TSG")

# Read in TSG files, which are netCDF files:
tsg_files <- list.files(path = tsg_dir, pattern = "\\.TSG$", full.names = TRUE)

# Create function to open files, read in data variables and time, and store in a dataframe
read_tsg <- function(file) {
  
  nc <- nc_open(file)
  on.exit(nc_close(nc))
  
  # Time is stored as a dimension in these files
  time_raw <- ncvar_get(nc, "time")
  time_units <- ncatt_get(nc, "time", "units")$value
    
  # Time = "days since 1899-12-30 00:00:00 UTC"
  time_origin <- sub(".*since ", "", time_units)
  time_origin <- sub(" UTC", "", time_origin)
  
  datetime <- as.POSIXct(time_raw * 86400, origin = time_origin, tz = "UTC")
  
  # Extract variables of interest and collate into data table:
  salin  <- ncvar_get(nc, "salin")
  temp_r  <- ncvar_get(nc, "temp_r")
  temp_h <- ncvar_get(nc, "temp_h")
  cond <- ncvar_get(nc, "cond")
  
  tibble(datetime = datetime,
         temp_SBE45 = as.numeric(temp_h),
         salinity = as.numeric(salin),
         temp_remote = as.numeric(temp_r),
         conductivity = as.numeric(cond),
         source_file = basename(file))
}

tsg_all <- map_dfr(tsg_files, read_tsg) %>%
  arrange(datetime)

#### Store tsg_all as an RDA file:

data_dir <- paste0(working_dir, "/TSGData")

if(!dir.exists(data_dir)){
  dir.create(data_dir, recursive = TRUE)
}

#save(tsg_all, file = paste(all_jc291.rda, sep = '/'))
test = 22
save(tsg_all, file="test.txt")
print(tsg_all)
```


## 2. Processing and Merging JC291 SURFMET Data

## Objective

To process and merge all JC291 SURFMET netCDF files into a single calibrated dataset and save the processed output as an .rda file.

## Step 1: Locate the SURFMET Data.  

The SURFMET netCDF files for the JC291 mission were first located on the shared network drive. These files contain the raw sensor measurements collected during the cruise.  
• netCDF files: ...\Ship_Systems\Data\TechSAS\NetCDF\SURFMETV3
• CSV files: ...\Ship_Systems\Data\TechSAS\NetCDF\SURFMETV3

## Step 2: Update the Directory Paths  

Before running the script, the input and output directory paths must be updated.  
• The mission directory should be set to the location containing the JC291 SURFMET netCDF files. For example:  
`mission_dir <- "R:/Science/BIODataSvc/SRC/2020s/2026/JC291/"`

• The working directory should be set to the location where the processed output will be saved. For example:  
`working_dir <- "C:/Users/Name/Documents/output/"`

Updating these paths ensures that the script can locate the input files and save the processed output to the correct directory.

## Step 3: Run the Script  

Once the script is executed, it automatically:  
• Reads all SURFMET netCDF files in the mission directory.  
• Converts the recorded time values to standard UTC date and time.  
• Extracts the chlorophyll fluorescence, transmissometer, and flow-rate measurements.  
• Merges the data from all files into a single dataset.

## Step 4: Save the Output

The processed and calibrated dataset was saved as surf_all_JC291.rda in the specified working directory. This output file contains the complete merged JC291 SURFMET dataset.

## R Scripts:
### 2_JC291_ShipSURFMETData.R  
```R

library(ncdf4)
library(dplyr)
library(purrr)
library(lubridate)
library(readr)

####################
##### SURFMET ######
####################

# The SURFMET data from the JC291 mission can be found in the following formats:

# netCDF: \\ent.dfo-mpo.ca\ATLShares\Science\BIODataSvc\SRC\2020s\2026\JC291\Ship_Systems\Data\TechSAS\NetCDF\SURFMETV3
# csv: \\ent.dfo-mpo.ca\ATLShares\Science\BIODataSvc\SRC\2020s\2026\JC291\Ship_Systems\Data\TechSAS\NMEA\surfm

# Let's work with the netcdf version.

working_dir <- "C:/Users/Erhunmwunsees/Documents/output/"
#working_dir <- "C:/DFO-MPO/DEV/AtSea/JC291/"
mission_dir <- "R:/Science/BIODataSvc/IN/JC291/"
# mission_dir <- "R:/Science/BIODataSvc/SRC/2020s/2026/JC291/"                                                                                                                                                  


# Test to look at attributes of first file:
nc2 <- nc_open(paste0(mission_dir, "Ship_Systems/Data/TechSAS/NetCDF/SURFMETV3/20260520-180049-Surf-SURFMETv3.SURFMETv3")) #Surf has the chl fluorescence, flow rate, and transmissometer
print(nc2)
names(nc2$var)


#surf_dir <- "R:/SRC/2020s/2026/JC291/Ship_Systems/Data/TechSAS/NetCDF/NAMES"
surf_dir <- "/Ship_Systems/Data/TechSAS/NetCDF/SURFMETV3"

# Create function to open files, read in data variables and time, and store in dataframe
surf_files <- list.files(path = surf_dir, pattern = "Surf.*SURFMETv3\\.SURFMETv3$", full.names = TRUE)  

read_surf <- function(file) {
  
  nc <- nc_open(file)
  on.exit(nc_close(nc))
  
  # Time is stored as a dimension in these files
  time_raw <- ncvar_get(nc, "time")
  time_units <- ncatt_get(nc, "time", "units")$value
  
  
  # Time = "days since 1899-12-30 00:00:00 UTC"
  time_origin <- sub(".*since ", "", time_units)
  time_origin <- sub(" UTC", "", time_origin)
  
  datetime <- as.POSIXct(time_raw * 86400, origin = time_origin, tz = "UTC")
  
  # Extract variables of interest and collate into data table:
  fluo  <- ncvar_get(nc, "fluo")
  flow  <- ncvar_get(nc, "flow")
  trans <- ncvar_get(nc, "trans")
  
  tibble(datetime = datetime,
    chl_fluo = as.numeric(fluo),
    transmissometer = as.numeric(trans),
    flow_rate = as.numeric(flow),
    source_file = basename(file))
}

surf_all <- map_dfr(surf_files, read_surf) %>%
  arrange(datetime)



### Checking the netCDF metadata, you can see that the units of fluo and transmissometer data are in Volts. 
# Convert to engineering units:

# Chlorophyll

# Chl (μg/L) = Scale Factor × (Output in Volts − Dark Output or Blank):

# Scale factor of WetStar Chl sensor 1526 is 16.1 μg/L/V. Apply equation:
surf_all$chl_fluo_ug_L <- 16.1 * (surf_all$chl_fluo - 0.061)


# Beam Transmittance:

# Tr = (Vsig - Vdark) / (Vref - Vdark)

# Calibration sheet coefficients:
Vdark = 0.004 #Volts
Vref = 4.699  #Volts
pathlength = 0.25 #metres

surf_all$beam_trans <- (surf_all$transmissometer - Vdark) / (Vref - Vdark)
surf_all$beam_trans_percent <- surf_all$beam_trans * 100


# Beam Attenuation: 

# c = -1/x * ln (Tr)

surf_all$beam_atten <- -(1/pathlength) * log(surf_all$beam_trans)  #log = ln




#### Store surf_all as an RDA file:

#data_dir <- "C:/AZMP/6_REQUESTS/2026/JC291_ShipTSGData/Data" #Create a folder called Data within the data_dir

data_dir <- paste0(working_dir, "/SURFMETDATA")
if(!dir.exists(data_dir)){
  dir.create(data_dir, recursive = TRUE)
}

save(surf_all, file = paste(data_dir, 'surf_all_JC291.rda', sep = '/'))

```


## 3. Processing and Merging JC291 GPS Data

## Objective

To process and merge the POSMV GPS (Position and Orientation System for Marine Vessels Global positioning system) netCDF files from the JC291 mission into a single dataset and save the processed data as an .rda file.

## Step 1: Locate the GPS Data

Locate the POSMV GPS netCDF files for the JC291 mission on the shared network drive. These files contained the vessel's GPS positioning data collected during the mission.

`netCDF: ...\Ship_Systems\Data\TechSAS\NetCDF\ GPS`  
`csv: ... \Ship_Systems\Data\TechSAS\ NMEA\mvpos-`  

## Step 2: Update the Directory Paths

Before running the script, update the input and output directory paths.  
• The mission directory was set to the location containing the JC291 GPS netCDF files and in this case was:  
`mission_dir <- "R:/Science/BIODataSvc/SRC/2020s/2026/JC291/"`  

• The working directory was set to the location where the processed output would be saved and for this task my working directory was set to:  
`working_dir <- "C:/Users/Name/Documents/output/"`  

Updating these paths ensures that the script can locate the input files and save the processed output to the correct directory.

## Step 3: Run the Script

The script automatically located all GPS netCDF files containing  POSMV_GPS, read each file individually, converted the recorded time values into standard UTC date and time, extracted the latitude, longitude, and ground speed measurements, and added the name of the original source file to each record.

## Step 4: Merge, Sort, and Save the Output

After all GPS files had been processed, the extracted data were merged into a single dataset and sorted chronologically using the datetime field to create a continuous GPS record for the entire JC291 mission. The final dataset was saved as gps_all_JC291.rda in the specified working directory.

## R Scripts:
### 3_JC291_ShipGPSData.R  
```R

library(ncdf4)
library(dplyr)
library(purrr)
library(lubridate)
library(readr)

################
##### GPS ######
################

 # The James Cook's primary GNSS positioning system and the NOC recommends to use is posMV. The posMV files can be 
 # found in the two following formats:

 # netCDF: \\ent.dfo-mpo.ca\ATLShares\Science\BIODataSvc\SRC\2020s\2026\JC291\Ship_Systems\Data\TechSAS\NetCDF\GPS
 # csv: \\ent.dfo-mpo.ca\ATLShares\Science\BIODataSvc\SRC\2020s\2026\JC291\Ship_Systems\Data\TechSAS\NMEA\mvpos

 # The netCDF file naming convention you want to pull is 20260421-213038-position-POSMV_GPS.
 # Let's work with the netcdf version.


# Test to look at attributes of first file:
nc3 <- nc_open("R:/Science/BIODataSvc/SRC/2020s/2026/JC291/Ship_Systems/Data/TechSAS/NetCDF/GPS/20260520-180049-position-POSMV_GPS.gps") 
print(nc3)
names(nc3$var)


gps_dir <- "R:/Science/BIODataSvc/SRC/2020s/2026/JC291/Ship_Systems/Data/TechSAS/NetCDF/GPS"

# Read in GPS files, which are ASCII CSV-style text, not netCDF files:
gps_files <- list.files(path = gps_dir, pattern = "position-POSMV_GPS.gps$", full.names = TRUE, ignore.case = TRUE)


# Create function to open files, read in data variables and time, and store in dataframe
read_gps <- function(file) {
  
  nc <- nc_open(file)
  on.exit(nc_close(nc))
  
  # Time is stored as a dimension in these files
  time_raw <- ncvar_get(nc, "time")
  time_units <- ncatt_get(nc, "time", "units")$value
  
  # "days since 1899-12-30 00:00:00 UTC"
  time_origin <- sub(".*since ", "", time_units)
  time_origin <- sub(" UTC", "", time_origin)
  
  datetime <- as.POSIXct(time_raw * 86400, origin = time_origin, tz = "UTC")
  
# Extract variables of interest and collate into data table:
  lat  <- ncvar_get(nc, "lat")
  long  <- ncvar_get(nc, "long")
  gndspeed <- ncvar_get(nc, "gndspeed")
  
  tibble(datetime = datetime,
         lat = as.numeric(lat),
         long = as.numeric(long),
         gndspeed = as.numeric(gndspeed),
         source_file = basename(file))
}

gps_all <- map_dfr(gps_files, read_gps) %>%
  arrange(datetime)

#### Store gps_all as an RDA file:

#data_dir <- "C:/AZMP/6_REQUESTS/2026/JC291_ShipTSGData/Data" #Create a folder called Data within the data_dir

data_dir <- paste0(working_dir, "/GPSDATA")
if(!dir.exists(data_dir)){
  dir.create(data_dir, recursive = TRUE)
}

save(gps_all, file = paste(data_dir, 'gps_all_JC291.rda', sep = '/'))

```


## 4. Joining and Visualizing JC291 Underway Data

## Objective

To synchronize the processed JC291 TSG, SURFMET, and GPS datasets using a common timestamp, merge them into a single integrated underway dataset, and export the combined dataset as a CSV file.

## Step 1: Load the Processed Datasets

Create a  data directory and load the three processed .rda datasets generated from the previous workflows:
> Load RDA data:
```
data_dir <- "C:/Users/Name/Documents/Data"
load(paste(data_dir, 'tsg_all_JC291.rda', sep = '/'))
load(paste(data_dir, 'surf_all_JC291.rda', sep = '/'))
load(paste(data_dir, 'gps_all_JC291.rda', sep = '/'))
```

These datasets served as the input for creating the final collated underway dataset.

## Step 2: Run the Script

After loading the datasets, run the R script to prepare them for merging. During execution, the script checked the number of records in each dataset and identified any duplicate timestamps. It then synchronized the datasets by rounding the timestamps to the nearest second, ensuring that observations from the TSG, SURFMET, and GPS datasets could be accurately matched using a common datetime value.

## Step 3: Merge and Export the Combined Dataset

Once the datasets had been synchronized, the script merged the TSG, SURFMET, and GPS datasets using the rounded datetime field, with the TSG dataset serving as the primary dataset. This produced a single collated underway dataset containing synchronized measurements from all three systems. The merged dataset was then exported as JC291_CollatedUnderwayData.csv. 


## R Scripts:
## 4_JC291_Join_and_plot.R
```R
# Read in RRS James Cook TSG and NMEA data (netCDF files) from JC290

library(ncdf4)
library(dplyr)
library(purrr)
library(lubridate)
library(readr)
library(oce)
library(ocedata)


########################
##### JOIN & PLOT ######
########################

# Load RDA data:

data_dir <- "C:/Users/Erhunmwunsees/Documents/Data"

load(paste(data_dir, 'tsg_all_JC291.rda', sep = '/'))
load(paste(data_dir, 'surf_all_JC291.rda', sep = '/'))
load(paste(data_dir, 'gps_all_JC291.rda', sep = '/'))


nrow(tsg_all) #993311
nrow(surf_all) #1082249
nrow(gps_all) #1085198


# Check for duplicates in date_time field: 
tsg_all[duplicated(tsg_all$datetime), ]    #1 duplicate
surf_all[duplicated(surf_all$datetime), ] #0 duplicates
gps_all[duplicated(gps_all$datetime), ]  #0 duplicates


# Prepare data to join. Take average of variables in tsg_all, and select first source file of duplicate record:
tsg_all2 <- tsg_all %>%
  group_by(datetime) %>%
  dplyr::summarise(temp_SBE45 = mean(temp_SBE45, na.rm = TRUE), salinity = mean(salinity, na.rm = TRUE), 
                   temp_remote = mean(temp_remote, na.rm = TRUE), conductivity = mean(conductivity, na.rm = TRUE),
                   source_file = first(source_file), .groups = "drop")

nrow(tsg_all2) #993310. One less than original, which is perfect.

# Now join all 3 datasets:
tsg_surf_gps <- tsg_all2 %>%
  left_join(surf_all, by = "datetime") %>%
  left_join(gps_all, by = "datetime")

# surf and gps fields did not join to tsg data. Why?


# Investigate whether datetime fields have fractional seconds:
head(format(tsg_all2$datetime, "%Y-%m-%d %H:%M:%OS6"))
head(format(surf_all$datetime, "%Y-%m-%d %H:%M:%OS6"))
head(format(gps_all$datetime, "%Y-%m-%d %H:%M:%OS6"))


# All have fractional seconds, like 2026-04-22 12:18:05.984063. Round up to 2 digits for seconds. Since rounding up
# likely creates duplicates in the time field, take the average of the data variables for each unique time, while
# dropping the source_file field:

tsg_join <- tsg_all %>% #go back to original tsg_all, since the duplicate record above will be taken care of here:
  mutate(datetime = ymd_hms(datetime, tz = "UTC"), datetime_join = floor_date(datetime, "second")) %>%
  group_by(datetime_join) %>%
  dplyr::summarise(temp_SBE45 = mean(temp_SBE45, na.rm = TRUE), salinity = mean(salinity, na.rm = TRUE), 
                   temp_remote = mean(temp_remote, na.rm = TRUE), conductivity = mean(conductivity, na.rm = TRUE),
                   .groups = "drop")

surf_join <- surf_all %>%
  mutate(datetime = ymd_hms(datetime, tz = "UTC"), datetime_join = floor_date(datetime, "second")) %>%
  group_by(datetime_join) %>%
  dplyr::summarise(chl_fluo_V = mean(chl_fluo, na.rm = TRUE), chl_fluo_ug_L = mean(chl_fluo_ug_L, na.rm = TRUE),
                   transmiss_V = mean(transmissometer, na.rm = TRUE), beam_trans = mean(beam_trans, na.rm = TRUE),
                   beam_trans_percent = mean(beam_trans_percent, na.rm=TRUE), 
                   beam_atten = mean(beam_atten, na.rm = TRUE), flow_rate = mean(flow_rate, na.rm = TRUE), .groups = "drop")
                    
gps_join <- gps_all %>%
  mutate(datetime = ymd_hms(datetime, tz = "UTC"), datetime_join = floor_date(datetime, "second")) %>%
  group_by(datetime_join) %>%
  dplyr::summarise(lat = mean(lat, na.rm = TRUE), long = mean(long, na.rm = TRUE), 
                   gndspeed = mean(gndspeed, na.rm = TRUE), .groups = "drop")



##Then try join again. tsg data has lowest number of records, so we want this to be our anchor in the join:
tsg_surf_gps <- tsg_join %>%
  left_join(surf_join, by = "datetime_join") %>%
  left_join(gps_join, by = "datetime_join")

nrow(tsg_surf_gps) #993307, just like tsg_join



# Export:
write.csv(tsg_surf_gps, file=file.path(data_dir, "JC291_CollatedUnderwayData.csv"), row.names=F)



### Plot the data:

min_lat=42
min_lon=-68
max_lat=47
max_lon=-55

lonlim <- c(min_lon, max_lon)
latlim <- c(min_lat, max_lat)

data("coastlineWorldFine")

mapPlot(coastlineWorldFine, 
        projection="+proj=merc",
        col="lightgray", 
        longitudelim=lonlim, 
        latitudelim=latlim, lonlabels = TRUE, latlabels = TRUE)

mapPoints(longitude = tsg_surf_gps$long,
          latitude = tsg_surf_gps$lat, 
          pch = 20, cex = 0.2, col="blue")


#Temperature:

# Variable to colour by
z <- tsg_surf_gps$temp_SBE45   # change this to trans, temp, chlorophyll, etc.

# Make colour ramp
n_col <- 100
cols <- colorRampPalette(c("blue", "cyan", "yellow", "red"))(n_col)

# Convert z values to colour bins
z_bin <- cut(z, breaks = seq(min(z, na.rm = TRUE), max(z, na.rm = TRUE),
               length.out = n_col + 1), include.lowest = TRUE, labels = FALSE)

# Assign colours to each point
point_cols <- cols[z_bin]

# Plot map
mapPlot(coastlineWorldFine, 
        projection = "+proj=merc",
        col = "lightgray", 
        longitudelim = lonlim, 
        latitudelim = latlim, 
        lonlabels = TRUE, 
        latlabels = TRUE)

# Plot colour-coded points
mapPoints(longitude = tsg_surf_gps$long,
          latitude = tsg_surf_gps$lat, 
          pch = 20,
          cex = 0.2,
          col = point_cols)

# Add colour scale
drawPalette(zlim = range(z, na.rm = TRUE), col = cols, zlab = "Temperature")

```








