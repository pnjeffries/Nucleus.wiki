The .Nucleus library is split between several different projects covering a wide range of different use cases.

* **Nucleus** - The core library, on which everything else depends.  Itself has no non-standard dependencies.
* **Nucleus.DebuggerVisualiser** - A Visual Studio debugger visualisation extension to allow for Nucleus geometry types to be visualised during debugging.
* **Nucleus.DXF** - Interoperability library.  Utilises netDxf to allow for reading and writing from Nucleus geometry to DXF (Drawing eXchange Format) files.
* **Nucleus.ETABS** - Interoperability library.  Allows for Nucleus structural models to be written to ETABS 2016 and later.
* **Nucleus.Excel** - Interoperability library.  Read/writes data from/to Microsoft Excel.
* **Nucleus.Game** - A basic, generic game engine to facilitate the use of Nucleus types in the creation of video games.
* **Nucleus.GSA** - Interoperability library.  Facilitate writing of Nucleus structural models to GWA format.
* **Nucleus.Maps** - Interoperability library.  Facilitates download and translation of OpenStreetMap map data to a Nucleus-compatible form.
* **Nucleus.Rhino** - Interoperability library.  Contains translation functionality and general utility classes to help with using Nucleus datatypes in the creation of Rhinocerous 3D and Grasshopper plugins.

