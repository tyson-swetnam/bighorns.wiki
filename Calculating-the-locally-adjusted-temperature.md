One of the goals of this research was to establish whether or not desert bighorn sheep use certain locations on the landscape differently across times of day and times of year. 

# Local temperature correction

The potential global irradiation of a surface is symmetrical along a north-south axis, but temperatures are not, because afternoon sun happenson a surface at higher temperatures than an equivalent slope with morning sun. Calculating the heat load index ([McCune 2007](http://people.oregonstate.edu/~mccuneb/McCune2007JVS-HeatLoad.pdf)), uses a folded aspect for solar irradiation.

[Rasmussen et al. (2015)](https://swes.cals.arizona.edu/chorover_lab/pdf_papers/Rasmussen_etal_2015.pdf) used a ratio called _S<sub>i</sub>_ to adjust local temperatures from the estimated min and max air temperature. The justification being [the effect of sun angle](https://en.wikipedia.org/wiki/Effect_of_Sun_angle_on_climate) on a surface with slope aspect facing toward the sun has more direct energy than a surface facing away from the sun or at an oblique angle. 

_S<sub>i</sub>_ = _R<sub>global</sub>_ / _R<sub>flat</sub>_ where _R<sub>global</sub>_ is the global irradiation with topographically sloped surface and local terrain shadowing, and _R<sub>flat</sub>_ is the radiation of a flat surface without local effects.

The locally adjusted air temperature is then calculated as: _T<sub>air</sub>_ * _S<sub>i</sub>_ = _T<sub>local</sub>_

In our study, we calculated the global irradiation of a flat surface (with no topographic shading effects) and compared that to the global irradiation of a topographic surface in complex terrain with shading effects. The resultant _S<sub>i<\sub>_ becomes our reference for the average daily heat load of a surface.


Other examples:

[Gupta and Tarboton 2016](http://hydrology.usu.edu/dtarb/Gupta_Tarboton_EMS_2016_AuthorVersion.pdf)
Temperatures are estimated using the [MTCLIM](http://www.ntsg.umt.edu/project/mt-clim.php) or [DAYMET](https://daymet.ornl.gov/) technique. 

## Calculating hourly temperature

the minimum and maximum daily recorded ambient temperature with a [simple cosine fit](http://www.dtic.mil/dtic/tr/fulltext/u2/a240394.pdf)

Calculate hourly temps in R: [Interpo.T](https://cran.r-project.org/web/packages/Interpol.T/Interpol.T.pdf)


### References

McCune, B. 2007. Improved estimates of incident radiation and heat load using non-parametric regression against topographic variables. Journal of Vegetation Science 18:751-754. 

http://people.oregonstate.edu/~mccuneb/radiation.htm

https://www.nature.com/articles/srep40387#f2