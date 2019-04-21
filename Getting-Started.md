# Introduction
After installing Inquisition, there are a few key tasks that must be completed in order to be able to use Inquisition effectively. This document outlines all of those tasks and how to complete them.

If you haven't yet, first run through [the installation guide](https://github.com/magneticstain/Inquisition/wiki/Installing-Inquisition) to install Inquisition on your system.

For information on managing the application from a technical perspective, please see [the user guide](https://github.com/magneticstain/Inquisition/wiki/Inquisition-User-Guide).

# Create A Template
One of the core elements of Inquisition are **templates**. Templates are what are used to map a given string/value in a log with a specific field (source IP, destination port, status message, etc).

To create a new template, start by visiting the "Tuning" page. Then hover over and click the "Templates" link (it should change to "Add Templates" after hovering over it). This will bring up a new modal where you can enter in all of the template details.

If this is a new install, then you'll first want to create a field and its associated regex. Once complete, or if you've already created the field/regex needed for the template, then enter a new name for the template (e.g. "template_src_ip"), select the respective field and regex, and then click "Save".

## Creating A Field
To create a new field in Inquisition, open up the "Add Templates" modal if you haven't already. Then click the "Fields" header to open the "Add Field" modal. Here, you can enter in the name of the field (e.g. "source_ip") and optionally select what type of field it is. Selecting the right type of field is crucial for proper log analysis and should always be performed where applicable.

|Key       |Field Type   |Description  |Usage     |
|:--------:|:-----------:|:------------|:---------|
|**HST**|Log Source|IP/hostname of host that is sending the given log to Inquisition|Unknown log source identification in Erudite|
|**SRC**|Traffic Source|Source of any given network traffic that has been generated on your network (e.g. the source IP from your Cisco logs)|Traffic node analysis in Erudite| 
|**DST**|Traffic Destination|The destination IP/hostname of traffic generated on your network|Traffic node analysis in Erudite|

After you're done, click "Save" to make the field persistent.

## Create a New Regex Pattern
To create a new regex pattern to be used with various templates, open the template modal - either by selecting "Add Template" or editing an existing template - on the Tuning page and click the "Regex" header to open a new modal. Enter in the details for the regex to be used.

|Field    |Description   |
|:-------:|:------------|
|Regex Pattern|Raw regex pattern to be used for matching against a given value in a log. See [this page in the Python documentation](https://docs.python.org/3/howto/regex.html#regex-howto) for more information on the regex syntax.|
|Regex Group Index|(Opt.) Notes which regex group to use for a match, if multiple. Group numbering starts at 1; 0 == entire match/all groups |
|Regex Match Index|(Opt.) Notes which match to use, if there's multiple. Group numbering starts at 1; 0 == first match|

Once complete, click "Save" to create the new regex object. Continue creating templates for each of the values you would like to parse from your log and then proceed to creating a parser.

# Create A Parser
Once you've created a template for all of the values you want to parse in your log file, we now need to group them all together and instruct Inquisition to read and parse that log file. To do that, we can create a **parser**.

In the Tuning page, hover over and click the "Parsers" link to open the "Add Parser" modal. Enter in the details, including a name for the parser (e.g. "parser_messages") and the absolute path of the log file that you would like to parse (e.g. "/var/log/messages").

Select all of the templates that you would like to use for parsing data from the logs in the target log file, and then click "Save".

# Enable All Templates and Parsers
If you haven't yet, ensure that all templates and parsers have been enabled in order to ensure they're used when starting Inquisition.

# Configure OSINT Sources
Until [Issue #59](https://github.com/magneticstain/Inquisition/issues/59) is complete, Inquisition will pull its OSINT data from [Sans DShield's OpenIOC sources feed](https://dshield.org/api/#openiocsources). The URL for this is hard-coded for the time being, so the only thing that's needed for this is for you to match the fields from the feed with the fields you created for your templates.

To do this, visit the Tuning page and click on the "IOC Field Mappings" link. This will bring up a modal that allows you to enter an "IOC Item Name" and select a previously-created field from a list. The "IOC Item Name" is the field name from the feed. See the link above, or table below, for a listing of fields available in the field and what they represent.

|Feed Field Name   |Description   |
|:----------------:|:------------:|
|**CreationTime**|Timestamp of when the IOC was added to the feed|
|**localPort**|The destination port of the traffic|
|**remotePort**|The source port of the traffic|
|**remoteIP**|The IP address that the malicious traffic is sourcing from|

Create a new IOC field mapping for each of these fields, making sure to match them to the appropriate field that you've created. If you haven't created a field yet for a piece of data, see above for instructions.

# Enable Baseline Mode
One of the first things that you'll want to do on a new install of Inquisition is enable baseline mode for the application. This can be enabled by visiting the Tuning module (/tuning/) and viewing the "Analysis Options" section. There, you will see a toggle that will allow you to enable or disable baseline mode.

Not turning this on will mean that Inquisition has never generated a known-good baseline for your network, and therefore won't be able to determine what a non-threat looks like. This will heavily skew the machine-learning model in use, and will lead to **very** inaccurate results.

It's recommended to run Inquisition in baseline mode for **at least a week**. For best results, run for 2-3 weeks, or a month+ if your situation allows for it. The longer it's ran, the more accurate of a baseline Inquisition will generate for your network, and the more accurate alerts will be.

# Conclusion
Congratulations - you've now configured your install of Inquisition for use! Ensure that you have no anomalous traffic already running on your network, such as penetration tests, non-regular port scans, etc. Then start the Inquisition service.

For further instructions on starting, stopping, and managing this service, see [the user guide](https://github.com/magneticstain/Inquisition/wiki/Inquisition-User-Guide).