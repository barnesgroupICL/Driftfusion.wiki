Charging at open circuit
------------------------

Due to the large mesh size, numerical errors can cause a charge build up at the p-type boundary. An error check for this will be included in future versions.

Alternatively, this problem can also arise if mesh points do not exist at interfaces. The PDEPE solver can deal with discontinuities provided that a mesh point exists at the position of the discontinuity. When defining new meshes ensures that mesh points exist at interfaces.

Fast JV scans
-------------

Very fast JV scans with mobile ions currently cause numerical problems.