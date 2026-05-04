The complexity of implementing the CDM to VDGS link depends on the airport you are trying to implement it for. For airports managed by a vACC that uses the CDM implementation that VATSCA uses, it will not be that complicated. However, if the vACC is not a part of the CDM implementation, it will be a lot more complicated.

# Helpful Links
[GSX Handler documentation](https://update.virtualisoftware.com/Handler_Scripts_Developer_Guide.html)

[CDM API documentation](https://github.com/rpuig2001/CDM/wiki/vIFF-Documentation)

You can see which vACCs are a part of the CDM implementation in [this list](https://cdm.vatsimspain.es/)

# Initial Installation
Download the latest version of the handler and readme files from the [releases tab](https://github.com/likeusb/vACDM-to-VDGS-link/releases)

You will have to rename the handler to the correct name format. To do this, find your profile's .ini filename. 

For example, mine is "essa-orbx-likeusb-GSX-VDGS". The handler file takes the name of the profile and appends a _handler, and instead of a .ini file, it is a .py file. The correct name for my profile would therefore be "essa-orbx-likeusb-GSX-VDGS_handler.py".

# Mandatory Customization

Alongside the installation, there are a few elements that you need to customize for the handler to work correctly. These are located in the .py handler file. If you have an IDE, that would be ideal, however, I have made it such that even a text editor works for changing these variables.

Open the file and scroll past the user configuration section. Leave this untouched. After the end of the user configuration, you will see a few variables. You need to change the airportATC and handlerID variables.

## airportATC

These are the controller callsigns the script will check for when it attempts to determine if the airport is online. You can have as many or as few as you would like, but I would recommend having the ATIS in at the very least. Without any airports in the variable, the script will never consider the airports online and thus will never interact with the CDM API. 

The format for this variable is `airportATC = ['Station1', 'station2']`. For example, if you wanted the script to only work when ESGG_ATIS, GND, or TWR were online, you would set it to `airportATC = ['ESGG_ATIS', 'ESGG_GND', 'ESGG_TWR']`.

## handlerID

This is the prefix that will follow every debug message that the handler outputs. This is used to differentiate between GSX logs and handler logs. Ideally, keep this short and to the point, such as "<Your name>'s <Airport ICAO> Handler log: ". Note that a space is highly recommended after the colon (:) as otherwise logs might appear as "Linas' ESSA Handler log:Something something" as opposed to "Linas' ESSA Handler log: Something something".

Once all of this is done, you should also modify the readme file to reflect the correct name in the very beginning. Do not change anything else. Make sure that when you add the handler to your profile, you inform the users to read the readme file and to set the CID in the profile, otherwise the system will not work.

# More Detailed Implementation

Of course, not every vACC uses the same CDM implementation, which means not all formats will be identical. If the vACC that manages your airport is not in the list, you will have to find out what the API URL is and adapt the data format. The relevant function to change for this is going to be `getvACDM()`. In order to avoid having to change anything else, you will have to find a way to get the following data:

* TOBT (vACDMTOBT)
* TSAT (vACDMTSAT)
* CTOT / ETD (vACDMEoC)
* Assigned runway (vACDMRWY)
* Assigned SID (vACDMSID)

This data then has to be assigned to the variables that are defined in parentheses next to the data. 

Note that the TOBT, TSAT, and CTOT / ETD values ***must*** be in the datetime format. If, from your API, you only get a string of 'HHMM', you can simply use the `hhmmssToObj()` function to get a datetime format return. 

An example of this is `vACDMTOBT = hhmmssToObj(vACDMAPIReturn['eobt'])`. In this case, the (vACDMAPIReturn['eobt']) is what the API gives me in the format of HHMM. Also note that you do not need seconds. The function automatically adapts if you only give it a 4 character long string. 

Finally, Time to ETD / CTOT (vACDMTimeToEoC) needs to be a string that represents how much time remains until the CTOT / ETD. You can get this by taking the vACDMEoC variable and sending it to the compareTime() function. 

An example of this is `vACDMTimeToEoC = compareTime(vACDMEoC, False)`. Crucially, make sure that alongside sending the variable, you send the False part afterwards. This is to ensure that when the function compares time, it uses real time rather than game time. 

# Modifying the VDGS Cycle 

Modifying the VDGS cycle is going to be a more complicated and will require you to do a lot of manual work. For this, I cannot assist via a guide but would be more than happy to help if you message me on Discord (@likeusb). Alternatively, you can also use the GSX handler documentation to create this yourself if you know how to program in Python.