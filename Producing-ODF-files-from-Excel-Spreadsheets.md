# Generating ODF files from Excel Spreadsheets for BBMP Data (1993-1998).

## Introduction

This task involves converting Bedford Basin Monitoring Program (BBMP) data from Excel spreadsheets for the period 1993–1998 into Ocean Data Format (ODF) files. The conversion ensures that the historical datasets are standardized, consistently structured, and prepared for integration into the broader data management and archiving workflow. The resulting ODF files provide a structured format that supports data preservation, quality control, subsequent processing, analysis, and future use. The Python script used to perform the conversion is provided below.

## Purpose  

The purpose of this task is to ensure that generated data are systematically reviewed, organized, and prepared for archiving. The data are stored in a structured and accessible format to support proper preservation, efficient retrieval, subsequent processing and analysis, and future use.


## Objective

To convert Conductivity, Temperature and Depth (CTD) data stored in Excel (.xls) for Bedford Basin monitoring program (BBMP) files (1993–1998) into standardized Ocean Data Format (ODF) files by cleaning, organizing, and restructuring the datasets. The process aimed to group observations by sampling event, apply standardized parameter codes and metadata, and generate individual ODF files for each CTD cast to ensure consistent data formatting and facilitate future data processing and analysis.

### Step 1: Prepare the Working Environment

The Python conversion script provided by Jeff Jackson was saved within the same project folder used for the task, “Conversion of ODF Files to CSV Files in the CCHDO Exchange Format,” to ensure access to the required project dependencies. Alternatively, the required packages and supporting resources can be accessed through the datashop_toolbox repository: https://github.com/jeff-jackson-dfo/datashop_toolbox. The repository can be used to install the required dependencies and execute the conversion script. Before running the conversion script, the required packages were verified to ensure that they were correctly installed and available within the working environment. The xlrd package was required to read Excel (.xls) files, while the datashop_toolbox package provided the necessary functionality required to for process CTD data and generate standardized ODF files.

### Step 2: Run the Conversion Script

After the working environment was prepared, the conversion script was executed. The script processed the Excel files for each year (1993–1998), cleaned and organized the CTD data, grouped measurements according to individual sampling dates, assigned standardized parameter codes and associated metadata, and generated a separate ODF file for each CTD event. The output folder is predefined in the script, so the generated ODF files are automatically saved to the specified output directory.

### Step 3: Verify the Output

Upon successful completion of the conversion process, the generated ODF files were automatically saved to the folder predefined in the script. The output directory was then reviewed to confirm that the files were created successfully and that a separate ODF file was generated for each CTD event.

## Conclusion

The output files will undergo quality control (QC) to ensure that they are complete, accurate, and properly formatted. Following QC, the finalized files will be archived for future use.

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
