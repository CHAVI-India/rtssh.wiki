### Welcome
This software is an open source software designed to ensure easy harmonization of DICOM RT structure set names. The software allows users to upload DICOM data of single or multiple patients at once so that the names can be harmonised. 
### Background
This is an open source Django application that allows harmonization of the DICOM RT Structure set names. The American Association of Physicists in Medicine (AAPM) Task Group 263 report was setup to harmonize the naming of structures, organs, volumes in Radiation Oncology. Standardization of nomenclature is important as:
1. It allows users to share data and the data to be readable by computer scripts
2. Pooling of data from various institutes becomes much more simpler
3. Extraction of data by using federated learning software also becomes simpler
4. Facilitates safe automatic planning and plan evaluation

Given these advantages the TG 263 came up with a standard set of recommendations for nomeclature as well as guidelines were defined for nearly 700 structures with identification codes corresponding to the Foundational Model of Anatomy structures

Unfortunately despite the publication of the TG263 report in 2018, awareness and adoption remains patchy. Vendors like Varian have implemented these recommendations in their default structure set labels but users often modify these labels to suit their needs. 

### How the software works

The software allows the user to upload a zip folder containing DICOM RT data. Once the folder is unzipped, the RT structure set file is identified and all structure lables are extracted. These labels are then normalized to adhere to the following rules :
1. All structure set names should be convered to a camel case.
2. All spaces in the names should be replaced with an underscore "_".
3. Left and right should be denoted by a L and R at the end of the structure name.
4. Ideally chracter string length should have 16 characters or less

Following this a harmonization is performed by checking against a database which has items derived from the TG263 defined structure set labels. If matching labels are identified, then these are altered to adhere to the TG-263 defined standard nomeclature. Rest of the lables are left intact. 

### Using the software

To use the software please navigate to the following website : https://rtssh.chavi.ai. Upload the zip file containing the DICOM data that you wish to be processed and wait for it to be uploaded. Following this the preprocessed file can be downloaded. 
