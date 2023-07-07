In this step, you will install pypilot. I'll describe three options:

 * Raspberry install
 * Tinypilot install
 * Openplotter install

# Raspberry install
This installation is for if you are technically interested in what pypilot is and how it works. You need a clean raspberry with a fresh raspbian operating system on it. In my case, I used a raspberry 3 model b+, and I installed Raspberry Pi OS, the bullseye version. Just follow the Getting Started section on the raspberry site.

Once running, use the Raspberry Pi Configuration tool (under Raspberry -> Preferences; in an ssh session type `sudo raspi-config`) to _enable_ I2C, SPI and Serial Portinterfaces and _disable_ Serial Console. For myself, I also enable SSH and VNC at this point. Don't forget to reboot.

Then, read the readme on https://github.com/pypilot/pypilot. Once you click this link, you are on sacred grounds: this is the place in the whole world where you will find the authoritative source code of pypilot. So you'd better read this readme religiously.

After that, you know what to do:

```
git clone https://github.com/pypilot/pypilot
cd pypilot
sudo python3 setup.py install
```

This will run for a while, and it should end like this:

```
Installing pypilot script to /usr/local/bin
Installing pypilot_web script to /usr/local/bin
Installing pypilot_hat script to /usr/local/bin
pi@raspberrypi:~/pypilot $
```

I selected these lines so you see these 3 executable scripts are created for you: pypilot, pypilot_web and pypilot_hat. 

You can run these 3 scripts at the prompt. Obviously not at the same prompt, but if you run them in 3 different terminals, you can see exactly what happens. For the purpose of this workbook, I'd recommend you do so. This output is not there to bully or scare you - no - it's there to educate you.

The pypilot_web script gives you a browser based interface at port 8000. So if you navigate to http://your_pi:8000, you'll see something like this; it is a simple autopilot interface.

The pypilot_hat script gives you a browser based interface at http://your_pi:33333; this is a hardware configuration tool. Just short a GPIO pin to ground and see what happens in the interface.

The pypilot script is the actual autopilot and should ba running at all times. You interact with it using an using a user interface and pypilot_web, that we just saw, is one of them.

Now If you really want these 3 services to start automatically at boot time, follow these instructions:

```
sudo cp scripts//debian/etc/systemd/system/* /etc/systemd/system/
sudo systemctl enable pypilot
sudo systemctl enable pypilot_web
sudo systemctl enable pypilot_hat
sudo systemctl start pypilot
sudo systemctl start pypilot_web
sudo systemctl start pypilot_hat
```

In Openplotter, this is dead easy. Referring to the story above, this will install the pypilot software component, and the openplotter User Interface component.

* The top left corner shows a raspberry icon. This is your start menu. When I say Raspberry, I mean this icon.
* Click Raspberry&#8594;Openplotter&#8594;Settings. In the first tab, you will see a list of Openplotter apps. You will see ‘Press refresh’ at least 7 times in your screen, so don’t ignore it. It is this button:

<p align="center"><img src="https://user-images.githubusercontent.com/17980560/110821208-25710f00-8290-11eb-80f0-70bf8b9ef610.png"/></p>

* At this point, the Settings panel will hang. It hangs because it is trying to access the internet. You can now try to act like a smart IT professional, trying something for which you don’t have to get off your chair, or you can get yourself a good old ethernet cable and stick it in the raspberry. For the sake of getting on with it, I suggest the latter. The screen will refresh with version numbers.
* Scroll down to Pypilot, click it, install it, say yes. It will take a few minutes. You will have ample time to get yourself a cup of tea.
When it’s done, you will see a new menu item Raspberry&#8594;Openplotter&#8594;Pypilot. Click it. This brings up your first pypilot User Interface, the openplotter user interface.

<p align="center"><img src="https://user-images.githubusercontent.com/17980560/110822041-f6a76880-8290-11eb-9a82-f24b67e2c4a7.png"/>
<br><i>not good</i></p>

* You will see 3 things that are wrong here. First, it ‘failed to detect an IMU’. I told you: pypilot needs an IMU. The IMU needs to be hooked up with 4 wires to the raspberry GPIO header. If you are smart, you ordered one in advance from the pypilot store, and you just stick it right-way-up onto the gpio header. If you think you were smart and you ordered some clone from some iffy online store, you need to solder wires to connect 3v3, SCL, SDA and GND and keep your fingers crossed.
 
<p align="center"><img src="https://user-images.githubusercontent.com/17980560/110822270-31110580-8291-11eb-8fc6-72dd6e42b019.png"/></p>

* The bottom line on the screen says you need to enable i2c. Go to Raspberry&#8594;Preferences&#8594;Raspberry Pi configuration, click the Interfaces tab, and enable i2c. Go back to the pypilot user interface and click Refresh. It will now see the IMU. 
* Finally, change 'Disabled' to 'Autopilot'. When the changes are applied, you have a running pypilot! Don’t let your tea grow cold.

<p align="center"><img width="80%" src="https://user-images.githubusercontent.com/17980560/112214726-d2983f80-8c1f-11eb-8a0f-6716891fa542.png"/>
<br><i>good</i></p>

## PLEASE NOTE:
<table border="1" width="100%"><tr><td>
At the time of writing, the openplotter install as described above still yields a very old version of pypilot (0.16) which is incompatible with other software components. I'm deliberately vague here, because you are supposed to read carefully through all the steps of this workbook, and not stop at this step. So carry on reading - later you will find out how to update the archaic version that is installed by openplotter with the latest version of pypilot.</td></tr></table>

```
git clone https://github.com/pypilot/openplotter-pypilot
cd openplotter-pypilot/
sudo python3 setup.py install
sudo pypilotPostInstall
openplotter-pypilot
```

***

[Step 3: The openplotter user interface >>>](Step-3-The-openplotter-user-interface)