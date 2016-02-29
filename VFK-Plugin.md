## About

VFK Plugin helps you to work with [Czech Cadastral Exchange Data Format](http://www.cuzk.cz/Katastr-nemovitosti/Poskytovani-udaju-z-KN/Vymenny-format-KN/Vymenny-format-ISKN-v-textovem-tvaru/Popis_VF_ISKN-v5_1-1-(1).aspx). It uses [VFK Driver](http://www.gdal.org/drv_vfk.html) of GDAL library for data processing.

## Usage

Firstly you have to import data in VFK format. During the import plugin creates database. This should take a few minutes. After successful import you can start searching according to these options:
* authorized persons,
* plots,
* buildings,
* objects.

All results will be shown in main window. If you want to search all records of given option, let input fields empty and press `Hledej` button.