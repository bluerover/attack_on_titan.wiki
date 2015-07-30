Welcome to the attack_on_titan wiki!

##In field Longevity and SD-Card lifecycle 

the longevity of the product can be attributed to the SD card lifecycle. Thus, we want to minimize the amount of Persistent I/O that is performed to ensure multi year lifespan in the field.  For the state dictionary, sacrificing reboot survival but maintaining process failures seems like a fair tradeoff for in-field longevity.  In this case, the shelve module should leverage a tmpfs file location allocated with an upper limit of X mb to prevent memory starvation and swapping.  

More so, the rabbitmq if marked persistent should be carefully considered.  It may perhaps be more intelligent to maintain a scrolling log file rather then performing both write and update operations over the same areas of the SD card. 

Information with respect to tmpfs can be found here:http://www.zdnet.com/article/raspberry-pi-extending-the-life-of-the-sd-card/
