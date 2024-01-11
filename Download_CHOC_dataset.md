The dataset consists of 951 tissue section scans taken from 167 H&E-stained whole slides from 18 pediatric inflammatory bowel disease patients. 

https://www.choc.org/

### Sample PHP code to download the entire CHOC dataset
```
<?php

function auth_curl_get($service_auth,$url)
{
    echo "<br/>URL here:".$url;
    $ch = curl_init();
    curl_setopt($ch, CURLOPT_URL, $url);
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'GET');
        
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        
    curl_setopt($ch, CURLOPT_USERPWD, $service_auth);
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
    curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
        
    $response  = curl_exec($ch);
    curl_close($ch);
    return $response;
}

function downloadFile($url, $localFile)
{
    $ch = curl_init();
    /**
    * Set the URL of the page or file to download.
    */
    curl_setopt($ch, CURLOPT_URL,$url);

    $fp = fopen($localFile, 'w+');
    /**
    * Ask cURL to write the contents to a file
    */
    curl_setopt($ch, CURLOPT_FILE, $fp);

    curl_exec ($ch);

    curl_close ($ch);
    fclose($fp);
}

$service_auth = "choc_org:Vinzv6tNcsU3tWl";
$url = "https://tendril.crbs.ucsd.edu/rest/public_documents?search=CHOC&from=0&size=2";
$response = auth_curl_get($service_auth, $url);
$json = json_decode($response);
$hits = $json->hits->hits;
foreach($hits as $image)
{
    $string_id = $image->_id;
    $numeric_id = str_replace("CIL_", "", $string_id);
    echo "\n".$numeric_id;
    $url = "https://cildata.crbs.ucsd.edu/media/images/".$numeric_id."/".$numeric_id.".zip";
    echo "\nDownloading ".$numeric_id.".zip";
    downloadFile($url, $numeric_id.".zip");
}




```