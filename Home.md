# Mohawk Drumlin Lab pHaTnet Project

## Motivation
Our motivation for doing the pHaTnet project was the simple desire to get a full night's sleep. Occasionally it may be interrupted once when we need to get up and move the yogurt in our on-farm yogurt production plant from the incubation room to the walk-in cooler.  Originally, we'd set our alarm when we think it'll be ready, trudge down to the plant in our jammies (in winter through several feet of snow), put on a uniform and a hair net, calibrate the pH meter, slip into the incubator and test a few marked sample jars.  If we'd estimated it'd be another couple hours, we set our alarms again, and do the whole thing over.  

This is what the yogurt looks like in the store, all cup-set sheep's milk yogurt and packaged in glass:

![](http://mohawkdrumlin.com/wp-content/uploads/2018/01/cropped-YOGURT_JARS.png)

The immediate purpose of the pHaTnet project is to raise an alert when the yogurt is about to reach target pH and only have to trudge down to the creamery in our jammies once.  Since it is uphill in the snow in both directions after all.

### What does pHaTnet Do?

The larger purpose of the pHaTnet project is to provide artisanal producers of fermented foods with a way to build and deploy wireless pH & Temperature sensors with each batch of fermented foods -- yogurt, cheese, cured meats, vinegar, lutefisk, naturally fermented vegetables such as sauerkraut -- and have a continuous stream of pH and Temperature data delivered to a database in such a way that it drains the sensor's battery slowly enough that the thing lasts a few weeks (or months, or even years...) and yet the sensor can move around to different aging and storage environments without being tethered to a power supply, while still being rechargeable between batches.  

No wireless pH/Temperature sensor really does this right now.  The [Hanna Halo](https://hannainst.com/halo), for example, must be in 'connected' mode with a Bluetooth LE (BLE) device -- usually your phone -- and when you walk out of BLE range with your phone, it loses the GATT connection and shuts down.  Sometimes it starts up randomly, but records incorrect data, way out of range.  If we pair with, say, a Pi Zero W (no small feat of reverse engineering the bespoke GATT data protocol is required for this) you're stuck replacing non-rechargeable coin batteries for each probe, for each batch. It transmits far too frequently to preserve battery life, and far too much data to be of use to a long-running fermentation process such as cheese making or meat curing. If you've got 6 or 8 sensors on the go at any one time tracking various batches as they move through your production plant, this is not what you need.  

The other two problems with this Halo unit regard its concept of alerts and data logging.  "Raising an alert" should happen when the pH is reaching target, whether I'm standing there with my cellphone, or sound asleep in bed.  It does no good for me to have the definition of "Raising an Alert" to be clicking a button on the cellphone while I'm standing right next to the thing.  I could just as well use a hand-held pH meter in this use case.  Similarly, data logging needs to happen while I'm up in the woods gathering ramps and mushrooms, not just when I happen to be standing next to the thing with my cellphone to click a button on my cellphone to say "ok, email a CSV to whomever now."  

Admittedly, we have learned a lot about the evolution of pH and Temperature in our yogurt in different phases of production by sticking a Halo probe in it and monitoring it intermittently when we're there, but...we need pro-active alerts and continuous logging, even when we're not hanging around the creamery.  That being said, the Halo hardware is seriously awesome. 

Anyway, after evaluating this Hanna unit in great and gory detail, we realized we'd either have to completely reverse engineer the firmware on the Halo's BLE chip (fun!) and the client software on the Android devices (two decompiles and it was done),  or simply build our own sensors and data infrastructure (more fun!).  It's entirely possible that Hanna will release updated firmware and Android/iPhone/Raspberry Pi code to make this Hanna probe a unit that works well and plays well with a wider variety of use cases. 

## Two Designs to Solve the problem

In the mean time, we build our thing, since our good night's sleep depends on it.  

### Marque 1 pHaTnet design

The following picture gives an overview of how the pHaTnet pH and Temperature sensors currently work in 'production' mode.  Each sensor's probe is stuck into a jar of yogurt (or curing meat, or cheese, or vinegar, or sauerkraut) as it ferments at a perhaps ideal (perhaps not) temperature on the interior of the product.  Ambient temperature can be measured and tracked by other means (e.g. on the Pi Zero W base stations) but the interior product temperature often has a substantial lag when moved say from the incubator to the cooler or affinage facility.  

![](https://github.com/fnocci/pHaTnet/blob/master/docs/overview.png)

Right now we just append the pH or Temperature as text to the URL of an Eddystone beacon. As the project develops, we'll have bespoke GAP and GATT profiles burned into the sensors' nRF5 chip, and code to handle calibration and batch registration to the device UUID, and more sophisticated power management. A side benefit of the low transmission power of Bluetooth Low Energy (BLE) is that the gateway can distinguish which room in the plant the product is in at any time by the RSSI of the GAP packets received from each sensor at each of the Pi Zero W's. 

### Marque 2 pHaTnet design: Enter the Blockchain

Any data that can be easily changed can also be easily challenged in a regulatory setting.  Hence, we started looking for ways to tamper-proof these data as they're being gathered and sent up for recording through servers higher up on the food chain.  Hence, we need to sign data as it is being produced, and add its tranfer to an immutable record.  

While there are many blockchain 'platforms' and services that say they can help us accomplish this, in an embedded environment like IoT, we are not always guaranteed of having any internet connectivity at all, we're primarily running on low-power ARM devices, and we can't even guarantee that all parts of our disconnected network will always be connected to each other.  

Better suited to this agricultural IoT context are permissioned, private blockchains such as [Vegvisir] (https://ieeexplore.ieee.org/document/8416377) which, rather than propagating the whole chain to every node on the network after an update, distal low-powered nodes only add what signed data they see retrieve to their own provisional Directed Acyclic Graph. As these are sent up to a 'supernode' (in our case the Raspberry Pi 3 Base station), a _Proof-of-Witness_ consensus can be reached as to which blocks belong on the _support blockchain_. 

 
![](https://github.com/fnocci/pHaTnet/blob/master/docs/pHaTPi_diagram2.jpg)

## The Future of Fermented Foods

In cheese affinage and the curing of meat, the ambient humidity in the cave must be monitored as well.  Likewise, pH and ORP sensors can be used to monitor the strength of Peracetic Acid (PAA) mixes in floor foam, commercial dishwashers used as smallware sanitation devices, air foggers and premixed PAA dispensing hoses for sanitizing floors, walls and large equipment such as pasteurization vats, dairy pipelines and hoses. 

Furthermore, for FSMA compliance, lab and finished product refrigerators and freezers must be logged as well. Moreover, in pasteurizing dairy plants, specific operator actions and annotations must happen when the vat reaches pasteurization temperature, half an hour later and then when it comes down to culturing temperature.  The time for dairy operator intervention should be alerted rather than guesstimating the time it should happen, then polling.  

