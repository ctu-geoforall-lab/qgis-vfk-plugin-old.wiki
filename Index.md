## About

VFK Plugin helps you to work with [Czech Cadastral Exchange Data Format](http://www.cuzk.cz/Katastr-nemovitosti/Poskytovani-udaju-z-KN/Vymenny-format-KN/Vymenny-format-ISKN-v-textovem-tvaru/Popis_VF_ISKN-v5_1-1-(1).aspx). It uses [VFK Driver](http://www.gdal.org/drv_vfk.html) of GDAL library for data processing.

## Usage

Firstly you have to import data in VFK format. During the import plugin creates database. This should take a few minutes. After successful import you can start searching according to these options:
* authorized persons,
* plots,
* buildings,
* objects.

All results will be shown in main window. If you want to search all records of given option, let input fields empty and press `Hledej` button.

It is possible to select plots or buildings from map of course. To enable that just press `Aktivovat/Deaktivovat zobrazení informací o vybraných nemovitostech` and use native QGIS tool for selecting of elements.

In searching results you can find links to detail information about records. For getting this detail just click on the link. If you select some property, you can find another related information by click on `Otevřít v prohlížeči aplikaci Nahlížení do KN pro aktuální nemovitost` button. It will open new bookmark [http://nahlizenidokn.cuzk.cz/](http://nahlizenidokn.cuzk.cz/) in web browser.

The content of main window is stored in history. You can browse this history by `Zpět` and `Vpřed` buttons, which are located in toolbar over the main window.

Whole content of main window you can export into `Latex` or `HTML` file.