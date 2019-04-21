# Introduction
Inquisition runs several modules to achieve its goals. Each performs a specific function, in its own thread, sandboxed from others.

# Anatomize.py
Anatomize.py is responsible for managing and parsing raw log files. It starts Parsers for each log stream, which uses regex to match values to given fields.

The set of parsed values from the log are then stuck in the redis db for a configurable amount of time before expiring and automatically deleting using redis' built-in expiration functionality.

# Augur
Augur is a submodule dedicated to fetching threat into from all OSINT sources. It fetches the data, parses it, and records the data in the Inquisition database after performing matching between user fields and source fields.

# Destiny
Destiny is another Inquisition module in use, performing the core analytics and learning functions. Destiny serves as a parent function, containing shared-use functions for its submodules: Sage.py and Erudite.py.

## Sage.py
Sage.py is a Destiny.py submodule that performs network threat detection. It utilizes OSINT threat intel fetched by Augur and previously-recorded baseline logs to teach a machine-learning model what a threat on the network Inquisition is running on, looks like. Currently, it uses an SVM model for determination.

It then analyzes newly-parsed logs to determine whether they match a threat or not, and alerts the user if it does.

## Erudite.py
Erudite.py is another Destiny submodule that acts as an anomaly-detection engine. Erudite.py catalogs known hosts that it's seen logs from before, and alerts on any new sources that it's detected to see if it's something the user expects or not.

Erudite.py also tracks how much data it's seeing from each of its known hosts. If the hosts start sending more of less than it would expect, it alerts the user to an anomaly.

# Revelation
Revelation is responsible for generating and managing alerts. Other modules (especially Destiny) will invoke this library any time it detects an anomaly or otherwise needs to alert the user of an event.

# Celestial
Celestial is the web front-end for controlling, monitoring, and managing Inquisition. It allows users to:
* manage settings and configurations
* view all alerts
* see easy-to-consume graph breakdowns of application stats