# WLED Modes

All WLED modes can be used.

For the "Welcome Mode" - when the system is switched on, a new function reflecting the special setup on Martin's implementation is used.


# Add a new function

To add a new function, the WLED Knowledge-Base has an explanation [here](https://kno.wled.ge/advanced/custom-features/). Unfortunately at the time of writing this was no longer up to date. The new function can be implemented in the following steps (assuming our new function is called "welcome":

1. Add your own routine in FX.cpp starting with: uint16_t mode_custom. As it is a 1D function it is added to FX.cpp before the instruction "#ifndef WLED_DISABLE_2D". Our function is roughly at line 7260 in the FX.cpp file:

`uint16_t mode_welcome(void)`

2. Add to total number of effects in FX.h line 318: `#define MODE_COUNT`. Our effect is number 187.

3. Further down the file FX.cpp (roughly line 7890) the effect is added to the list: `addEffect(FX_MODE_WELCOME, &mode_welcome, _data_FX_MODE_WELCOME);`. The addEffect function has the following structure: `void WS2812FX::addEffect(uint8_t id, mode_ptr mode_fn, const char *mode_name)`

4. Compile and Upload.


## Variables used
### Variables called with the function

`uint16_t color_welcome(bool rev, bool useRandomColors)`

* `rev`:
* `useRandomColors`:


### Global variables used in the function:

* `SEGLEN` expands to `strip._virtualSegmentLength`: Length of the currently active segment
* `ledIndex`: 
* `perc`: Modulo von `strip.now` und `cycleTime`: d.h. wo sind wir gerade innerhalb der Sequenz (Zahl zwischen 0 und `cylceTime - 1`)
* `prog`: der Wert von `perc` normiert auf den Bereich zwischen 0 und 65535 (= `2^16 - 1`)
 

