### Debug Microsoft Pro Intellimouse

``pip install evdev``

``python -m evdev.evtest``
````
ID  Device               Name                                Phys                                Uniq
---------------------------------------------------------------------------------------------------------------
0   /dev/input/event0    Power Button                        PNP0C0C/button/input0                   
1   /dev/input/event1    Power Button                        LNXPWRBN/button/input0                  
2   /dev/input/event2    Microsoft Microsoft Pro Intellimouse Mouse usb-0000:08:00.4-1/input0               
3   /dev/input/event3    Microsoft Microsoft Pro Intellimouse Keyboard usb-0000:08:00.4-1/input1               
4   /dev/input/event4    Microsoft Microsoft Pro Intellimouse usb-0000:08:00.4-1/input1               
5   /dev/input/event5    Microsoft Microsoft Pro Intellimouse usb-0000:08:00.4-1/input1               
...
````
We need:
````
2   /dev/input/event2    Microsoft Microsoft Pro Intellimouse Mouse usb-0000:08:00.4-1/input0               
````