# Home-Media-Server

## Objective

This lab was to develope and maintain my own home media server and digitize any non-copywritten media I had on physical media

### Skills Learned

- Familiarity with more advanced Bash Commands 
- Familiarity with Ubuntu Server commandline

### Tools Used

- Ubuntu Server ISO Image
- BalenaEtcher
- Repurposed Laptop 

## Steps

- Download Ubuntu Server ISO image
- use BalenaEtcher to convert ISO image to a bootable drive
- Note this drive will be completely wiped but is usable for storage if desired for future use, this only requires reformatting of the drive using diskpart.
- boot laptop from bootable drive
- follow necessary instructions to finish install
- This model laptop has no RJ45 jack and I had no USB A to Ethernet adapter on hand so I found the proper drivers needed to install onto a usb drive and manually install them to the server
- Mount the drive using sudo mount /dev/sdb1 /mnt/usb (sdb1 may differ and should be checked using lsblk)
- Run the standard sudo apt update and sudo apt upgrade commands
- The Advanced package tool does the hard work
- Set IP Address as static by typing sudo nmtui
- Note I tried this several times with several different ways nmtui was by far the simplest
- Enter routing information as desired I selected an address at the high end of my subnet range because I have not entered any reservations in my router I do recommend setting an IP reservation however my router currently lacks the functionality to do so 
- For my media distribution platform I chose plex, likely the most widely known for this type of project in hopes of ease of use and reliability.
- If needed add the repository using curl https://downloads.plex.tv/plex-keys/PlexSign.key | sudo apt-key add -
echo "deb https://downloads.plex.tv/repo/deb public main" | sudo tee /etc/apt/sources.list.d/plexmediaserver.list
sudo apt update
- sudo systemctl start plexmediaserver & sudo systemctl enable plexmediaserver do as they say 
- Access Plex by typing xxx.xxx.xxx.xxx:32400/web into search bar replacing x's with your ipaddress
- set up account
- give access to directories Plex needs to access Media
- and just like that your up and running
- I tested this with a media file I had on my pc by moving it to the server then accessing it by pc without issues b4 ripping content and implementing that into a shared folder for plex
- NOTE only rip media that is not subject to copywrite claims like home movies or public domain material
- Finally move any desired media to directories selected to share with plex

