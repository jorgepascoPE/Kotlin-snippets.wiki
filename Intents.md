```kt
var fooIntent = Intent(context, fooActivity::class.java)
fooIntent.putExtra("name1", value1)
fooIntent.putExtra("name2", value2)
startActivity(fooIntent)

//receive
var fooVar = intent.getStringExtra("name1")
var fooVar2 = intent.getStringExtra("name2")

//Broadcast
val userDataChange = Intent("BROADCAST_USER_DATA_CHANGE")
LocalBroadcastManager.getInstance(context).sendBroadcast(userDataChange)
```