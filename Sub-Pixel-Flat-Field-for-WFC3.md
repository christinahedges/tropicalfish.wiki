# Sub Pixel Flat Field for WFC3

HST WFC3 has observed 1500 orbits of mundane stars to try to find exoplanet atmosphere signals. At least 60% of these orbits are spatial scans of essentially static targets, with no variability. This illuminates the detector with a constant signal. Additionally, the spatial scan mode causes a slight shift in pixel over time and as a function of Y pixel. We should be able to use this to find a really accurate flat field, even to the sub-pixel level.

I'm going to put ideas here for how to use this information for a really good flat field.

Things to consider (in no particular order):

* The scan isn't completely perpendicular
* There is a geometric distortion from the optics
* The variable scan rate has to be modelled and removed.
* There are easily 30 planets that can be combined to produce this flat field.
* On the detector there is a correlation with every 4 rows (due to the PSF?)


## One method: 

There will be, by chance, some rows that should have identical alignment from frame to frame. Assuming a constant stellar signal (which is pretty acceptable) these rows should be identical, other than from a change in pixel flat field.

Using these rows and many planets we should be able to find which pixels are systematically off and correct for it.

By finding rows that are aligned in each planet target we should sweep out the majority of rows. 

This is complicated by the geometric distortion...Which really does complicate this. 

However, as a first pass, it might not be a bad approach.

## The full approach.

Really we should model the 

* Shift
* Stretch (geometric distortion)
* VSR
* PSF
* Pixel Response Function

And pass in some stellar signal close to what we expect. Then we can measure the deviation from this signal. With 30 planet host stars any consistent deviation from the model should fall out.

But I think this is a) too hard and b) has too many free parameters. The first approach seems good to me.