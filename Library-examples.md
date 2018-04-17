---

### Creating new class object

```cpp

#include "wepdl.h"
//----------------------------------------------------------------------------------------------------------------------
//         PIN     Nodemcu v3 (lolin) | Arduino UNO |
//----------------------------------------------------------------------------------------------------------------------
#define    RX      D7 // ( GPIO13 )   |    10       |
#define    TX      D8 // ( GPIO15 )   |    11       |
#define    WAKEUP  D6 // ( GPIO12 )   |     2       |
#define    RESET   D5 // ( GPIO14 )   |     3       |
//----------------------------------------------------------------------------------------------------------------------
wepdl * EPD = new wepdl( RX, TX, WAKEUP, RESET );

```

---

### Using object

```cpp

EPD->initialize();                     // Initialize comunication with device
EPD->wakeUp();                         // Wake up device
EPD->reset();                          // Reset device
EPD->setMemory     ( MICROSD );        // Set memory to MICROSD    (    MICROSD / FLASH )
EPD->rotateScreen  ( VERTICAL );       // Set rotation to VERTICAL ( HORIZONTAL / VERTICAL )
EPD->clearScreen();                    // Clear screen
```
---



---

### Drawning and displaing elements

```cpp

EPD->displayBitmap ( 0, 400, "M001.BMP" );      // Display bitmap


```

### Updating screen

```cpp

EPD->updateScreen();          // Update screen and display everything from last Screen update
EPD->goSleep();               // Go to sleep mode
```

