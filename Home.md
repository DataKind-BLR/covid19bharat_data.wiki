# Vaccination Data Entries

### Tested_Numbers_ICMR_Data
* Description: ICMR Testing data at a nation level
* Abstraction Level: Nation (India) only
* Extraction Process: Manual

### New_MOHFW_Sheet
* Description: Vaccination data pulled from MoHFW website PDF files
* Abstraction Level: State level & Nation (India) level shown as "Total"
* Extraction Process: Automated (see code)
* Source: `https://www.mohfw.gov.in/pdf/CummulativeCovidVaccinationReport/....`

### StateWise_Vaccination_Cowin
* Description: Vaccination data pulled from Cowin Website
* Abstraction Level: State level & Nation (India) level shown as "India"
* Extraction Process: Automated (see code)
* Source: `https://api.cowin.gov.in/api/v1/reports/v2/getPublicReports?state_id={s_id}&district_id={d_id}&date={d}`


### DistrictWise_Vaccination_MoHFW
* Description: Vaccination data pulled from Cowin Website
* Abstraction Level: District level only
* Extraction Process: Automated (see code)
* Source: `https://api.cowin.gov.in/api/v1/reports/v2/getPublicReports?state_id={s_id}&district_id={d_id}&date={d}`
