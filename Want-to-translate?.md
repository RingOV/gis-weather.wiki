Translation status you can watch here: https://github.com/RingOV/gis-weather/tree/master/po#translation-status

If you want translate to your language, you have to follow some steps:

1. Watch your language:
`echo $LANGUAGE`
(for example my output: **ru**)
2. Install **Poedit**
3. Download Gis Weather latest testing version here:
https://github.com/RingOV/gis-weather/archive/master.zip
4. Unpack
5. Open with **Poedit gis-weather-master/po/gis-weather_ru.po**
6. Save As **gis-weather-master/po/gis-weather_X.po** (**X** - your output: `echo $LANGUAGE`)
7. Set **Catalog->Properties**
8. Translate with **Poedit**, and send your *.po file (mailto:ringov.gisweather@gmail.com)
9. For testing your work, copy **gis-weather-master/po/gis-weather_X.mo** to **gis-weather-master/i18n/X/LC_MESSAGES** and rename **gis-weather_X.mo** to **gis-weather.mo**
10. Run: `python3 gis-weather.py`
11. Change your language in Settings dialog

Translation status you can watch here: https://github.com/RingOV/gis-weather/tree/master/po#translation-status