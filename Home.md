Welcome to the mobdat wiki!

# Quick Start

Mobdat comes with example configuration files that are ready to be executed. To run the demo, follow the next steps.

## Set up OpenSimulator

1. Download OpenSimulator source, mobdat, and scisim-addons, and unpack them.
2. Copy the content of scisim-addons to the folder addon-modules in the OpenSimulator source folder.
3. Compile OpenSimulator by running ./prebuild.sh (or .bat if Windows), and xbuild (or compile.bat, in Windows)
4. In OpenSim source folder, move to the bin directory, and copy OpenSim.ini.example to OpenSim.ini.
5. Create a file in the folder bin/Regions called Region.ini. The content of Region.ini is written after these steps.
6. Default database is SQLite. If you experience crashes with OpenSim and SQLite, configure another DB in bin/config-include/StandAloneCommon.ini
7. In bin, run mono OpenSim.exe

**Region.ini**
> 
[Fullnet]
RegionUUID = d68ae2a1-441b-433d-83ad-df60d7624562 <br>
Location = 1000,1000<br>
InternalAddress = 0.0.0.0<br>
InternalPort = 9000<br>
AllowAlternatePorts = False<br>
ExternalHostName = 127.0.0.1<br>
NonphysicalPrimMax = 256<br>
PhysicalPrimMax = 10<br>
ClampPrimSize = False<br>
MaxPrims = 150000<br>
MaxAgents = 500<br>
SizeX = 1536<br>
SizeY = 1536<br>
> 

