```kt
// Create Intent and start activity
var fooIntent = Intent(context, fooActivity::class.java)
fooIntent.putExtra("name1", value1)
fooIntent.putExtra("name2", value2)
startActivity(fooIntent)

// Get extras from intent
var fooVar = intent.getStringExtra("name1")
var fooVar2 = intent.getStringExtra("name2")

// Broadcast
val userDataChange = Intent(BROADCAST_USER_DATA_CHANGE)
LocalBroadcastManager.getInstance(context).sendBroadcast(userDataChange)

// Broadcast receiver
private val userDataChangeReceiver = object: BroadcastReceiver() {
  override fun onReceive(context: Context, intent: Intent ? ) {
    // Do something
  }
}

LocalBroadcastManager.getInstance(this).registerReceiver(userDataChangeReceiver,
  IntentFilter(BROADCAST_USER_DATA_CHANGE))
```