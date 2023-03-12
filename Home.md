![](./media/image1.png){width="8.490872703412073in"
height="10.9842104111986in"}

4ID3 - IoT Devices and Networks

Lab 3
![7169f774b114a30bc9ad903107c3746f](https://user-images.githubusercontent.com/122742601/224577265-13d4cc78-1430-443c-96e0-aa8d1559ac82.png)

Communicating Sensor Data over a Bluetooth Network

Adam Sokacz, Ishwar Singh, and Salman Bawa

Sponsored by [*Future Skills Center, Canada*](https://fsc-ccf.ca/) and
[*McMaster W Booth SEPT*](https://www.eng.mcmaster.ca/sept)

> Group Number:
>
> Name, Student Number:
>
> Name, Student Number:
>
> Name, Student Number:
>
> Submission Date:

# Objective

# In this lab, sensor data will be read, encoded, and transmitted to a nearby PC using the IoT access technology Bluetooth Classic. This data will then be parsed and routed to both a public MQTT server for use in NodeRED, and a locally run MongoDB database for data storage and analysis. {#in-this-lab-sensor-data-will-be-read-encoded-and-transmitted-to-a-nearby-pc-using-the-iot-access-technology-bluetooth-classic.-this-data-will-then-be-parsed-and-routed-to-both-a-public-mqtt-server-for-use-in-nodered-and-a-locally-run-mongodb-database-for-data-storage-and-analysis. .TOC-Heading}

# Contents {#contents .TOC-Heading}

[Objective [2](#objective)](#objective)

[Feedback [3](#feedback)](#feedback)

[Additional Resources [3](#additional-resources)](#additional-resources)

[Pre-Lab Questions [4](#pre-lab-questions)](#pre-lab-questions)

[Post-Lab Questions [4](#post-lab-questions)](#post-lab-questions)

[Exercise A Results: [5](#exercise-a-results)](#exercise-a-results)

[*Optional:* Exercise B Results:
[5](#optional-exercise-c-results)](#optional-exercise-c-results)

[Setting up the Workspace
[6](#setting-up-the-workspace)](#setting-up-the-workspace)

[Reading Sensor Data [13](#reading-sensor-data)](#reading-sensor-data)

[Transmitting Over Bluetooth
[24](#transmitting-over-bluetooth)](#transmitting-over-bluetooth)

[Viewing a Bluetooth Serial Device
[30](#viewing-a-bluetooth-serial-device)](#viewing-a-bluetooth-serial-device)

[Exercise A [35](#exercise-a)](#exercise-a)

[Parsing Data using Python
[36](#parsing-data-using-python)](#parsing-data-using-python)

[Installing Python [36](#installing-python)](#installing-python)

[Installing VSCode [37](#installing-vscode)](#installing-vscode)

[MQTT Routing [41](#mqtt-routing)](#mqtt-routing)

[Verify MQTT [47](#verify-mqtt)](#verify-mqtt)

[Exercise B [48](#exercise-b)](#exercise-b)

[Exiting the Python Application
[48](#exiting-the-python-application)](#exiting-the-python-application)

[*Optional:* Connecting to a Database
[50](#optional-connecting-to-a-database)](#optional-connecting-to-a-database)

[Exercise C [58](#optional-exercise-c)](#optional-exercise-c)

[Pushing Changes to GitHub
[59](#pushing-changes-to-github)](#pushing-changes-to-github)

# Feedback

Q1 - What would you rate the difficulty of this lab?

*(1 = easy, 5 = difficult)*

  --------------------------------------------------------------------------
  **1**          **2**          **3**          **4**          **5**
  -------------- -------------- -------------- -------------- --------------

  --------------------------------------------------------------------------

Comments about the difficulty of the lab:

Q2 - Did you have enough time to complete the lab within the designated
lab time?

  -----------------------------------------------------------------------
  **YES**                             **NO**
  ----------------------------------- -----------------------------------

  -----------------------------------------------------------------------

Q3 - How easy were the lab instructions to understand?

*(1 = easy, 5 = unclear)*

  --------------------------------------------------------------------------
  **1**          **2**          **3**          **4**          **5**
  -------------- -------------- -------------- -------------- --------------

  --------------------------------------------------------------------------

List any unclear steps:

Q4 - Could you see yourself using the skills learned in this lab to
tackle future engineering challenges?

*(1 = no, 5 = yes)*

  --------------------------------------------------------------------------
  **1**          **2**          **3**          **4**          **5**
  -------------- -------------- -------------- -------------- --------------

  --------------------------------------------------------------------------

# 

# Additional Resources

**Lab GitHub Repo** ( <https://github.com/sokacza/4ID3> )

Arduino Programming Refresher ( <https://youtu.be/CbJHL_P5RJ8> )

Mosquitto MQTT Broker Tutorial ( <https://youtu.be/DH-VSAACtBk> )

NodeRED Fundamentals Tutorial ( <https://youtu.be/3AR432bguOY> )

ESP32 Overview ( <https://youtu.be/UuxBfKA3U5M> )

# Pre-Lab Questions

Q1 - In your own words, describe the master-slave messaging pattern.
What role does the master device play? What role do the slave devices
play? How many slave devices can be coordinated by a single master
device?

Q2 - Compare and contrast Bluetooth Classic vs BLE. What are advantages
and drawbacks of each technology?

Q3 - What layer of the OSI model does Bluetooth technology reside in?

Q4 - What is a network gateway? What characteristics must the device
have to be considered a gateway device?

# Post-Lab Questions

Q1 - What network topology would best describe the IoT network built in
this lab? Explain with a diagram.

Q2 - If the microcontroller is transmitting data to the PC, but the
Python script is not running, how does this impact what data is
accessible through MQTT?

Q3 - What is the theoretical range of Bluetooth Classic? How might this
impact its use in IoT networks?

Q4 - What is a relational database? What is a non-relational database?
How do they differ? What type of database is MongoDB?

Q5 - List 3 security concerns of this Bluetooth network. How might these
concerns be mitigated?

Q6 - Write a brief LinkedIn post about key learning takeaways from this
lab.

## Exercise A Results:

## Exercise B Results:

## *Optional:* Exercise C Results: 

# Setting up the Workspace

Each lab, we will be creating a new folder in the local git repository
that was created in the provided pre-lab to store and document
technologies that you have worked on.

Navigate to your local git repository for this course.

![](./media/image2.png){width="3.4588156167979003in"
height="0.5000699912510936in"}

![](./media/image3.png){width="6.187277996500438in"
height="2.4256944444444444in"}

Create a new folder named **Lab02**. Navigate inside this folder.

![](./media/image4.png){width="4.188083989501313in"
height="0.49207130358705164in"}

Create a new text file in the folder.

![](./media/image5.png){width="3.9351345144356955in"
height="3.0548501749781276in"}

Press **File \> Save as.**

![Graphical user interface, text Description automatically
generated](./media/image6.png){width="6.5in"
height="2.8694444444444445in"}

Save it as **Lab02.md**. Ensure that the **Save as type** is set to
**All files (\*.\*)**.

![](./media/image7.png){width="6.498862642169729in" height="2.49375in"}

Now, you should have two files, a **text file** and a **markdown file**.
Delete the text file.

![](./media/image8.png){width="6.187277996500438in"
height="2.4256944444444444in"}

![](./media/image9.png){width="6.185216535433071in"
height="2.424887357830271in"}

To open the markdown file, **right-click** and select **Open with**.
Choose **Notepad**.

![](./media/image10.png){width="5.431908355205599in"
height="3.013059930008749in"}

Writing markdown documents to explain your code is very similar to HTML.
A reference guide can be found here:

<https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax>

Write the following text in the markdown file and save it.

![](./media/image11.png){width="4.624265091863517in"
height="2.5131878827646545in"}

*\<h1\> 4ID3 Lab 02 - Bluetooth Communication\</h1\>*

*\<h2\>2023 - 01 - 24\</h2\>*

*In this lab, we explored using the BluetoothSerial library to*

*communicate sensor data from an ESP32 microcontroller to a PC.*

*The data was formatted as a JSON string and parsed by a Python*

*application on the PC. The data was then either published over*

*MQTT or inserted into a local MongoDB database for further analysis.*

**Save** the file.

Navigate to the **root folder** (*4ID3/, root main highest-level
folder*) of your local repository.

![](./media/image12.png){width="6.086312335958005in"
height="2.386111111111111in"}

**Right-click** in the root folder of your local repository and launch
**git bash**.

![](./media/image13.png){width="4.898852799650044in"
height="3.2839063867016622in"}

First, we need to add all the changes to the index that will be synced
with GitHub. This will be done with the git add command.

![](./media/image14.png){width="6.079430227471566in"
height="2.4642672790901137in"}

> *git add .*

The period '.' Is used as a shorthand for selecting all changes.

Next, when we are happy with the changes we chose to upload, we can use
the commit command to package them to be synced.

![](./media/image15.png){width="4.718585958005249in"
height="1.9305697725284339in"}

*git commit -m "Lab 2 folder"*

The '-m' flag stands for message, and it adds a message that explains
what changes were made.

Lastly, to sync your local git repository with GitHub, use the git push
command.

![Text Description automatically
generated](./media/image16.png){width="5.737228783902013in"
height="2.4094356955380576in"}

*git push origin main*

Now, log into GitHub and verify that the changes have been made.

![](./media/image17.png){width="6.5in" height="2.7087685914260717in"}

Now, if you are collaborating and wish to sync your local git repo with
the remote GitHub repo, use the git pull command. In this case, we see
that our local git repo is already up-to-date.

![Text Description automatically
generated](./media/image18.png){width="3.668150699912511in"
height="1.5404965004374453in"}

# Reading Sensor Data

The goal of this section of the lab is to read data from 2 sensors and
print them to the serial monitor, before we communicate to a server.

Launch the Arduino IDE and **Save as** into your lab 2 folder.

![](./media/image19.png){width="4.332180664916885in"
height="3.6401957567804026in"}![](./media/image20.png){width="3.427849956255468in"
height="3.0540310586176727in"}

The 2 sensors we will be using are as follows:

-   APDS9306 for Light Intensity

-   Si7020-A20 for Temperature

The APDS9306 library must be downloaded from GitHub. Navigate to the
following link:

<https://github.com/gmarti/AsyncAPDS9306>

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image21.png){width="6.5in"
height="3.5993055555555555in"}

Press **Code** \> **Download Zip.**

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image22.png){width="4.76593394575678in"
height="2.4186100174978127in"}

Navigate back to the **Arduino IDE**.

Navigate to **Sketch \> Include Library \> Add .ZIP Library**.

![Graphical user interface, text, application, email Description
automatically
generated](./media/image23.png){width="6.105018591426072in"
height="4.771499343832021in"}

Find and open the downloaded library.

![Graphical user interface, text, application, email Description
automatically generated](./media/image24.png){width="6.5in"
height="1.98125in"}

Create a new header file. Name this file **Lab02.h**.

![](./media/image25.png){width="4.491526684164479in"
height="2.965728346456693in"}

![](./media/image26.png){width="3.231868985126859in"
height="2.8794214785651793in"}

In this file, we will keep our dependencies, preprocessor macros, global
variables, and global objects.

![](./media/image27.png){width="5.956971784776903in"
height="4.124056211723534in"}

Lastly, lets instantiate some global objects for classes that we will be
using throughout the code.

This concludes the header file. Let's move back to the implementation
file.

Firstly, include our header file.

![](./media/image28.png){width="3.8943241469816274in"
height="2.1387576552930883in"}

Next, set up the void setup() function.

![](./media/image29.png){width="6.258611111111111in"
height="3.271742125984252in"}

Moving onto the void loop() function, it should be noticed that both the
Temperature and Light Intensity sensors are being polled in different
ways.

![](./media/image30.png){width="4.829212598425197in"
height="4.809634733158355in"}

To upload to the board, change the board to ESP32 Dev Module.

![](./media/image31.png){width="5.588277559055118in"
height="3.6445286526684164in"}

Leave the default communication settings the same, with the exception of
the COM port. Select the COM port that your microcontroller is connected
to.

![](./media/image32.png){width="4.639627077865267in"
height="3.952723097112861in"}

Uploading to the MacIoT board can be somewhat unintuitive. Follow the
following steps:

1 - Hold down **both** the **FLASH** and **RESET** buttons

![No description
available.](./media/image33.jpeg){width="2.6494488188976377in"
height="2.21875in"}

2 - After 2 seconds, **release** the **RESET** button. Continue to hold
the **FLASH** button

![No description
available.](./media/image34.jpeg){width="3.0416666666666665in"
height="2.4762740594925634in"}

3 - Once the code finishes compiling and begins to upload, **release**
the **FLASH** button.

![Text Description automatically
generated](./media/image35.png){width="6.5in"
height="1.1458333333333333in"}

![No description
available.](./media/image36.jpeg){width="4.572916666666667in"
height="3.5104166666666665in"}

A successful upload should look like this:

![](./media/image37.png){width="6.178444881889764in"
height="3.8027777777777776in"}

After the upload is complete (NOT DURING), launch the **Serial monitor**
to view the microcontroller output.

![Graphical user interface, application Description automatically
generated](./media/image38.png){width="1.6877351268591425in"
height="1.271010498687664in"}

![Graphical user interface, text, application, email Description
automatically
generated](./media/image39.png){width="4.008048993875765in"
height="2.2207666229221346in"}

# Transmitting Over Bluetooth

Navigate back to your **Lab02 folder**. **Copy** Lab02A and **rename**
it to **Lab02B**.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image40.png){width="6.5in"
height="2.3409722222222222in"}

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image41.png){width="6.5in"
height="2.3409722222222222in"}

Rename the constituent files.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image42.png){width="5.6428018372703415in"
height="2.5645811461067365in"}

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image43.png){width="6.5in"
height="2.9541666666666666in"}

Open the project in **Arduino IDE**.

Rename the header file import to match the new name.

![Graphical user interface, text, application Description automatically
generated](./media/image44.png){width="4.6099081364829395in"
height="3.00333552055993in"}

Modify the header file to include the built-in **BluetoothSerial**
library. Instantiate a serial object for use in the implementation file.

![](./media/image45.png){width="5.740384951881015in"
height="4.6462007874015745in"}

In the **setup()** function of the implementation file, use the
**begin()** method of the **SerialBT** object to initialize the
Bluetooth link.

![](./media/image46.png){width="6.5966699475065615in"
height="4.112451881014874in"}

In the **loop()** function of the implementation file, concatenate a
JSON object with your desired data. This JSON String is then interpreted
as a C-style character array and pushed into the Bluetooth output buffer
one element at a time.

![](./media/image47.png){width="6.5in" height="7.695517279090113in"}

Upload the modified project to your MacIoT board.

Open **Serial Monitor** and observe the serial output.

![Graphical user interface, text, application, email Description
automatically generated](./media/image48.png){width="6.5in"
height="3.5520833333333335in"}

#  

# Viewing a Bluetooth Serial Device

Navigate to the following URL and install **MobaXTerm Home Edition**.

<https://mobaxterm.mobatek.net/download-home-edition.html>

Choose the **Installer Edition**.

![Graphical user interface, text, application Description automatically
generated](./media/image49.png){width="6.5in"
height="3.046527777777778in"}

A **ZIP** file will be downloaded. This file must be extracted and the
**MSI** installer must be ran as **Administrator**.

![Graphical user interface, website Description automatically
generated](./media/image50.png){width="6.5in"
height="4.272916666666666in"}

![A screenshot of a computer Description automatically
generated](./media/image51.png){width="6.5in"
height="2.4520833333333334in"}

Install using the default options.

![Graphical user interface, text, application, email Description
automatically
generated](./media/image52.png){width="5.156969597550306in"
height="4.031812117235345in"}

Launch **MobaXTerm**.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image53.png){width="6.5in"
height="2.7583333333333333in"}

MobaXTerm is a feature filled application that is used to manage servers
and ports. We will be using it to open the Bluetooth serial port and
ensure that data is being transmitted between the MacIoT board and our
PC.

Before proceeding, enable Bluetooth on your PC and connect to the
microcontroller.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image54.png){width="6.5in"
height="2.8131944444444446in"}

Toggle Bluetooth **On** and press **Add device**.

![Graphical user interface, application Description automatically
generated](./media/image55.png){width="6.5in"
height="1.6430555555555555in"}

Choose **Bluetooth**.

![Graphical user interface, application Description automatically
generated](./media/image56.png){width="2.5123753280839893in"
height="2.8915168416447945in"}

Press on your microcontroller to connect.

![Graphical user interface, application Description automatically
generated](./media/image57.png){width="3.005148731408574in"
height="3.458652668416448in"}![A screenshot of a computer Description
automatically generated with medium
confidence](./media/image58.png){width="2.9867639982502188in"
height="3.4374956255468065in"}

Navigate back to **MobaXTerm** and press **Session**.

Select **Serial** from the top ribbon.

Choose a Bluetooth serial port. You may need to try all that are
available to find which one is transmitting.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image59.png){width="4.461445756780402in"
height="3.0009897200349958in"}

In my case, this ended up being **COM10** at **9600 baud**.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image60.png){width="6.5in"
height="3.7319444444444443in"}

## Exercise A

Modify the MacIoT code so that **Humidity** is read from the sensor,
formatted as a **JSON attribute**, and transmitted to MQTT.

*NOTE: The Python routing script will automatically parse the new
parameter*.

*IIC Humidity Command = 0xF5*

*IIC Humidity Address = 0x40 (same as temp)*

*What is JSON?: <https://www.w3schools.com/js/js_json_syntax.asp>*

# Parsing Data using Python

It may not be enough to view the data. We want to be able to act on the
data being sent, collect it over time, and visualize it on an HMI or
familiar format.

## Installing Python

Navigate to the following website and install the latest version of
Python 3.

<https://www.python.org/downloads/>

![Graphical user interface, website Description automatically
generated](./media/image61.png){width="6.5in" height="2.275in"}

Install using the default options. If there is a checkbox to **Add to
Path**, please **check this checkbox**.

![Graphical user interface, text, application, chat or text message
Description automatically
generated](./media/image62.png){width="4.913218503937008in"
height="3.0329669728783903in"}

![](./media/image63.png){width="3.648148512685914in"
height="2.9867432195975505in"}

![Graphical user interface, text, application Description automatically
generated](./media/image64.png){width="4.339107611548556in"
height="2.6785640857392825in"}

Once Python is installed, please **restart** your computer.

## Installing VSCode

Navigate to the following URL:

<https://code.visualstudio.com/download>

![Graphical user interface Description automatically generated with
medium confidence](./media/image65.png){width="6.5in" height="3.85in"}

Run the installer using the default install options.

Once installed launch VSCode.

Open the **Extensions** tab using the ribbon on the left-side.

![](./media/image66.png){width="6.5in" height="4.0256944444444445in"}

Search for **Python** and **Install** the one provided by **Microsoft**.

Within the **Lab02** folder, create a new folder named **Scripts**.

![](./media/image67.png){width="4.853323490813648in"
height="3.2303641732283466in"}

![A screenshot of a computer Description automatically
generated](./media/image68.png){width="6.5in"
height="2.9541666666666666in"}

Within VSCode, do **File \> Open Folder**.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image69.png){width="6.5in"
height="4.0256944444444445in"}

Open your local repository.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image70.png){width="6.5in" height="3.6625in"}

You should be able to see your **Scripts/** folder in the **File
Explorer** on the left-tab of your **VSCode Editor**.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image71.png){width="3.808033683289589in"
height="2.1123195538057744in"}

## MQTT Routing

The first script that we will write will parse the JSON string with our
smart device data and route it to its appropriate MQTT path.

Right-click and select **New File**.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image72.png){width="6.5in"
height="4.102083333333334in"}

Name it **btserial2mqtt.py**.

![Graphical user interface, application Description automatically
generated](./media/image73.png){width="3.1879451006124233in"
height="1.906515748031496in"}

Double-click to open it in the text editor.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image74.png){width="6.5in"
height="2.7055555555555557in"}

Copy out the following python script:

> *import serial*
>
> *import json*
>
> *import paho.mqtt.client as mqtt*
>
> *import time*
>
> *mqttIp = None*
>
> *mqttPort = None*
>
> *bluetoothCOM = None*
>
> *mqttIp = input(\"MQTT Broker IP: \")*
>
> *if(mqttIp == None or mqttIp == \'\'): mqttIp =
> \'test.mosquitto.org\'*
>
> *mqttPort = input(\"MQTT Broker Port: \")*
>
> *if(mqttPort == None or mqttPort== \'\'): mqttPort = 1883*
>
> *bluetoothCOM = input(\"Bluetooth COM (e.g. COM7): \")*
>
> *if(bluetoothCOM == None or bluetoothCOM == \'\'): bluetoothCOM =
> \'COM7\'*
>
> *print(f\'\\n\-\-\-\-\-\--\\nCONFIGURATION\\n\-\-\-\-\-\--\\nIP:
> {mqttIp}\\nPORT: {mqttPort}\\nBT COM: {bluetoothCOM}\')*
>
> *def on_connect(client, userdata, flags, rc):*
>
> *print(\"Connected to \"+str(rc))*
>
> *def on_message(client, userdata, msg):*
>
> *print(msg.topic+\" \"+str(msg.payload))*
>
> *client = mqtt.Client()*
>
> *client.on_connect = on_connect*
>
> *client.on_message = on_message*
>
> *print(\"Connecting to MQTT\")*
>
> *for x in range(7):*
>
> *print(\".\")*
>
> *time.sleep(0.7)*
>
> *client.connect(mqttIp, mqttPort, 60)*
>
> *print(\"Connecting to serial: \" + bluetoothCOM)*
>
> *time.sleep(1)*
>
> *try:*
>
> *ser = serial.Serial(bluetoothCOM, 9600)*
>
> *print(\"Bluetooth COM opened\")*
>
> *except:*
>
> *exit(1)*
>
> *while True:*
>
> *client.loop()*
>
> *cc=str(ser.readline())*
>
> *#cc = cc\[6:\]\[:-3\]*
>
> *firstSplitIndex = cc.find(\'{\')*
>
> *secondSplitIndex = cc.rfind(\'}\')*
>
> *cc = cc\[firstSplitIndex: secondSplitIndex+1\]*
>
> *#print(cc)*
>
> *try:*
>
> *jDict = json.loads(cc)*
>
> *#print(jDict)*
>
> *groupName = list(jDict.keys())\[0\]*
>
> *#print(groupName)*
>
> *deviceId = list(jDict\[groupName\])\[0\]*
>
> *#print(deviceId)*
>
> *print(f\'DeviceID: {deviceId} -\>
> {jDict\[groupName\]\[deviceId\]}\')*
>
> *for key, val in jDict\[groupName\]\[deviceId\].items():*
>
> *print(f\'{groupName}/{deviceId}/{key} -\> {val}\')*
>
> *client.publish(f\'{groupName}/{deviceId}/{key}\',
> val.encode(\"UTF-8\"))*
>
> *#client.wait_for_publish()*
>
> *except:*
>
> *print(\"Failed to decode: \")*
>
> *print(cc)*
>
> *client.loop_forever()*
>
> *ser.close()*

For the above script to work, we must install 2 libraries.

Open **Powershell** as **Administrator**.

![Graphical user interface, application, Teams Description automatically
generated](./media/image75.png){width="6.5in"
height="3.3722222222222222in"}

Run the following two commands:

*pip install pyserial*

*pip install paho-mqtt*

![](./media/image76.png){width="6.499481627296588in"
height="2.5347222222222223in"}

Within VSCode, navigate to **Terminal \> New Terminal**.

![Text Description automatically
generated](./media/image77.png){width="6.5in"
height="4.8381944444444445in"}

A new Powershell terminal window will open inside VSCode.

Navigate to your **Lab02/Scripts/** directory.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image78.png){width="6.5in"
height="3.9180555555555556in"}

To launch the python application, run the following command:

*python ./btserial2mqtt.py*

![Text Description automatically
generated](./media/image79.png){width="6.5in"
height="2.5381944444444446in"}

Fill in the prompted information. Press **enter** to use
test.mosquitto.org defaults.

Ensure that your MacIoT board is still transmitting. Press **RESET** to
restart it. Wait 10 seconds.

**ENSURE THAT NO OTHER BLUETOOTH SERIAL MONITORS ARE OPEN, BLOCKING THE
PORT.**

Run btserial2mqtt.py using the following command:

*Python ./btserial2mqttt.py*

![Text Description automatically
generated](./media/image80.png){width="6.5in"
height="0.9006944444444445in"}

![Text Description automatically
generated](./media/image81.png){width="6.5in"
height="3.640277777777778in"}

## Verify MQTT

Use the MQTT application on your phone or the Mosquitto MQTT client
installed previously to verify that data is being transmitted to the
correct paths.

![No description
available.](./media/image82.jpeg){width="1.9482458442694663in"
height="4.218055555555556in"}![No description
available.](./media/image83.jpeg){width="1.952415791776028in"
height="4.227083333333334in"} ![No description
available.](./media/image84.jpeg){width="1.9533136482939633in"
height="4.229023403324584in"}

![Text Description automatically
generated](./media/image85.png){width="6.5in"
height="1.301388888888889in"}

## Exercise B

Now that data is being transmitted to MQTT, using knowledge from
previous labs, set up a **NodeRED** **flow** to **read** this data from
the public MQTT broker and **visualize** it.

## Exiting the Python Application

Press **CTRL + C** to exit the Python application.

![Text Description automatically
generated](./media/image86.png){width="6.5in"
height="2.1118055555555557in"}

# *Optional:* Connecting to a Database

Navigate to the following URL and download **MongoDB Community**.

<https://www.mongodb.com/try/download/community-kubernetes-operator>

![](./media/image87.png){width="2.3477952755905513in"
height="3.2209776902887137in"}

Run the installer using default settings. It will say **This may contain
malicious software**. Ignore this warning, this software is very
reputable, the packaging format is just out-of-date.

![A picture containing chart Description automatically
generated](./media/image88.png){width="3.5243230533683287in"
height="2.755379483814523in"}

Perform a **Complete** installation.

![Graphical user interface, text, application Description automatically
generated](./media/image89.png){width="3.993640638670166in"
height="3.122299868766404in"}

Leave **Service Configuration** as default.

![Graphical user interface, application Description automatically
generated](./media/image90.png){width="3.993144138232721in"
height="3.1219116360454944in"}

Ensure that **Install MongoDB Compass** is **checked**.

![Graphical user interface, text, application, email Description
automatically
generated](./media/image91.png){width="3.942818241469816in"
height="3.0825667104111987in"}

![Graphical user interface, text, application Description automatically
generated](./media/image92.png){width="3.912169728783902in"
height="3.058604549431321in"}

Launch **MongoDB Compass**.

![A screenshot of a computer screen Description automatically generated
with medium confidence](./media/image93.png){width="6.5in"
height="2.75625in"}

![Graphical user interface, application Description automatically
generated](./media/image94.png){width="6.5in"
height="3.8180555555555555in"}

Press **Connect**.

![Graphical user interface, text, application, chat or text message
Description automatically
generated](./media/image95.png){width="3.2608716097987753in"
height="1.0418121172353456in"}

Navigate back to **VSCode** and create a **new Python script** in the
**Scripts/** folder named **btserial2mongodb**.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image96.png){width="4.813171478565179in"
height="5.584113079615048in"}![Graphical user interface, application
Description automatically
generated](./media/image97.png){width="3.3025437445319334in"
height="1.906515748031496in"}

Using **Powershell** as **Administrator**, install the following
dependencies using **pip package manager**.

*pip install pyserial*

*pip install pymongo*

![Text Description automatically
generated](./media/image98.png){width="6.5in"
height="1.7097222222222221in"}

Paste the following Python script into the blank python file:

> *import serial*
>
> *import json*
>
> *import time*
>
> *import pymongo*
>
> *myclient = pymongo.MongoClient(\"mongodb://localhost:27017/\")*
>
> *bluetoothCOM = None*
>
> *bluetoothCOM = input(\"Bluetooth COM (e.g. COM7): \")*
>
> *if(bluetoothCOM == None or bluetoothCOM == \'\'): bluetoothCOM =
> \'COM7\'*
>
> *print(f\'\\n\-\-\-\-\-\--\\nCONFIGURATION\\n\-\-\-\-\-\--\\nIP:
> {mqttIp}\\nPORT: {mqttPort}\\nBT COM: {bluetoothCOM}\')*
>
> *print(\"Connecting to serial: \" + bluetoothCOM)*
>
> *time.sleep(1)*
>
> *try:*
>
> *ser = serial.Serial(bluetoothCOM, 9600)*
>
> *print(\"Bluetooth COM opened\")*
>
> *except:*
>
> *exit(1)*
>
> *while True:*
>
> *cc=str(ser.readline())*
>
> *#cc = cc\[6:\]\[:-3\]*
>
> *firstSplitIndex = cc.find(\'{\')*
>
> *secondSplitIndex = cc.rfind(\'}\')*
>
> *cc = cc\[firstSplitIndex: secondSplitIndex+1\]*
>
> *try:*
>
> *jDict = json.loads(cc)*
>
> *#print(jDict)*
>
> *groupName = list(jDict.keys())\[0\]*
>
> *deviceId = list(jDict\[groupName\])\[0\]*
>
> *#print(f\'DeviceID: {deviceId} -\> {jDict\[deviceId\]}\')*
>
> *mydb = myclient\[groupName\]*
>
> *mycollection = mydb\[deviceId\]*
>
> *dbDict = dict({})*
>
> *for key, val in jDict\[groupName\]\[deviceId\].items():*
>
> *dbDict\[key\] = val*
>
> *ret = mycollection.insert_one(dbDict)*
>
> *print(\"Inserted successfully\")*
>
> *except:*
>
> *print(\"Failed to decode: \")*
>
> *print(cc)*
>
> *ser.close()*

![](./media/image99.png){width="6.5in" height="3.50622375328084in"}

Run the python program while the MacIoT board is connected with
Bluetooth and transmitting data.

![](./media/image100.png){width="5.616112204724409in"
height="2.3188626421697287in"}

![Text Description automatically
generated](./media/image101.png){width="6.5in"
height="2.490972222222222in"}

If the data is being parsed correctly and it can access the MongoDB
database, then **Inserted Successfully** should be printed.

Reload your MongoDB Compass client:

![Graphical user interface, application Description automatically
generated](./media/image102.png){width="6.24748687664042in"
height="3.787872922134733in"}

Observe that a new database has been generated. Open this database.

![Graphical user interface Description automatically generated with
medium confidence](./media/image103.png){width="2.6566207349081363in"
height="1.6356452318460193in"}

You should see all of your data being inserted.

![Graphical user interface, text, application, email Description
automatically generated](./media/image104.png){width="6.5in"
height="4.555555555555555in"}

## *Optional:* Exercise C

Collect sensor data for 2 minutes then export the dataset from the
database. Using excel or another spreadsheet software, graph the data
and identify temperature and light intensity trends. Include the graphs
with your lab submission.

# Pushing Changes to GitHub

Open **git bash** in your local repository.

![](./media/image105.png){width="6.5in" height="4.126388888888889in"}

Add and commit your changes.

![Text Description automatically
generated](./media/image106.png){width="6.5in"
height="5.184722222222222in"}

Push your changes.

![A screenshot of a computer Description automatically generated with
medium confidence](./media/image107.png){width="6.5in"
height="3.3069444444444445in"}

Check that they've been synced correctly.

![A screenshot of a computer screen Description automatically generated
with medium confidence](./media/image108.png){width="6.5in"
height="1.95625in"}

  -----------------------------------------------------------------------
  END
  -----------------------------------------------------------------------

  -----------------------------------------------------------------------
