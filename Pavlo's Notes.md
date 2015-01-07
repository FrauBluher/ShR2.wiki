# 1/7/2015

## MCP3912 Configuration

In the MCP391x library I'm using settings which correspond to a sample rate which is around 16kHz.  Most of the bitfields are well documented in the header, anything mentioned below is done so with the assumption that they may be sources of error during debugging.

* The boost bits in CONFIG 0 is set to 0b11 which corresponds to a current bias of 2x.  This supposedly affects the sample rate, but it is a little unclear as to how.  Table 5-2 in the MCP3912 datasheet has all pertinent information regarding that.

* OSR and PRE are pretty straightforward.

* The sample-rate of the device is MCLK/PRE/OSR.  In this case we have 16MHz / 8 / 128 = 15.625 kHz.

* VREFCAL, OFFCAL and GAINCAL all change the overall accuracy of the current measurements made by the MCP3912.  VREFCAL trims the internal VREF to deal with drift over time due to temperature variations.  We probably don't need to deal with this right now, but it would be smart to revisit this once we have basic overall functionality.  GAINCAL adds a gain offset to the sampled data and introduces a system delay as it takes a few clock cycles to multiply the calibrated constant.  OFFCAL introduces an offset and does not introduce any system delays.

* RESET and SHUTDOWN are on a channel by channel basis and put the channel into a soft-reset or on/off mode.  0b0001 corresponds to channel 0 while 0b1000 corresponds to channel 3.

* PHASEA/B are used for ensuring proper phase delay in the SINC filter outputs, we will need to look at this, but only when we start to do analysis of power signatures.

* WIDTH_DATA is currently set to 0, which sets up all result registers to be 16 bits wide and rounds all data to this width.

* The data ready pin goes from logic high when data is not ready to high-z when it is ready.  This means that I'll need to use a weak pull-down on the pin that it's connected to on the pic.  With the weak pull down, a data ready event should be represented by a falling edge on the DR pin.

* STATUS.WRITE sets up continuous writing settings.  Initially I'm just going to write one register at a time with a chip-select toggle between each one for debugging, but this should be changed such that on start-up the entire set of configuration data is written to the device.

