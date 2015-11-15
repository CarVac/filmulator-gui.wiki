While the user interface is simple and presents a restrained number of sliders, is not used like a typical photo editor, but rather more like film.

Rather than adjusting the sliders and directly seeing effect on the final result, the workflow is oriented to optimizing the data in several stages, each feeding into the next, with immediate feedback from intermediate histograms.

Filmulator's list of tools are ordered strictly in the same sequence that they are applied to the data. Simply work your way down the tools, adjusting and compensating.

## Pre-filmulation

The goal of all of the tools before the pre-filmulation histogram is to optimize the "exposure" of the simulated film.

* *CA correction* will automatically detect and cancel out minor chromatic aberration. Usually it works magic, and occasionally it barfs all over your image. It's not quite good enough for those mirrorless system lenses that expect to be digitally corrected.
* *Highlight Recovery* estimates brightnesses higher than what the camera normally records, based on different color channels clipping at different times. Different settings give different results. You can see based on the pre-filmulation histogram how much to change exposure compensation after adjusting this.

| HL Recovery setting | Effect |
| :---: | --- |
| 0 | None |
| 1 | This naively assumes fixed color ratios or something. It's awful. |
| 2 | This assumes any recovered color is white. Sometimes that looks out of place. |
| 3 | This does color reconstruction, and gracefully handles blues. Sometimes yellows go crazy. |
| 3 < x < 9 | This blends the results of 3 and 9 together. |
| 9 | This does color reconstruction, and gracefully handles yellows. Sometimes blues go crazy. Really slow. |

* *Temperature* and *Tint* go together to control white balance. The reset button resets to the defaults of 5200K and 1; it really ought to reset to the camera WB. The Kelvin temperatures are *very* approximate, and for some cameras waaaay off.
* *Exposure Compensation* should be used like one would use exposure compensation on a camera: to "properly expose the film". In this case, the film is the pre-filmulation histogram immediately below the slider. Consider that like you would your camera histogram: "expose-to-the-right". The main difference is that "underexposure" doesn't result in noise; it merely makes the highlights more linear (they get darkened less).