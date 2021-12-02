After taking up responsibility from covid19india.org team, we haven't changed much of the workflow. Especially the way data is read from google sheets and the scripts that run on github actions that generates the endpoint.

This blog is an attempt to simplify the process that covid19india team took (read about [how they did it over here](https://blog.covid19india.org/2020/06/07/shifttonewversion/))

# Adding new google sheets

1. Duplicate the existing google sheet file into the same directory
2. Delete all content from the `Raw_Data` sheet
3. Rename the file with the following nomenclature `2021-12-02_covid19bharat_v36_dec02` (date should be the date on which you start entering into this new sheet. For version, use the previous version + 1)
4. 
