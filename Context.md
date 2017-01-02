### Context
https://possiblemobile.com/2013/06/context/




||Application	|Activity	|Service	|ContentProvider	|BroadcastReceiver|
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:| -----:|
|Show a Dialog	|NO	|YES	|NO	|NO	|NO|
|Start an Activity|	NO*1*	|YES	|NO*1*	|NO*1*	|NO*1*|
|Layout Inflation|	NO*2*	|YES	|NO*2*	|NO*2*	|NO*2*|
|Start a Service|	YES	|YES	|YES	|YES	|YES|
|Bind to a Service|	YES	|YES	|YES	|YES	|NO|
|Send a Broadcast|	YES	|YES	|YES	|YES	|YES|
|Register BroadcastReceiver|	YES	|YES	|YES	|YES	|NO*3*|
|Load Resource Values|	YES|	YES	|YES	|YES	|YES|

*1.An application CAN start an Activity from here, but it requires that a new task be created.  This may fit specific use cases, but can create non-standard back stack behaviors in your application and is generally not recommended or considered good practice.<br/>
2.This is legal, but inflation will be done with the default theme for the system on which you are running, not what’s defined in your application.<br/>
3.Allowed if the receiver is null, which is used for obtaining the current value of a sticky broadcast, on Android 4.2 and above.*<br/>


### ContextWrapper
http://itekblog.com/android-context-in-non-activity-class/