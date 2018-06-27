## Public REST API Services

### The API key
Our REST services utilize the HTTP Basic Authentication. Please contact Willy Wong at wawong@ucsd.edu for the API key.

| URL postfix  | Method | Description |
| ------------- | ------------- | ------------- |
| /rest/public_ids?from=0&size=10 | GET | Fetching all public IDs (_id). It is useful when you want to crawl all public CIL metadata. "from" is the cursor pointing to the first record in the results. "size" specifies how many results that you want to fetch in this API call.
| /rest/data_mapping | GET | Retrieve the CIL data mapping in JSON |
| /rest/public_documents/{_id} | GET | Retrieve a document based on the ID. For example, /rest/public_documents/CIL_2 |
| /rest/public_documents?search=purkinje+cell&from=0&size=10 | GET | Search for the CIL documents by keywords. "from is the cursor pointing to the first record. "size" determines how many results returned. |


### How to download our image data
#### CCDB Data
If the \_id has a prefix, "CCDB\_", this dataset belongs one of the legacy data from the Cell Centered Database. When you see any URL fields without the http or https prefix, you should use "https://cildata.crbs.ucsd.edu/ccdb/" as the prefix for the URL.

#### CIL Data
If the \_id has a prefix, "CIL\_", you should use the following display image URLs:
* https://cildata.crbs.ucsd.edu/media/thumbnail_display/{_id}/{_id}_thumbnailx88.jpg
* https://cildata.crbs.ucsd.edu/media/thumbnail_display/{_id}/{_id}_thumbnailx140.jpg
* https://cildata.crbs.ucsd.edu/media/thumbnail_display/{_id}/{_id}_thumbnailx512.jpg

#### CIL Video Files
If the field, CIL_CCDB.Data_type.Video is set to true, you should use the following URL prefix:
"https://cildata.crbs.ucsd.edu/media/videos/"

Then you can combine the URL prefix with the CIL_CCDB.CIL.Image_files.File_path field as the following:
```
https://cildata.crbs.ucsd.edu/media/videos/{_id}/{CIL_CCDB.CIL.Image_files.File_path}
```
For example,
https://cildata.crbs.ucsd.edu/media/videos/10725/10725.zip

#### CIL Image Files
If the field, CIL_CCDB.Data_type.Video is set to true, you should use the following URL prefix:
"https://cildata.crbs.ucsd.edu/media/images/"

Then you can combine the URL prefix with the CIL_CCDB.CIL.Image_files.File_path field as the following:
```
https://cildata.crbs.ucsd.edu/media/images/{_id}/{CIL_CCDB.CIL.Image_files.File_path}
```
For example,
https://cildata.crbs.ucsd.edu/media/images/2/2.zip





 