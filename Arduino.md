# Arduino documentation

Since the last feedback moment with Lorenzo we decided not to work with the arduino anymore. But since the code was already half done it would be sad not to document this.

Our original idea was to detect trash being thrown in a red or blue trash bin as votes for the question we show on a big screen. The idea looks like this:

![Original idea](https://i.imgur.com/bbFKyct.png)

## Sending data
In the arduino code we use a library called ``ESP8266`` to connect a esp8266 module to the arduino to send HTTP requests to the server. The ESP8266 is connected to pin 8 and 9 using ``SoftwareSerial``.

In the setup there are alot of check being done to set the ESP8266 in the right modus. The setup looks like this:

```c
void setup() {
  Serial.begin(9600);
  Serial.println("-- Start --");
  
  Serial.println("Calling ESP...  ");
  if(wifi.kick() == 1) Serial.println("ESP live"); else { Serial.println(" [FAIL]"); }
  
  Serial.println("Calling reset....  ");
  if(wifi.restart() == 1) Serial.println("ESP Restarted"); else { Serial.println(" [FAIL]"); working++; }
  
  Serial.println("Calling Station mode...  ");
  if(wifi.setOprToStation() == 1) Serial.println("ESP set to setOprToStation mode"); else { Serial.println(" [FAIL]"); working++; }
  
  Serial.println("\"Network: " + AP + "\"");
  Serial.println("Connecting to network...  ");
  if(wifi.joinAP(AP, PASSWORD) == 1) Serial.println("ESP Connected to \"" + AP + "\" network."); else { Serial.println(" [FAIL]"); working++; }
  
  Serial.println("Calling Ip status...  "); 
  if (wifi.getIPStatus() != "") Serial.println(wifi.getIPStatus()); else { Serial.println(" [FAIL]"); working++; }
  
  Serial.println("Calling local Ip...  "); 
  if (wifi.getLocalIP() != "") Serial.println(wifi.getLocalIP()); else { Serial.println(" [FAIL]"); working++; }
  
  Serial.println("Calling MUX mode...  ");
  if(wifi.disableMUX() == 1) Serial.println("ESP set to single connection mode"); else { Serial.println(" [FAIL]"); working++; }
  
  delay(2000);
  if (working == 0) Serial.println("starting with loop"); else { Serial.println("errors: " + working); stoppedWorking(working); }
  
}
```

For each error the ESP8266 has it will cound a +1 to the intiger ``working``. When the intiger ``working`` is higher than 0 the script will show, using a LED, how many times the setup failed. This is done in the function ``stoppedWorking(int times)`` and looks like this:
```C
void stoppedWorking(int times){
  int x;
  Serial.println("Show red light ");
  Serial.print(times);
  Serial.print(" times.");
  Serial.println("");
  for (x = 0; x < times; x ++) {
    Serial.print(x);
  }
  while(true){
    
  }
}
```

If everything works like it should it will start with the ``loop``. In here we make a HTTP request string. Then, using the library, we try to make a TCP connection to the server to send this String. The sending of the data has to be done in a `UINT8`format. After sending the data the arduino expects 15 characters back from the server. The first 15 characters of a HTTP responce can either be a ``200 status code`` or a ``400 error code``. 

The function to send data looks like this:

```C
void sendData(String data){
  String Response;
  char charresponse[15];
  
  char myarray[data.length()];
  data.toCharArray(myarray, data.length());
  
    if (wifi.send((const uint8_t*)myarray, data.length())){
      uint8_t buffer[15] = {0};
      uint32_t len = wifi.recv(buffer, sizeof(buffer), 20000);
      if (len > 0) {
          for(uint32_t i = 0; i < len; i++) {
              charresponse[i]=(char)buffer[i];
          }
          Response=String(charresponse);
      } else {
          Response="Error";
      } 
      if(Response.indexOf("OK") > 0){
        Serial.println(Response);
        alive = true;
      } else {
        Serial.println("Error!");
        Serial.println(Response);
        alive = false;
      }
    }
 
}
```

When the sending of the data went correctly the loop will wait for 2 seconds before retrying.

For more information about this ESP8266 library you can look [here](https://github.com/itead/ITEADLIB_Arduino_WeeESP8266)

## Getting data using sensors
The original idea used two trash bins with sensors attached to it to check how much trash is thrown in the bins. We tried this with 3 different arduino sensors. These are:
* Sharp GP2Y0A41SK0f distance sensor
* Laser diode with sensor
* TCTR5000 infrared sensor

The first sensor, the ``Sharp GP2Y0A41SK0f distance sensor``, had a minimum range of 2 centimeter. This was not good because we could sometimes have a range of less than 1 centimeter.

The second sensor, the ``Laser diode with sensor``, worked quite good and had some good results.

The last sensor, the ``TCTR5000 infrared sensor``, had the best results. Here you can see the results of this sensor when bouncing my hand up and down the sensor:

![TCTR5000 reulst](https://i.imgur.com/kjJQUMR.png)

It was to bad that after these tests we got the feedback and therefor never where able to add this code to the arduino and finish the project.