The GK NSP widget is a quite complex extension, that's why it is worth to know the files structure of the widget.

The widget stores their data in the main two places:

* **wp-uploads**
    * **gk_nsp_cache** - it stores the cached images
    * **gk_nsp_external_data** - it stores the XML and JSON files with user data
* **wp-content/plugins/gk-nsp**
    * **article_formats** - place for all article formats (*.format files)
    * **article_wrappers** - place for all article wrappers
    * **data_sources** - place for all data sources
    * **images** - additional UI images
    * **languages** - language files
    * **gk-nsp.php** - main widget file
    * **gk-nsp-form.php** - file used to generate the back-end form
    * **gk-nsp-helpers.php** - file with additional helper functions