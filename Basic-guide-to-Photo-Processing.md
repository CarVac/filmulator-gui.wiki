While the user interface is simple and presents a restrained number of sliders, it is not used like a typical photo editor, but rather more like film.

Rather than adjusting the sliders and directly seeing effect on the final result, the workflow is oriented to optimizing the data in several stages, each feeding into the next, with immediate feedback from intermediate histograms.

Filmulator's list of tools are ordered strictly in the same sequence that they are applied to the data. Simply work your way down the tools, adjusting and compensating.

![Tool list](http://i.imgur.com/kQstvTE.png)

## Pre-filmulation

The goal of all of the tools before the pre-filmulation histogram is to optimize the "exposure" of the simulated film.

* *CA correction* will automatically detect and cancel out minor chromatic aberration. Usually it works magic, and occasionally it barfs all over your image. It's not quite good enough for those mirrorless system lenses that expect to be digitally corrected.
* *Highlight Recovery* estimates brightnesses higher than what the camera normally records, based on different color channels clipping at different times. Different settings give different results. You can see based on the pre-filmulation histogram how much to change exposure compensation after adjusting this. If nothing is clipped, however, highlight recovery will do nothing except slow down the early stages of the pipeline.

| HL Recovery setting | Effect |
| :---: | --- |
| 0 | None |
| 1 | This naively assumes fixed color ratios or something. It's awful. |
| 2 | This assumes any recovered color is white. Sometimes that looks out of place. |
| 3 | This does color reconstruction, and gracefully handles blues. Sometimes yellows go crazy. |
| 3 < x < 9 | This blends the results of 3 and 9 together. |
| 9 | This does color reconstruction, and gracefully handles yellows. Sometimes blues go crazy. Really slow. |

* *Temperature* and *Tint* go together to control white balance. The reset button resets to the camera's selected WB. The Kelvin temperatures are *very* approximate, and for some cameras waaaay off.
* *Exposure Compensation* should be used like one would use exposure compensation on a camera: to "properly expose the film". In this case, the film is the pre-filmulation histogram immediately below the slider. Consider that like you would your camera histogram: "expose-to-the-right". The main difference is that "underexposure" doesn't result in noise; it merely makes the highlights more linear (they get darkened less).

## Filmulation parameters

After you have "exposed" the film, the program simulates the development of the film. If you're not familiar with the real process of film development, just know that developer is a liquid chemical that gets consumed to make light regions of the film lighter. (Darker, actually, in the case of negative film)

Here's where the magic happens: bright regions consume more of the developer chemical immediately next to the surface of the film. This depletion reduces the rate of development there, reducing the end brightness some. On the other hand, dark regions don't consume much of the developer, and will brighten up more relative to the original ratio.

However, the developer solution also diffuses between adjacent locations on the film, and is also replenished from the bulk liquid that's not actively reacting with the film. The diffusion along the film boosts local contrast, while replenishment from the bulk developer reduces this overall effect.

Now we get to the sliders:

* *Highlight Rolloff Point* controls where and how gradually highlights begin to roll off. The higher it is, the more sudden the rolloff is. At 1, it just saturates at the very right edge of the histogram. The lower it is, the more gradually they begin to roll off. This has the effect of gently desaturating highlights, which can make highlight clipping less ugly.
* *Film Area* controls the scale of the diffusion relative to the image size. In real life, the diffusion is relatively constant size, but it will be smaller relative to the image for larger negatives. With this tool, you can control whether you want to emphasize large overall regions, or finer details.
* *Drama* and *Overdrive* control how much replenishment there is. The higher the drama, the less replenishment occurs, and so the highlights get attenuated more. Overdrive kicks this into high gear to boost the effect.

With the default film area, you can pretty much push drama around as much as you like even with overdrive, but occasionally photos will look overcooked. However, with larger film areas (especially in large format), you should hold back on the drama or else the images will be globally very flat with high contrast edges, approaching the reviled "HDR look". Conversely, though, when you use small film areas you will need to use higher drama than at the default film size.

If you watch the histogram below the Filmulation parameters as you change them, you can see what their effect is on the highlights. You'll see the brightest regions tuck themselves down into the thicker part of the histogram with higher drama settings, and with larger film areas.

## Post-filmulation
### Black and White clipping points
The first thing to do after setting the drama is to pick the white clipping point. This is roughly equivalent to choosing the exposure of a print. Lower the whitepoint, and the whole image gets brighter. Raise the whitepoint, and the whole image gets darker.

The black clipping point is used to cut off shadow noise and fog/haze.

### Shadow and Highlight Brightness
These sliders affect the 25% and 50% points, and are followed up by an overall lightening curve, so that the shadow slider actually affects the midtones as well as the shadows. The highlight slider lightly affects the highlights.

Why is it this way? It's partly legacy, but partly because actually having the two be biased is more useful; I primarily use only the shadow slider.