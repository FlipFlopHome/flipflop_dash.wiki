# Flip-Flop.io on Dash

This all started when I saw a post on an Amazon Dash Button teardown.  
(http://www.edn.com/design/consumer/4441569/Teardown--Amazon-Dash-Button-is-the-ultimate-in-consumer-convenience)

You may already know that the Dash cost only $5!  
We went crazy when we saw how cheap it was and what the possibilities could be by using this little device...

I'm not totally certain of this, but I think you need to be an Amazon Prime member in order to be able to purchase the Dash Button. No big deal, they offer a one month trial for free. I also enjoyed a month of free video streaming and free shipping 😄 

So anyway, we purchased a few of these to thinker with... So it begins!!!

![Image of the Tide Dash](https://cloud.githubusercontent.com/assets/11689139/15254878/0328eaa0-1907-11e6-89e8-03111d9e5ba3.JPG)

# Introduction

The Dash hardware is quite powerful, it has a ST Micro MCU (STM32F205RG) running at 120MHz.  
Also for the WiFi part, a Broadcom module is used, a BCM43362 2.4 GHz 802.11b/g/n Wi-Fi module.  
The board include a nice Flash memory, Micron Technology M25P16 16 Mbit SPI serial interface.  

Another interesting feature is the integrated microphone. It's an InvenSense INMP441 MEMS microphone.  

The board power supply is a DC/DC boost circuit based on TI TPS6120x (most likely the 3.3V version).  
The power supply convert the 1.5V AAA battery voltage to a 3.3V output voltage. The dash get turned on when a user presses the button. There is a D-FlipFlop (not a flip-flop.io, anyway not yet...) that latches when the button is pressed. The D-FlipFlop state is used to keep the DC/DC supply active.  
The power gets cutoff by a digital output from the MCU that is connected to the *Clear Input* of the D-FlipFlop.

In the next sections we will go more into details on all that was discovered during our reverse engineering.  

Taking a break now... More to come... 😎   

# Teardown

You will need the following tools:

* Torx T5 screw driver
* Utility knife
* Flat screw driver

## Steps

1- First you want to remove the black plastic holder. This is pretty easy to remove.  

![Image of the Tide Dash](https://cloud.githubusercontent.com/assets/11689139/15254878/0328eaa0-1907-11e6-89e8-03111d9e5ba3.JPG)

2- 

![Step 2](https://cloud.githubusercontent.com/assets/11689139/15254906/18eca0d4-1907-11e6-81c8-adf33ebfaa32.JPG)

3-

![Step 3](https://cloud.githubusercontent.com/assets/11689139/15254909/18f48e8e-1907-11e6-9b2b-f2582195ae56.JPG)

4-

![Step 4](https://cloud.githubusercontent.com/assets/11689139/15254910/18f7ad76-1907-11e6-83a0-4f9180370c6c.JPG)
!{Step 4.1](https://cloud.githubusercontent.com/assets/11689139/15254907/18f1fa7a-1907-11e6-9b71-dfae9ded6330.JPG)

5-

![Step 5](https://cloud.githubusercontent.com/assets/11689139/15254908/18f2737e-1907-11e6-85eb-73774326ae8c.JPG)
![Step 5.1](https://cloud.githubusercontent.com/assets/11689139/15254900/18c76a80-1907-11e6-90d5-8eca836d1c84.JPG)

6-

![Step 6](https://cloud.githubusercontent.com/assets/11689139/15254904/18ccebae-1907-11e6-8674-af111cf82f18.JPG)
![Step 6.1](https://cloud.githubusercontent.com/assets/11689139/15254901/18cb961e-1907-11e6-8698-20cef8defd7c.JPG)

7-

![Step 7](https://cloud.githubusercontent.com/assets/11689139/15254903/18ccee92-1907-11e6-8f9e-6c1271713f7c.JPG)





