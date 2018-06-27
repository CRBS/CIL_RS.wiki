## Public REST API Services

### The API key
Our REST services utilize the HTTP Basic Authentication. Please contact Willy Wong at wawong@ucsd.edu for the API key.

| URL postfix  | Method | Description |
| ------------- | ------------- | ------------- |
| /rest/public_ids?from=0&size=10 | GET | Fetching all public IDs (_id). It is useful when you want to crawl all public CIL metadata. "from" is the cursor pointing to the first record in the results. "size" specifies how many results that you want to fetch in this API call.
| /rest/data_mapping | GET | Retrieve the CIL data mapping in JSON |
| /rest/public_documents/{_id} | GET | Retrieve a document based on the ID. For example, /rest/public_documents/CIL_2 |
| /rest/public_documents?search=purkinje+cell&from=0&size=10 | GET | Search for the CIL documents by keywords. "from is the cursor pointing to the first record. "size" determines how many results returned. |