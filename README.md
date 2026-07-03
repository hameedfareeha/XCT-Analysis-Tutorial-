# XCT-Analysis-Tutorial-
From Scan to Science: XCT Data Analysis using Free Software

 June 23,        9:00- 12:00 Data analysis/Image reconstruction (Fareeha Hameed) 

Pre-Tutorial Instructions: XCT Data Analysis Using Free Software (Silx, Fiji/ImageJ, 3D Slicer)
Fareeha Hameed
BEATS Beamline Scientist, SESAME Synchrotron, Jordan

Dear Participant,
Thank you for registering for the upcoming online tutorial: "From Scan to Science: XCT Data Analysis using Free Software".
To make the best use of our one hour together, please complete the following preparation tasks before the session. These tasks should take approximately 15–20 minutes.
________________________________________
1. Software Installation
Please download and install the following three free, open-source software packages:
Software	Download Link	Purpose
Fiji/ImageJ	https://fiji.sc/
XCT data analysis (main tool for this session)
3D Slicer	https://download.slicer.org/
3D rendering
Silx (optional)	https://www.silx.org/download/
Quick XCT data visualization (if you want to explore further)
Installation Notes:
•	Fiji: Extract the ZIP folder and run ImageJ.exe (Windows) or ImageJ.app (Mac). No installation required.
•	3D Slicer: Run the installer and follow the default settings.
•	Silx: If you are comfortable with Python, use pip install silx[full] in the command prompt. A standalone installer is also available on their website
________________________________________
2. Dataset Download
I have prepared three datasets for this tutorial. They are all available on Zenodo.
Dataset DOI (permanent link): 10.5281/zenodo.20466613
Direct link: https://zenodo.org/records/20466613
https://doi.org/10.5281/zenodo.20466613
Dataset	File Name	Size	Description	Use
A	projections_44gb.h5	44 GB	Raw projections (HDF5 format)	Demonstration of raw data structure (view only, not for full download)
B	reconstructed_cropped_500_slices.tif	~300 MB	Reconstructed slices (TIFF stack)	Main dataset or reconstructed slices
C	single_slices_and_text.zip	~10 MB	Single TIFF slices (XY, YZ, ZX) + text files	Quick exploration and basic measurements
Important:
•	You do not need to download the 44 GB HDF5 file unless you are very interested in raw projection data. We will view it online using a browser tool (see Section 3 below).
•	Please download Dataset B and Dataset C (unzip the folder) before the tutorial.
________________________________________

3. How to View the Large HDF5 File (No Download Needed)
The 44 GB HDF5 file contains the raw projections. You can explore its structure using a free online tool called myHDF5. Your file does not need to be uploaded; it is processed locally in your browser.
Click this link to open the file:
https://myhdf5.hdfgroup.org/
What you can do:
•	Browse the internal structure of the HDF5 file (groups and datasets)
•	View metadata and attributes
•	Preview 2D images 
•	This is a quick way to understand how raw synchrotron data is acquired and organized before reconstruction.
________________________________________
4. Pre-Tutorial Tasks (Try Before the Session)
These tasks are optional but strongly recommended. They will help you familiarize yourself with the software interfaces.

Task 1: Open the TIFF stack in Fiji/ImageJ (3 minutes)
•	Open Fiji/ImageJ
•	Go to File → Import → Image Sequence
•	Select the first TIFF file from Dataset B (reconstructed_cropped_500_slices.tif)
•	Ensure Virtual stack is checked (saves memory)
•	Scroll through the slices using the slider
•	Adjust brightness/contrast: Image → Adjust → Brightness/Contrast (or press Ctrl+Shift+C / Cmd+Shift+C)
Question to think about: How does the image quality change from slice to slice?

Task 2: Open a single slice in Fiji/ImageJ (2 minutes)
•	Unzip single_slices_and_text.zip
•	Open one of the TIFF files (XY, YZ, or ZX) in Fiji/ImageJ
•	Explore the associated text files (they contain metadata or intensity profiles)
Question to think about: What information do the text files provide?

Task 3: Explore the HDF5 file online (5 minutes)
•	Click the myHDF5 link above
•	Click through the tree structure on the left
•	Find a dataset that looks like image data
•	Click on it to see a preview
Question to think about: How is the raw data organized differently from the reconstructed slices?

Task 4: (Optional) Load the volume in 3D Slicer
•	Open 3D Slicer
•	File → Add Data
•	Select the first TIFF file from Dataset B
•	Click Show 3D to see the volume rendered in 3D
