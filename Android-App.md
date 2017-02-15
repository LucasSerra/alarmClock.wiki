## IDE 
The app was developed using [Android Studio] (https://developer.android.com/studio/index.html). 

## Source Code  
The source code was written in java and the app layout was written in xml. The java part of the app consists of a single java Class that implements the Main Activity of the app, which is setting the alarm time and sending it to the Spark Cloud.  
  
To set the alarm time, a _TimePicker_ object is declared:  
```java 
final TimePicker timePicker=(TimePicker)findViewById(R.id.timePicker);
        timePicker.setIs24HourView(true);
        timePicker.setHour(Calendar.getInstance().get(Calendar.HOUR_OF_DAY));
```  
The respective layout view of the _TimePicker_ is:  
```xml
<TimePicker
        android:id="@+id/timePicker"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="50dp"
        android:padding="20dp" />
```  
   
In this class we also communicate with the Spark Cloud, sending an HTTP post request upon pressing a button.  
We first declare the button:  
```java 
FloatingActionButton fab = (FloatingActionButton) findViewById(R.id.fab);
```    
And its layout:  
```xml
<android.support.design.widget.FloatingActionButton
        android:id="@+id/fab"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom|center_horizontal"
        android:layout_margin="@dimen/fab_margin"
        android:src="@drawable/send_cloud2" />
```  
Now we set a listener so that whenever the user clicks on the button, it sends an HTTP post request to Spark Cloud with the time that was set:  
```java 
if (fab != null) {
            fab.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    Toast.makeText(MainActivity.this, "Sending data to Spark Cloud!", Toast.LENGTH_SHORT).show();
                    if(timePicker.getHour() < 10 && timePicker.getMinute() > 10){
                        new PostClient().execute("0"+(String.valueOf(timePicker.getHour()))+":"+String.valueOf(timePicker.getMinute()));

                    }else if(timePicker.getMinute() < 10 && timePicker.getHour()>10){
                        new PostClient().execute((String.valueOf(timePicker.getHour()))+":0"+String.valueOf(timePicker.getMinute()));
                    }else if(timePicker.getHour() < 10 && timePicker.getMinute() < 10){
                        new PostClient().execute("0"+(String.valueOf(timePicker.getHour()))+":0"+String.valueOf(timePicker.getMinute()));
                    }else {
                        new PostClient().execute((String.valueOf(timePicker.getHour())) + ":" + String.valueOf(timePicker.getMinute()));
                    }
                }
            });
        }
```  
Where the PostClient class is:  
```java  
class PostClient extends AsyncTask<String, Void, String> {
        public String doInBackground(String... IO) {

            // Predefine variables
            String io = new String(IO[0]);
            URL url;

            try {
                // Stuff variables
                url = new URL("https://api.particle.io/v1/devices/55ff6d066678505556411367/alarm");
                String param = "access_token=c0ed181d6b0d4884303399e8934f92c6362012af&params="+io;
                Log.d(TAG, "param:" + param);

                // Open a connection using HttpURLConnection
                HttpsURLConnection con = (HttpsURLConnection) url.openConnection();

                con.setReadTimeout(7000);
                con.setConnectTimeout(7000);
                con.setDoOutput(true);
                con.setDoInput(true);
                con.setInstanceFollowRedirects(false);
                con.setRequestMethod("POST");
                con.setFixedLengthStreamingMode(param.getBytes().length);
                con.setRequestProperty("Content-Type", "application/x-www-form-urlencoded");

                // Send
                PrintWriter out = new PrintWriter(con.getOutputStream());
                out.print(param);
                out.close();

                con.connect();

                BufferedReader in = null;
                if (con.getResponseCode() != 200) {
                    in = new BufferedReader(new InputStreamReader(con.getErrorStream()));
                    Log.d(TAG, "!=200: " + in);
                } else {
                    in = new BufferedReader(new InputStreamReader(con.getInputStream()));
                    Log.d(TAG, "POST request send successful: " + in);
                };


            } catch (Exception e) {
                Log.d(TAG, "Exception");
                e.printStackTrace();
                return null;
            }
            // Set null and we´e good to go
            return null;
        }
    } 
```  
## How to use  
The use of the app is really simple: first the user sets the alarm time and then click on the button with a cloud image to send the alarm time to the Spark Cloud. Here is a snippet of the app main screen:  
<p align="center">
  <img src="https://github.com/LucasSerra/alarmClock/blob/master/Images/Main_screen.png?raw=true" alt="App Main Screen image"/>
</p>