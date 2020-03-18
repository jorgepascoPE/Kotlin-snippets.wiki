
## Add Volley to dependencies in Gradle
```gradle
dependencies {
    implementation 'com.android.volley:volley:1.1.0'
}
```

## POST Request
```kt
    fun registerUser(email: String, password: String, complete: (Boolean) -> Unit) {

        val jsonBody = JSONObject()
        jsonBody.put("email", email)
        jsonBody.put("password", password)
        val requestBody = jsonBody.toString()

        val registerRequest = object : StringRequest(Method.POST, URL_REGISTER, Response.Listener { response ->
            complete(true)
        }, Response.ErrorListener { error ->
            Log.d("ERROR", "Could not register user: $error")
            complete(false)
        }) {
            override fun getBodyContentType(): String {
                return "application/json; charset=utf-8"
            }

            override fun getBody(): ByteArray {
                return requestBody.toByteArray()
            }
        }

    Volley.newRequestQueue(context).add(registerRequest)
}
```

## GET Request
```kt
fun getFoo(fooParameter: String, complete: (Boolean) -> Unit) {

      //for arrays
      val fooRequest = object: JsonArrayRequest(Method.GET,"${GET_FOO_URL}/?foo=$fooParameter", null, Response.Listener { response ->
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

      Volley.newRequestQueue(context).add(fooRequest)
}
```

Recommended to use a unique request queue (Volley.newRequestQueue(context)), and host it in a singleton (or Application class)