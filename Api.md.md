# getCountryById

* **Data Params**

`{"api":"getCountryById","data":{"id":integer}}`

* **Success Response**

  * `{"msg":"OK","data":{"id":integer,"name":string,"code":string}, "success": true}`

* **Error Responses**

  * `{"msg":"There is no country found","data":{}, "success": false}`
  * `{"msg":"Technical error","data":{}, "success": false}`
  * .....