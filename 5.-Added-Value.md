### Added Value
For pulse sensor, I use code published on the Internet to get BPM, and add code to let BPM displayed in the serial monitor. 
    
        Serial.print("*** Heart-Beat Happened *** ");             
        Serial.print("BPM: ");   
        Serial.print(BPM);  
        Serial.print("  ");

Since this pulse sensor has conflict with tone() function, I download a new library for buzzer: NewTone.h. And write the conditional code for buzzer:

        if(BPM<60){  
        NewTone(buzzerpin,200);
        }
        else if(BPM>120){
        NewTone(buzzerpin,200);
        }
        else{
        noNewTone(buzzerpin);
        }
As above code showed, if BPM smaller than 60 or larger than 120, buzzer will produce sound. Buzzer will not produce sound otherwise. 

About GPS module, I use two libraries: SoftwareSerial.h and TinyGPS.h, which could extract the signal GPS module received to arudino. I also let it display in the serial monitor by writing below code. 

      Serial.println("Emergency Situation!");
      gps.get_position(&lat, &lon, &age);
      Serial.print("Lat/Long(10^-5 deg): "); Serial.print(lat); Serial.print(", "); Serial.print(lon); 
      Serial.print(" Fix age: "); 

In order to let Arduino with GPS module is controlled by Arduino with pulse sensor, I connect pin 8 of two Arduino. When BPM is smaller than 60 or larger than 120, it will send a HIGH signal to pin 8 as output, otherwise will send LOW signal. 

`pinMode(gps,OUTPUT);`

        if(BPM<60){  
        digitalWrite(gps,HIGH);  
        }
        else if(BPM>120){
        digitalWrite(gps,HIGH);
        }
        else{
        digitalWrite(gps,LOW);
        }

Then in Arduino for GPS, pin 8 as input, receive this signal. Using digitalRead() to get signal of input pin 8, if it is high, which means BPM beyond normal range, then display coordinate in serial monitor. 
  
`pinMode(gpspin,INPUT);`

`gpsstate=digitalRead(gpspin);`
        
            if(gpsstate==HIGH){
            Serial.println("Emergency Situation!");
            gps.get_position(&lat, &lon, &age);
            Serial.print("Lat/Long(10^-5 deg): "); Serial.print(lat); Serial.print(", "); Serial.print(lon); 
            Serial.print(" Fix age: "); 
  
            gps.f_get_position(&flat, &flon, &age);
            Serial.print("Lat/Long(float): "); printFloat(flat, 5); Serial.print(", "); printFloat(flon, 5);

           gps.get_datetime(&date, &time, &age);
  
           gps.crack_datetime(&year, &month, &day, &hour, &minute, &second, &hundredths, &age);


          gps.stats(&chars, &sentences, &failed);
         }
          else{
         }
