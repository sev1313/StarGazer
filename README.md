# StarGazer
**Your offline platesolver under the night sky!**

Have you ever been to a remote location in the desert with all of your gear, especially if you're a dslr user like me and you had no network coverage at all? 
I've solved this issue finally with this little app. 

Pick a sky photo to get its coordinates, labels for objects, stars and
constellations, and directions to your next target.

## Install
1. Download the APK from **Releases** and open it on your phone.
2. Allow installation from this source if asked.
3. On Wi-Fi, tap **Download catalogs** (about 200 MB, one time).

Needs a 64-bit ARM phone with Android 8 or newer. Which basically means it works on 99% of today's phones.

Works with JPEG telephoto, wide-lens and phone photos, and it can mostly plate-solve processed, cropped photos, and photos that have no EXIF data. 

Works better if your photo has EXIF data, is unprocessed and uncropped. If solving fails, try a higher ISO, and try naming the target you are shooting first before upload.


## Features added in updates

- **Offline plate solving:** no network needed after the one-time catalog download
- **Noise removal:** solves many faint, hazy and light-polluted shots
- **Phone and wide-lens photos** supported
- **Target finder:** RA/Dec directions for your mount and an arrow on the photo
- **Annotations:** deep-sky objects, named stars and constellation lines
- **Sky chart:** shows where your frame sits among the constellations
- **More catalogs:** Messier, NGC, IC, Sharpless, vdB, RCW, Barnard, LBN and LDN
- **Zoom and save:** pinch or double tap, and save the view
- **Night vision mode** and portrait lock
- Your last solve is kept when you return to the app

## Credits

- [ASTAP](https://www.hnsky.org/astap.htm) solver ([MPL 2.0](https://mozilla.org/MPL/2.0/)) and D05/G05/W08 star databases (GPL 3 or later) by Han Kleijn
- ASTAP source code: [SourceForge](https://sourceforge.net/projects/astap-program/)
- Star data: [ESA/Gaia/DPAC](https://www.cosmos.esa.int/gaia)
- [OpenNGC](https://github.com/mattiaverga/OpenNGC) by Mattia Verga ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)), filtered and reformatted as `objects.csv`, shared under the same licence
- [Stellarium](https://github.com/Stellarium/stellarium) deep-sky catalog ([GPL 2.0 or later](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)), filtered and reformatted as `nebulae.csv`
- [d3-celestial](https://github.com/ofrohn/d3-celestial) by Olaf Frohn (BSD), star names and constellation lines

## Contact
[Instagram](https://www.instagram.com/_stargazer13_/) · stargazer1313@outlook.com

© 2026 Mohammed Abdallah (Sev)
