Part 1: Install VirtualBox
Step 1.1: Download VirtualBox
Go to: https://www.virtualbox.org/wiki/Downloads
Download: VirtualBox 7.x platform package for Windows hosts
Also download: VirtualBox Extension Pack (same page, same version number)
Step 1.2: Install VirtualBox
Run the installer. Accept all defaults. When it asks about network interfaces and USB, click Yes/Install. If Windows Defender asks, allow it.
Step 1.3: Install Extension Pack
Open VirtualBox. Go to: File → Tools → Extension Pack Manager → Install → select the .vbox-extpack file you downloaded → Install → Agree to license.
______________
Part 2: Download Ubuntu 22.04
Go to: https://ubuntu.com/download/desktop
Download: Ubuntu 22.04.x LTS (the .iso file, about 5GB)
Why 22.04 specifically: FINN 0.9 was built and tested on Ubuntu 22.04. Ubuntu 20.04 also works but 22.04 is the safer choice. Ubuntu 24.04 has known conflicts with the Docker version FINN requires.
______________
Part 3: Create the Ubuntu Virtual Machine
Step 3.1: New VM
Open VirtualBox → Click New
Fill in:
•	Name: StreamBEVNet-FINN
•	Folder: anywhere with 150GB+ free space
•	ISO Image: select the Ubuntu 22.04 .iso you downloaded
•	Check: Skip Unattended Installation (important — do it manually)
•	Click Next
Step 3.2: Hardware settings
•	Base Memory: 8192 MB (8GB minimum — FINN HLS needs this) 
o	If your PC has 32GB RAM, set 16384 MB for faster builds
•	Processors: 4 (or half your CPU cores, whichever is less)
•	Enable EFI: leave unchecked
•	Click Next
Step 3.3: Virtual Hard Disk
•	Create a Virtual Hard Disk Now
•	Size: 150 GB minimum 
o	The FINN Docker image alone is 8.7GB, Vivado is 80GB, workspace needs room
o	If you have space, set 200GB
•	Click Next → Finish
Step 3.4: Extra VM settings before first boot
Right-click your new VM → Settings:
Display:
•	Video Memory: 128 MB
•	Enable 3D Acceleration: checked
System → Processor:
•	Enable PAE/NX: checked
•	Enable Nested VT-x/AMD-V: checked (critical for Docker)
USB:
•	Enable USB 3.0 Controller
Shared Clipboard: Bidirectional (so you can copy-paste between Windows and Linux)
Click OK.
______________
Part 4: Install Ubuntu 22.04
Step 4.1: Start the VM
Double-click your VM → it boots from the Ubuntu ISO.
Step 4.2: Install Ubuntu
•	Click Install Ubuntu
•	Keyboard layout: English (or your preference)
•	Updates: Normal installation, check both download options
•	Installation type: Erase disk and install Ubuntu (this is inside the VM, not your real PC)
•	Your name: anything
•	Username: joban (or your name, no capitals, no spaces)
•	Password: something you will remember
•	Click Install Now → Continue → wait ~20 minutes
Step 4.3: Post-install
When it finishes, click Restart Now. When it says "remove installation medium", just press Enter. Ubuntu boots.
Step 4.4: First boot configuration
Skip all the setup screens (don't sign in to Ubuntu account, skip livepatch, etc.).
Open a Terminal (Ctrl+Alt+T) and run:
# Update everything first
sudo apt update && sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl wget git unzip zip htop nano build-essential

# Install VirtualBox Guest Additions for better screen resolution and shared folders
sudo apt install -y virtualbox-guest-additions-iso
sudo mount /usr/share/virtualbox/VBoxGuestAdditions.iso /mnt
sudo /mnt/VBoxLinuxAdditions.run
sudo umount /mnt

# Reboot to apply
sudo reboot
After reboot, you can now resize the VM window and Ubuntu's screen will follow.

#Install CMake
sudo apt install cmake

# Install required XML development library
   sudo apt install libtinyxml-dev
 
# Install CGAL and development libraries
  sudo apt install libcgal-dev
  
# Install additional development tools
  sudo apt install build-essential git
______________
Part 5: Download openEMS
Step 5.1: Clone the official openEMS repository with its submodules:
git clone --recursive https://github.com/thliebig/openEMS-Project.git
Step 5.2: Enter the project directory
cd openEMS-Project

_________________
Part 6: Build and Install openEMS
Step 6.1: The automatic installation script was used
./update_openEMS.sh ~/opt/openEMS-python
Step 6.2: For Python support
./update_openEMS.sh ~/opt/openEMS-python --python

__________________
Part 7: Python Installation Check
Step 7.1: Python support was verified using
python3 -c "import openEMS; print('openEMS Python OK')"
## Expected output:
--> openEMS Python OK

___________________
Final Part 8: Installation Result
 The terminal displayed:
---> build successful, cleaning up tmp dir ...
    openEMS and all modules have been updated successfully...

-------> Useful Commands are:
        # pwd = To check the current directory
        # ls  = List files
        # cd ~/openEMS-Project = Enter the openEMS project 
        # git pull --recurse-submodules = Update an existing openEMS source tree:
        # ./update_openEMS.sh ~/opt/openEMS-python --python = Rebuild/update openEMS:


#### REFERENCES -:
 Official openEMS GitHub repository: https://github.com/thliebig/openEMS-Project⁠�
Official openEMS installation documentation: https://docs.openems.de/install/clone-build-install.html⁠�
Official openEMS Python installation documentation: https://docs.openems.de/python/install.html⁠�
openEMS first-steps/installation verification: https://wiki.openems.de/index.php/Tutorial%3A_First_Steps.html⁠�
                 
        


  






