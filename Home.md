Welcome to the photoframe-build wiki!

# The big picture / desired functionality
A digital photo frame for my mother.
* Connected to her home WLAN
* I want to be able to upload photos remotely.
* It should be possible for other authorized persons (siblings) to upload their photos.
* Remote administration. I don't want to have to be in her living room to fix problems or adjust things.
* It should be easy for mother to add her photos too. All taken using an iPhone.

# Implementation (planned)
* A computer screen with custom wooden frame, Raspberry Pi attached to the back side. Only AC power connection required.
* Wireguard connection to my home network for reliable remote service.
* Use the USB hub in the screen for connecting a keyboard/USB-sticks with photos.
* Web-based backend administration (comes with PictureFrame?)
* Photos are uploded by people sharing read-only GDrive/OneDrive/Dripbox links with photo folders, which then are synced regularly to the SD-card.
  * How to handle deletions?
* Running Samba is a good idea to manage the actual photos.

# Current hardware
* Raspberry Pi 3A+
* Sandisk Ultra 32 GB UHS-I
* Dell monitor

# Resources 
https://github.com/helgeerbe/picframe
https://www.thedigitalpictureframe.com/how-to-add-crossfading-slide-transitions-to-your-digital-picture-frame-using-pi3d/
https://www.thedigitalpictureframe.com/how-to-set-up-your-raspberry-pi-for-your-digital-picture-frame/

