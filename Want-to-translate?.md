Localization:

1. Watch your language:

`echo $LANGUAGE`

(for example my output: **ru**)

2. Install **Poedit**
3. Download Gis Weather latest testing version here:

https://github.com/RingOV/gis-weather/archive/master.zip

4. Unpack
5. Open with **Poedit gis-weather-master/po/gis-weather_ru.po**

Save As **gis-weather-master/po/gis-weather_X.po** (**X** - your output: echo $LANGUAGE)

Set **Catalog->Properties**

Translate with **Poedit**, and send me your *.po file

For testing your work, copy **gis-weather-master/po/gis-weather_X.mo** to **gis-weather-master/i18n/X/LC_MESSAGES** and rename **gis-weather_X.mo** to **gis-weather.mo**

Run: **python3 gis-weather.py**

Change your language in Settings dialog