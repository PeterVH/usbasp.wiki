## Test suite for usbasp

### No Target connected.

### Chaucer112K to 1284p@16MHz
Tests flashing a large sketch (it is now trimmed to 100KB) into a atmega 1284p.
This is a duration and performance test.
The name of the sketch is explained here.

### Chaucer112K to Arduino Mega
Same test different target

### LongStoryShort
Flashes a sketch that spans an area >128KB.
This sketch dumps a very short version og the knight's tale on the serial port.
The summarized tale makes the sketch conveniently small.
It still spans an area >128KB because the tale is fetched from memory at 128KB.

### Capacitive load on MOSI

### Program an attiny2313 @ various speeds. 

### Program an attiny85@8KHz
### Program an attiny841@8KHz

## Test report:


Test                         | Result 
-----------------------------|-------
No target connected          | OK  
Chaucer112K to 1284p@16MHz   | todo
Chaucer112K to Mega          | todo
LongStoryShort               | todo
Capacitive load on MOSI      | todo
Program an attiny2313@12MHz  | todo
Program an attiny2313@8MHz   | todo
Program an attiny2313@1MHz   | todo
Program an attiny2313@128KHz | todo
Program an attiny2313@32KHz  | todo
Program an attiny2313@16KHz  | todo
Program an attiny85          | todo
Program an attiny841         | todo



