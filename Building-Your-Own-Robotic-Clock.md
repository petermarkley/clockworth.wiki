# Intro

Clockworth is a robotics project, which means that it combines both hardware and software.

# Hardware

## Functioning Parts

For all brand-new parts, plan on a budget of at least $160.

| Item                                    | Qty | Approx. Price  |
| --------------------------------------- |:---:| ------:|
| Raspberry Pi 3 Model B+                 |  1  |    $40 |
| Power Supply, 5V 3A Micro USB           |  1  |     $6 |
| Parallax Feedback 360° High Speed Servo* |  2  |    $28 |
| USB Audio Interface                     |  1  |     $8 |
| Small Computer Speakers                 |  1  |     $9 |
| AC USB-A Power Adapter (if needed for speakers) | 1 | $5 |
| MicroSD Card, 16GB or bigger            |  1  |    $12 |
| Raspberry Pi Case                       |  1  |     $5 |
| Clock Movement Kit (with 2 movements)   |  1  |     $9 |
| PCB Wires with Individual Pin Header Sockets | 6 | *n/a* |
| **Total**                               |     |   **$150** |

**Warning:** The servo motors are the most specific, non-substitutable part. The code in Clockworth is designed to work with the model called "Feedback 360° High Speed Servo" (#900-00360) made by the brand Parallax. If you buy motors with a different spec sheet, you will need to edit the code in `build/face.c` to properly control the new motor.

The motors being high-speed is actually detrimental to our design goals. This results in the clock hands being a little clumsy in their movements and directional precision. However, these motors were chosen for the feedback signal they give. As long as we maintain a 1:1 net gear ratio between servo and clock hand, the feedback allows our software to know where the hand is pointing so that it can calibrate itself, and never require manual intervention.

The way to fix the clumsiness of the hands would be to gear it down, which unfortunately would spoil our 1:1 gear ratio and undermine the whole purpose of having a feedback signal. 😢 If anybody out there finds a 360° servo motor with a feedback signal that's manufactured for low-speed high-precision movement, maybe they could improve on my design.

Until then, I think the clumsiness of the hands adds something to the charm and makes it more subtly apparent that it's a cool robot. After all, you can tell time from it with plenty of precision for an art project.

## Tools Needed

* Wire-cutters.
* Soldering iron with solder.
* External monitor / keyboard / mouse, for initial setup of Raspberry Pi.

## Assembly

The wire-cutters and soldering iron are necessary because you need to do some cable-splicing on the feeds from the servo motors, to separate them. They are manufactured with the power/ground/control wires attached in a row, which doesn't work for our needs.

Replace the ends of the conjoined wires with six individual pin header sockets.

Next, choose which motor you want to use as the hour hand and minute hand. The wires should attach to the [Raspberry Pi header pins](https://pinout.xyz/#) as follows:

| Clock Hand | Wire           | Color  | Physical Pin No. | Name     |
| ---------- | -------------- | ------ | ----------------:| -------- |
| Hour       | Power          | Red    |                2 | 5V Power |
| Hour       | Ground         | Black  |               14 | Ground   |
| Hour       | Feedback       | Yellow |               16 | GPIO 23  |
| Hour       | Control Signal | White  |               18 | GPIO 24  |
| Minute     | Power          | Red    |                4 | 5V Power |
| Minute     | Ground         | Black  |                9 | Ground   |
| Minute     | Feedback       | Yellow |               11 | GPIO 17  |
| Minute     | Control Signal | White  |               13 | GPIO 27  |

## Housing

This part is the least prescriptive, and most aesthetically significant. Find a working clock that suits your taste, with room inside for the robotic parts. The fully assembled functioning parts will need a depth of 60mm (2.36 inches), and a width/height of 20cm x 20cm (8"x8").

That's very thick, I know. 😢 The mechanics of the servo motors are the most unyielding requirement.

# Software

**Note:** These instructions are for Raspberry Pi OS version Buster.

## Initial Setup

First, you need to [install Raspberry Pi OS](https://www.raspberrypi.org/software/) on the Micro SD card. Then, hook everything up, including a temporary monitor/keyboard/mouse, and as the last step attach the power supply. This will turn on the Raspberry Pi.

Follow the setup prompts in the graphical interface until they're finished. This should include `sudo apt-get update`, `sudo apt-get upgrade`, and finally a reboot.

## Sound

Make sure your USB audio interface is connected. Right-click the speaker icon on the menu bar and choose the USB device from the list.

## Install Packages

You will need to install the following using `apt-get`:
* `php`
* [`libasound2-plugin-equal`]
* `pigpio`
* `ntp`

Combined into one command:

```
sudo apt-get install php pigpio ntp
```

## Custom Installations

To get Clockworth running, you will need a handful of utilities from outside the Raspberry Pi OS software repositories.

They have the following dependency structure:

```
Clockworth
  |
  ├── Sunwait
  |
  └── Git-LFS
        |
        └── Golang
```

### Golang

Download Go version 1.10.

```
wget https://storage.googleapis.com/golang/go1.10.linux-armv6l.tar.gz
```

Extract and install.

```
sudo tar -C /usr/local -xzf go1.10.linux-armv6l.tar.gz
sudo ln -s /usr/local/go/bin/go /usr/bin/go
mkdir /root/gocode
```

### Git-LFS

Dependencies:
* Golang (needed to download/compile/install)

We need root privileges for this part:

```
sudo -s
```

Set this environment variable:

```
export GOPATH=/root/gocode
```

Download Git-LFS:

```
go get github.com/github/git-lfs
```

Compile:

```
cd /root/gocode/src/github.com/git-lfs/git-lfs/
make
```

Install:

```
cp -p /root/gocode/src/github.com/git-lfs/git-lfs/bin/git-lfs /usr/bin/
```

Return to the default user privilege level, and run `git lfs install`:

```
exit
git lfs install
```

### Sunwait

Let's make a work space in our home directory:

```
mkdir ~/bin
cd ~/bin/
```

Download:

```
git clone https://github.com/petermarkley/subwait.git
```

This may prompt you for a Github username/password. If you have trouble, you can always download as a ZIP file instead. The only downside is that you can't later pull updates using Git:

```
wget https://github.com/petermarkley/sunwait/archive/refs/heads/master.zip
unzip master.zip
mv sunwait-master sunwait
```

Compile:

```
cd sunwait/
make
```

Install:

```
sudo cp -p sunwait /usr/bin/
```

### Clockworth

Dependencies:
* Git-LFS (needed to download/install)
* Sunwait (needed to run properly)

#### Downloading

I like to put Clockworth in the pre-established `~/Music` directory:

```
cd ~/Music/
git clone https://github.com/petermarkley/clockworth.git
```

**Note:** Because Clockworth uses Git-LFS, in this case downloading as a ZIP file [will *not* work](https://github.com/git-lfs/git-lfs/issues/1648#issuecomment-260395890). This will result in [pointer files](https://github.com/git-lfs/git-lfs/blob/master/docs/spec.md) instead of real ones.

If the download worked properly, you should see larger file sizes in the `sounds/drafts/` and `art/` directories:

```
 $ ls -lh art/
total 13M
-rw-rw-r--. 1 pi pi 2.9M Sep  3  2020 clockworth-engraving-4K.jpg
-rw-rw-r--. 1 pi pi 755K Sep  3  2020 clockworth-engraving-HD.jpg
. . .

 $ ls -lh sounds/drafts/
total 91M
-rw-rw-r--. 1 pi pi 2.0M Sep  3  2020 christ_arose-dawn.wav
-rw-rw-r--. 1 pi pi 1.7M Sep  3  2020 christ_arose-dusk.wav
-rw-rw-r--. 1 pi pi 2.7M Sep  3  2020 count_your_blessings.wav
. . .
```

If the download did *not* work, you will see very small files instead:

```
 $ ls -lh art/
total 52K
-rw-rw-r--. 1 pi pi 132 Sep 13  2020 clockworth-engraving-4K.jpg
-rw-rw-r--. 1 pi pi 131 Sep 13  2020 clockworth-engraving-HD.jpg
. . .

 $ ls -lh sounds/drafts/
total 92K
-rw-rw-r--. 1 pi pi 132 Sep 13  2020 christ_arose-dawn.wav
-rw-rw-r--. 1 pi pi 132 Sep 13  2020 christ_arose-dusk.wav
-rw-rw-r--. 1 pi pi 132 Sep 13  2020 count_your_blessings.wav
. . .
```

#### Compile Servo Controller

From `/home/pi/Music/clockworth`, go into the `build` directory and run `make`:

```
cd build/
make
```

At this point, you should be able to run `./face home print` and watch the servo motors orient themselves to their origin point.

Go ahead and put a notch or score mark at the top so that you can attach the hands in the proper positions later.

#### Test Chime Output

You should also be able to trigger a chime sound directly, to test the speaker output:

```
aplay /home/pi/Music/clockworth/sounds/drafts/westminster_15.wav
```

If there is no sound, check your speaker cables/volume and system audio configuration (see Sound section above).

#### System Services

From `/home/pi/Music/clockworth`, go into the `system` directory:

```
cd system/
```

Install both `systemd` services:

```
sudo cp -p ./clockworth-*.service /etc/systemd/system/
sudo systemctl enable clockworth-face.service
sudo systemctl enable clockworth-tick.service
```

Enabling the service means that it will start automatically on reboot. If you want to start them now, you may need to do that separately:

```
sudo systemctl start clockworth-face.service
sudo systemctl start clockworth-tick.service
```

The servo motors should now point to the correct time, and your clock should start ticking.

#### Chimes

The chiming is a separate system, since there's no persistent process that needs to run all the time.

First, while we're still in `/home/pi/Music/clockworth/system`, copy the configuration file to your home directory:

```
cp -p ./config.json ~/.clockworth.json
```

If you want to make changes to the configuration file, you can do so now by editing `~/.clockworth.json`. There is an in-progress GUI for this [here](https://github.com/petermarkley/clockworth-conf), but for now you'll need to use a text editor.

At the very least, you should edit this line of the config file with your own GPS coordinates, so that you don't hear sunrise and sunset chimes at inappropriate times of the day:

```
"location": "48.876667S 123.393333W",
```

Make sure to use the same coordinate format so it's compatible with Sunwait. From the output of `sunwait help`:
> latitude/longitude coordinates: floating-point degrees, with [NESW] appended.

Now basically, all we need is a cron job that runs every minute from a PHP file in the Clockworth `scripts/` directory. We will also point it to the config file you just made.

```
crontab -e
```

Enter the following line:

```
* * * * * /usr/bin/php /home/pi/Music/clockworth/scripts/chime.php -f /home/pi/.clockworth.json -v -l  >>/home/pi/.clockworth.log 2>&1
```

This will create a log file in your home directory. To prevent it from growing indefinitely, you can add another line, describing a job to truncate the log file:

```
* * * * * /usr/bin/tail -n 1024 /home/pi/.clockworth.log > /home/pi/.clockworth.log~ && mv /home/pi/.clockworth.log~ /home/pi/.clockworth.log
```

**Note:** Make sure that everything is in full paths, instead of relative. The cron job environment is different from the command line environment, so ambiguity can create problems.

#### Checking Chime Logs

The log file at `/home/pi/.clockworth.log` should have a single line for every chime event. Here is an example:

```
2021-05-08 01:45:02 pm: Playing file "/home/pi/Music/clockworth/sounds/drafts/westminster_45.wav" from event "Westminster Quarters → Quarter Hours → Three-Quarter-Hour"
```

More verbose output can be achieved by leaving the `-v` flag but omitting the `-l` flag in the cron job.

## Read-Only Root

Once you're done with everything else, and you're 100% sure that it's working, I highly recommend that you follow [this guide](https://blockdev.io/mini-guide-read-only-raspberry-pi-without-nfs/) to make your Raspberry Pi boot in read-only mode. This will help prevent wear on the Micro SD card, or file system corruption from accidental outages. It can also protect against any accidental changes to the software configuration.

**Note:** If you have a significantly different version of Raspbian or Raspberry Pi OS, _**proceed with caution!**_ You may need to find and use a more recent guide that's written for your version of the operating system!

If you do use the guide linked above, as an additional step (not shown in the guide) consider editing your `/etc/fstab` file and commenting out the line that tells it to mount `/boot`. Just add a pound sign `#` at the beginning of the line.

Original:

```
PARTUUID=334dade7-01  /boot           vfat    defaults          0       2
```

Edited:

```
# PARTUUID=334dade7-01  /boot           vfat    defaults          0       2
```

# Enjoy!

That's it! Find a nice place to put your new robotic clock, and enjoy the embiance. 😎