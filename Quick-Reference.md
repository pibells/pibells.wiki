PiBells is designed to be run without a monitor and is controlled by a keyboard. A keyboard is not necessary if the additional options are not required.

The keyboard interface is described below:

| Button          | Action                                                                   |
|-----------------|--------------------------------------------------------------------------|
| 1-9,0,e(-),t(=) | Play the bell (if enabled)
| m + bell        | Mute that bell number (always)
| u + bell        | Unmute that bell number (but may not play if above the tenor)
| h + bell        | Set that bell as the tenor
| f + bell        | Make the bell sound 100th of a second earlier (reduce the delay programmed into the photohead box)
| s + bell        | Make the bell sound 100th of a second later (increase the delay programmed into the photohead box)
| d + bell        | Set the delay to the default delay (loaded from the config)
| r               | Clear all the current settings (tenor and muting)
| l               | Toggle debug logging on/off
| k + up/down     | Set the bells to be a ring of 12 in D (down) to a ring of 6 in D (up) through:<br />6 in D<br />6 in C#<br />6 in C<br />8 in B<br />8 in A#<br />8 in A<br />8 in G#<br />9 in G<br />10 in F#<br />12 in E<br />12 in D
| p               | Toggle the playing of sounds when the bell numbers/letters are pressed
| q               | Shut down the application and power off the Pi - this needs to be pressed twice in 3 seconds
| z               | Restart the application (quicker than the Pi) - when the audio doesn't work correctly. This needs to be pressed twice in 3 seconds
| w + bell        | Start the selected demo playing until one of the normal bell keys is pressed. Default demonstrations are:<br />1.  Plain hunt on 6<br />2.  Plain Bob doubles without a tenor<br />3.  Plain Bob doubles with a tenor<br />4.  Plain Bob Minor<br />5.  St Simon's Bob Doubles with a tenor<br />6.  Single Oxford Bob Minor<br />7.  Erin Triples with a tenor<br />8.  Double Norwich Court Bob Major<br />9.  Grandsire Caters with a tenor<br />10. Yorkshire Royal<br />11. Stedman Cinques with a tenor<br />12. Little Bob Maximus<br /><br />Note: The bells start from 1 of a 12, so ensure the tenor and key are set accordingly. e.g. Plain hunt of 6 (w-1), in B (an 8) with the tenor as 12 will only play the heaviest two bells.

WiFi Access Point
-----------------
To view the logs (for investigating problems), there is a WiFi access point generated from the 
Raspberry Pi. The SSID is PiBells, and the password is PiBells1.

After connecting, go to http://pibells.local:9001 to view the generated log file.

