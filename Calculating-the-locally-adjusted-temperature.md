# Local temperature correction

[Rasmussen et al. (2015)](https://swes.cals.arizona.edu/chorover_lab/pdf_papers/Rasmussen_etal_2015.pdf) used a ratio called _S<sub>i</sub>_ to adjust local temperatures from the estimated min and max air temperature. The justification being [the effect of sun angle](https://en.wikipedia.org/wiki/Effect_of_Sun_angle_on_climate) a surface with slope aspect facing toward the sun has more direct energy than a surface facing away from the sun or at an oblique angle. 

_S<sub>i</sub>_ = _R<sub>global</sub>_ / _R<sub>flat</sub>_ where _R<sub>global</sub>_ is the global irradiation with topographically sloped surface with local shadowing, and _R<sub>flat</sub>_ is the radiation of a flat surface without local effects.

The locally adjusted air temperature is then calculated as: _T<sub>air</sub>_ * _S<sub>i</sub>_ = _T<sub>local</sub>_



Other examples:

[Gupta and Tarboton 2016](http://hydrology.usu.edu/dtarb/Gupta_Tarboton_EMS_2016_AuthorVersion.pdf)
Temperatures are estimated using the [MTCLIM](http://www.ntsg.umt.edu/project/mt-clim.php) or [DAYMET](https://daymet.ornl.gov/) technique. 