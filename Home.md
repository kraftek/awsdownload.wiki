# S2Product Download Wiki
## Command Line Parameters Reference
* -a/--area <aoi>:
A closed polygon whose vertices are given in <lon lat> pairs, comma-separated. Can be omitted if a list of product names is supplied.
* -o/--out <folder>:
The folder in which the products will be downloaded. It is created if it doesn't exist. The parameter is mandatory.
* -af/--areafile <file>:
A file containing a closed polygon whose vertices are given in <lon lat> pairs, comma-separated. Can be omitted if a list of product names is supplied.
* -cp,--cloudpercentage <number>:
The threshold for cloud coverage of the products. Below this threshold, the products will be ignored. Defaults to 30 if omitted.
* -p/--products <list>:
The list of S2 product names to be downloaded, space-separated.
* -pf/--productfile <file>:
A file containing the list of S2 product names to be downloaded, space-separated.
* -t/--tiles <list>:
A list of S2 tile IDs to be downloaded, space-separated. Only these tiles will be downloaded from the intersecting products.
* -tf/--tilefile <file>:
A file containing the list of S2 tile IDs to be downloaded, space-separated.
* -start/--startdate <yyyy-MM-dd>:
The start acquisition date of the products to look for. If not specified, defaults to the current date -7 days.
* -end/--enddate <yyyy-MM-dd>:
The end acquisition date of the products to look for. If not specified, defaults to the current date.
* -l/--limit <number>:
The maximum number of products returned. If not specified, defaults to 10.
* -z/--zip:
Instructs the tool to compress each of the downloaded products into a zip archive.
* -d/--delete:
Used together with -z/--zip, deletes the product folders after compression.
* -s/--store <value>:
The store of products from which to download products. Can be either AWS or SCIHUB. If not specified, defaults to SCIHUB.