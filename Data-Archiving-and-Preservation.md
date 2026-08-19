Task 1 - Once the data have been converted to the required format, the output files are reviewed and prepared for archival. The converted data are checked to ensure that they are properly structured, complete, and consistent with CCHDO storage requirements. Any necessary formatting or organizational adjustments are made before the finalized files are submitted to CCHDO for ingestion, long-term storage, and archival.

Task 2 -  Once the data have been merged, the resulting files are reviewed and organized into a consolidated dataset for archiving. The merged dataset is checked to ensure that the data are complete, properly structured, and consistently organized. The finalized dataset is then archived in a suitable format to support subsequent processing, analysis, and future reference.

Task 3 – Once the data have been generated, they are reviewed, organized, and prepared for archiving. The data are stored in a structured and accessible format to ensure they are properly preserved and can be readily retrieved for subsequent processing, analysis, and future use.

Scripts for Task  
***
# Task 1  
## Python Script : convert_odf.py
```python

from pathlib import Path
from datashop_toolbox.odf_to_exchange_format import odf2exchange


def main():
    odf_path = Path("C:/DFO-MPO/odf_files/2022/")
    odf2exchange(odf_path, '*_DN.ODF')
    # odf2exchange(odf_path, 'D*.ODF')


if __name__ == "__main__":
    main()
```

# Task 2  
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

### 4_JC291_Join_and_plot.R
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

# Task 3  
## Python Script: bbmp_excel_to_odf.py
```python
# Jeff Jackson (23-JUL-2026)

from datetime import datetime
import pandas as pd
from pathlib import Path
from datashop_toolbox.basehdr import BaseHeader
from datashop_toolbox.odfhdr import OdfHeader
from datashop_toolbox.historyhdr import HistoryHeader
from datashop_toolbox.parameterhdr import ParameterHeader
from datashop_toolbox.lookup_parameter import lookup_parameter


def parse_date(s):
    # Split off any time component and keep just the date part
    date_part = s.split()[0]  # splits on whitespace, takes first chunk
    return datetime.strptime(date_part, "%Y-%m-%d").date()


def populate_parameter_headers(odf: OdfHeader, df: pd.DataFrame) -> OdfHeader:
    """ Populate the parameter headers and the data object. """
    parameter_list = list()
    print_formats = dict()
    number_of_rows = df.count().iloc[0]
    param_name = ''
    for column in df.columns:
        parameter_header = ParameterHeader()
        number_null = int(df[column].isnull().sum())
        number_valid = int(number_of_rows - number_null)
        if column == 'DEPTH':
            param_name = 'DEPH'
            parameter_header.type = 'DOUB'
        elif column == 'TEMPERATURE' or column == 'TEMP':
            param_name = 'TEMP'
            parameter_header.type = 'DOUB'
        elif column == 'SALINITY':
            param_name = 'PSAL'
            parameter_header.type = 'DOUB'
        elif column == 'CHLOROPHYLL' or column == 'CHL':
            param_name = 'FLOR'
            parameter_header.type = 'DOUB'
        elif column == 'PAR':
            param_name = 'PSAR'
            parameter_header.type = 'DOUB'
        elif column == 'DOM':
            param_name = 'CDOM'
            parameter_header.type = 'DOUB'
        elif column == 'OXYGEN(%)':
            param_name = 'OSAT'
            parameter_header.type = 'DOUB'
        elif column == 'OXYGEN(ML/L)':
            param_name = 'DOXY'
            parameter_header.type = 'DOUB'
        else:
            df.drop(columns=column, inplace=True)
            continue
        if parameter_header.type == 'DOUB':
            param_code = f"{param_name}_01"
            min_value = df[column].min()
            max_value = df[column].max()
            parameter_header.minimum_value = min_value
            parameter_header.maximum_value = max_value
            parameter_header.null_string = str(BaseHeader.NULL_VALUE)

        parameter_info = lookup_parameter('sqlite', param_name)
        parameter_header.name = parameter_info.get('description')
        parameter_header.units = parameter_info.get('units')
        parameter_header.code = param_code
        parameter_header.angle_of_section = BaseHeader.NULL_VALUE
        parameter_header.magnetic_variation = BaseHeader.NULL_VALUE
        parameter_header.depth = BaseHeader.NULL_VALUE
        parameter_header.print_field_width = parameter_info.get('print_field_width')
        parameter_header.print_decimal_places = parameter_info.get('print_decimal_places')
        print_formats[param_code] = (f"{parameter_header.print_field_width}."
                                    f"{parameter_header.print_decimal_places}")
        parameter_header.number_valid = number_valid
        parameter_header.number_null = number_null
        parameter_list.append(param_code)
        
        # Add the new parameter header to the list.
        odf.parameter_headers.append(parameter_header)

    # Update the data object.
    df.columns = parameter_list
    print(df.head())
    odf.data.parameter_list = parameter_list
    odf.data.print_formats = print_formats
    odf.data.data_frame = df

    return odf


def main():
    years = range(1993, 1999)
    for year in years:
        excel_file = f"CTD_{year}.xls"
        excel_path = Path(f"R:/Science/BIODataSvc/SRC/1990s/{year}/BCD{year}667/CTD/")
        excel_full_path = Path(excel_path, excel_file)
        if excel_full_path.exists():
            full_df = pd.read_excel(excel_full_path)
            full_df.columns = [col.upper() for col in full_df.columns]
            full_df['DEPTH'] = full_df['DEPTH'] * -1
            full_df['DATE'] = [parse_date(str(x)) for x in full_df['DATE']]
            full_df = full_df.dropna(axis=1, how='all')
            print(full_df.head())

            event = 0
            for date, sub_df in full_df.groupby('DATE'):
                # print(date, len(sub_df))
                event += 1

                # Output the sub_df as an ODF file
                odf = OdfHeader()

                # Update the CRUISE_HEADER
                odf.cruise_header.country_institute_code = 1810
                odf.cruise_header.cruise_number = f"BCD{year}667"
                odf.cruise_header.organization = "DFO BIO"
                odf.cruise_header.platform = "VARIOUS PLATFORMS"
                odf.cruise_header.chief_scientist = ""
                odf.cruise_header.start_date = f"01-JAN-{year} 00:00:00.00"
                odf.cruise_header.end_date = f"31-DEC-{year} 00:00:00.00"
                odf.cruise_header.cruise_name = "BEDFORD BASIN COMPASS STATION"
                odf.cruise_header.cruise_description = "BEDFORD BASIN WEEKLY MONITORING"

                # Update the EVENT_HEADER
                odf.event_header.data_type = "CTD"
                odf.event_header.event_number = f"{event:03d}"
                odf.event_header.event_qualifier1 = "1"
                odf.event_header.event_qualifier2 = "DN"
                odf.event_header.creation_date = datetime.strftime(datetime.now(), BaseHeader.SYTM_FORMAT)
                odf.event_header.start_date_time = datetime.strftime(date, BaseHeader.SYTM_FORMAT)
                odf.event_header.initial_latitude = 44.6937
                odf.event_header.initial_longitude = -63.6403
                odf.event_header.end_latitude = -99.0
                odf.event_header.end_longitude = -999.0
                odf.event_header.min_depth = min(sub_df['DEPTH'])
                odf.event_header.max_depth = max(sub_df['DEPTH'])
                odf.event_header.depth_off_bottom = odf.event_header.sounding - odf.event_header.max_depth
                odf.event_header.station_name = 'HL_00'

                # Update the HISTORY_HEADER
                odf.history_headers = list()
                hh = HistoryHeader()
                hh.add_process('This ODF file was created using data stored in an Excel file.')
                odf.history_headers.append(hh)

                # Create PARAMETER_HEADERs
                odf = populate_parameter_headers(odf, sub_df)

                # Update the RECORD_HEADER
                odf.record_header.num_history = 1
                odf.record_header.num_calibration = 0
                odf.record_header.num_swing = 0
                odf.record_header.num_param = 10
                odf.record_header.num_cycle = 250

                odf.file_specification = odf.generate_file_spec()

                odf.write_odf(f"{odf.generate_file_spec()}.ODF", version = 2.0)


if __name__ == "__main__":
    main()
```