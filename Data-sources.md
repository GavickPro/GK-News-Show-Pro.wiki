Data source is a model, which retrieves the data for the widget.

GK NSP have currently the following data sources:

* json
* rss
* wp
* wp_woocommerce
* xml

Every data source is placed in the own directory in the **data_sources** catalog.
Data source should contain the following files:

* **config-LANG.json** - JSON file with configuration
* **NAME.php** - main data source file
* **layout-parts.php** - helper class with additional functions used for generating the article parts. 

In example for **json** data source and the english language it will be:

* **config-en_US.json**
* **json.php**
* **layout-parts.php**

### JSON Configuration

Below there is the JSON configuration file for the **wp** data source:

```json
{
	"name": "wp",
	"data_source_types": [
		{
			"name": "wp-latest",
			"label": "Latest posts",
			"fields": [
					"offset",
					"orderby",
					"order"
				]
		},
		{
			"name": "wp-sticky",
			"label": "Sticky posts",
			"fields": [
					"offset",
					"orderby",
					"order"
				]
		},
		{
			"name": "wp-category",
			"label": "Categories slugs",
			"fields": [
					"data_source",
					"offset",
					"orderby",
					"order"
				]
		},
		{
			"name": "wp-tag",
			"label": "Tags",
			"fields": [
					"data_source",
					"offset",
					"orderby",
					"order"
				]
		},
		{
			"name": "wp-post",
			"label": "Posts slugs",
			"fields": [
					"data_source"
				]
		},
		{
			"name": "wp-custom",
			"label": "Custom post types",
			"fields": [
					"data_source"
				]
		}
	]
}
```

### Main file

### Layout parts