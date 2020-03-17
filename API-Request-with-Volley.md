```kt
//POST Request
fun postRequest (context: Context, parameter1: String, parameter2: String, complete: (Boolean) -> Unit) {
    val url = ENDPOINT_URL

    val jsonBody = JSONObject()
    jsonBody.put(name, parameter1) //parameters -> key: value
    jsonBody.put(name, parameter2)
    val requestBody = jsonBody.toString()
  
    //For a method that returns a string to the call
    val registerRequest = object : StringRequest(Request.Method.POST, url, Response.Listener { _ ->
        complete(true)                                                                                          
    }, Response.ErrorListener { error ->
        Log.d("ERROR", "Could not register user: $error")
        complete(false)
    }) {
        //Set additional attributes
        override fun getBodyContentType(): String {
          return "application/json; charset=utf-8"
        }

        override fun getBody(): ByteArray {
          return requestBody.toByteArray()
        }
    }

    Volley.newRequestQueue(context).add(registerRequest)
}

//GET Request
fun getFoo(fooParameter: String, complete: (Boolean) -> Unit) {
      val url = fooUrl

      //for arrays
      val fooRequest = object: JsonArrayRequest(Method.GET, url, null, Response.Listener { response ->
          try{
              for (x in 0 until response.length()) {
                  val responseObject = response.getJSONObject(x)
                  val someAttribute = responseObject.getString("key")
                  //do something
              }
              complete(true)
          }catch (e: JSONException) {
              Log.d("JSON", "EXC: ${e.localizedMessage}")
              complete(false)
          }
      }, Response.ErrorListener {
          Log.d("ERROR", "Could not ...")
          complete(false)
      }) {
          override fun getBodyContentType(): String {
              return "application/json; charset=utf-8"
          }

          override fun getHeaders(): MutableMap<String, String> {
              val headers = HashMap<String, String>()
              headers.put("Authorization", "fooToken")
              return headers
          }
      }
}

```