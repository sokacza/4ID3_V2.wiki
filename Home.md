![](media/b32b7b3165fd572d600f46ed1fac5eed.png)

4ID3 - IoT Devices and Networks

Lab 3

Communicating Sensor Data over a Bluetooth Network

Adam Sokacz, Ishwar Singh, and Salman Bawa

Sponsored by [*Future Skills Center, Canada*](https://fsc-ccf.ca/) and [*McMaster W Booth SEPT*](https://www.eng.mcmaster.ca/sept)

Group Number:

Name, Student Number:

Name, Student Number:

Name, Student Number:

Submission Date:

# Objective

In this lab, sensor data will be read, encoded, and transmitted to a nearby PC using the IoT access technology Bluetooth Classic. This data will then be parsed and routed to both a public MQTT server for use in NodeRED, and a locally run MongoDB database for data storage and analysis.

Contents

[Objective](#objective)

[Feedback](#feedback)

[Additional Resources](#additional-resources)

[Pre-Lab Questions](#pre-lab-questions)

[Post-Lab Questions](#post-lab-questions)

[Exercise A Results:](#exercise-a-results)

[*Optional:* Exercise B Results:](#optional-exercise-c-results)

[Setting up the Workspace](#_Toc125568001)

[Reading Sensor Data](#reading-sensor-data)

[Transmitting Over Bluetooth](#transmitting-over-bluetooth)

[Viewing a Bluetooth Serial Device](#viewing-a-bluetooth-serial-device)

[Exercise A](#exercise-a)

[Parsing Data using Python](#parsing-data-using-python)

[Installing Python](#installing-python)

[Installing VSCode](#installing-vscode)

[MQTT Routing](#mqtt-routing)

[Verify MQTT](#verify-mqtt)

[Exercise B](#exercise-b)

[Exiting the Python Application](#exiting-the-python-application)

[*Optional:* Connecting to a Database](#optional-connecting-to-a-database)

[Exercise C](#optional-exercise-c)

[Pushing Changes to GitHub](#pushing-changes-to-github)

# Feedback

Q1 - What would you rate the difficulty of this lab?

*(1 = easy, 5 = difficult)*

| **1** | **2** | **3** | **4** | **5** |
|-------|-------|-------|-------|-------|

Comments about the difficulty of the lab:

Q2 - Did you have enough time to complete the lab within the designated lab time?

| **YES** | **NO** |
|---------|--------|

Q3 - How easy were the lab instructions to understand?

*(1 = easy, 5 = unclear)*

| **1** | **2** | **3** | **4** | **5** |
|-------|-------|-------|-------|-------|

List any unclear steps:

Q4 - Could you see yourself using the skills learned in this lab to tackle future engineering challenges?

*(1 = no, 5 = yes)*

| **1** | **2** | **3** | **4** | **5** |
|-------|-------|-------|-------|-------|

# 

# Additional Resources

**Lab GitHub Repo** ( <https://github.com/sokacza/4ID3> )

Arduino Programming Refresher ( <https://youtu.be/CbJHL_P5RJ8> )

Mosquitto MQTT Broker Tutorial ( <https://youtu.be/DH-VSAACtBk> )

NodeRED Fundamentals Tutorial ( <https://youtu.be/3AR432bguOY> )

ESP32 Overview ( <https://youtu.be/UuxBfKA3U5M> )

# Pre-Lab Questions

Q1 - In your own words, describe the master-slave messaging pattern. What role does the master device play? What role do the slave devices play? How many slave devices can be coordinated by a single master device?

Q2 - Compare and contrast Bluetooth Classic vs BLE. What are advantages and drawbacks of each technology?

Q3 - What layer of the OSI model does Bluetooth technology reside in?

Q4 - What is a network gateway? What characteristics must the device have to be considered a gateway device?

# Post-Lab Questions

Q1 - What network topology would best describe the IoT network built in this lab? Explain with a diagram.

Q2 - If the microcontroller is transmitting data to the PC, but the Python script is not running, how does this impact what data is accessible through MQTT?

Q3 - What is the theoretical range of Bluetooth Classic? How might this impact its use in IoT networks?

Q4 - What is a relational database? What is a non-relational database? How do they differ? What type of database is MongoDB?

Q5 - List 3 security concerns of this Bluetooth network. How might these concerns be mitigated?

Q6 - Write a brief LinkedIn post about key learning takeaways from this lab.

## Exercise A Results:

## Exercise B Results:

## *Optional:* Exercise C Results:

# Setting up the Workspace

Each lab, we will be creating a new folder in the local git repository that was created in the provided pre-lab to store and document technologies that you have worked on.

Navigate to your local git repository for this course.

![](media/1e1223c435d0b5060b20fc3937c3d63c.png)

![](media/aaf24e1dbc0d99fb779a32685e32451c.png)

Create a new folder named **Lab02**. Navigate inside this folder.

![](media/706f7081c3c24bb99948a90ce312b07b.png)

Create a new text file in the folder.

![](media/7169f774b114a30bc9ad903107c3746f.png)

Press **File \> Save as.**

![Graphical user interface, text Description automatically generated](media/ac2fa5e8be5a063dc44da7a03e899dd0.png)

Save it as **Lab02.md**. Ensure that the **Save as type** is set to **All files (\*.\*)**.

![](media/52042c84a79db5ffd5ff834c7894b6ac.png)

Now, you should have two files, a **text file** and a **markdown file**. Delete the text file.

![](media/d306f8ae86bb98778db01c8770c837f4.png)

![](media/7dc44b607f23c7d9f58d1b1910e41b2a.png)

To open the markdown file, **right-click** and select **Open with**. Choose **Notepad**.

![](media/fc39ec60c8c0401b2808f04e15bab902.png)

Writing markdown documents to explain your code is very similar to HTML. A reference guide can be found here:

<https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax>

Write the following text in the markdown file and save it.

![](media/766088778838f2011963c452a6658593.png)

*\<h1\> 4ID3 Lab 02 - Bluetooth Communication\</h1\>*

*\<h2\>2023 - 01 - 24\</h2\>*

*In this lab, we explored using the BluetoothSerial library to*

*communicate sensor data from an ESP32 microcontroller to a PC.*

*The data was formatted as a JSON string and parsed by a Python*

*application on the PC. The data was then either published over*

*MQTT or inserted into a local MongoDB database for further analysis.*

**Save** the file.

Navigate to the **root folder** (*4ID3/, root main highest-level folder*) of your local repository.

![](media/7cc009fec884547b0778c15efee22c9b.png)

**Right-click** in the root folder of your local repository and launch **git bash**.

![](media/54a7670c43f1c5aa638de21ab2db06f9.png)

First, we need to add all the changes to the index that will be synced with GitHub. This will be done with the git add command.

![](media/47b510f6700f85706c58846ff85e012f.png)

*git add .*

The period ‘.’ Is used as a shorthand for selecting all changes.

Next, when we are happy with the changes we chose to upload, we can use the commit command to package them to be synced.

![](media/ef820790caa5b4a57be0d0158e6794ed.png)

*git commit -m “Lab 2 folder”*

The ‘-m’ flag stands for message, and it adds a message that explains what changes were made.

Lastly, to sync your local git repository with GitHub, use the git push command.

![Text Description automatically generated](media/c5acd0b27d22915d686d7be5dc2a4f12.png)

*git push origin main*

Now, log into GitHub and verify that the changes have been made.

![](media/35255cf71b3dd373d71878b3df19125a.png)

Now, if you are collaborating and wish to sync your local git repo with the remote GitHub repo, use the git pull command. In this case, we see that our local git repo is already up-to-date.

![Text Description automatically generated](media/ead7f85d5f1f31fc735ba167fe86b6f4.png)

# Reading Sensor Data

The goal of this section of the lab is to read data from 2 sensors and print them to the serial monitor, before we communicate to a server.

Launch the Arduino IDE and **Save as** into your lab 2 folder.

![](media/27496d5ea7683ab9829e4e5de6a664c5.png)![](media/c059564df44e4af4e3219a6d79f57b6e.png)

The 2 sensors we will be using are as follows:

-   APDS9306 for Light Intensity
-   Si7020-A20 for Temperature

The APDS9306 library must be downloaded from GitHub. Navigate to the following link:

<https://github.com/gmarti/AsyncAPDS9306>

![A screenshot of a computer Description automatically generated with medium confidence](media/2ec6f9f50ff2d5fca31ea3dd6f4bfc9b.png)

Press **Code** \> **Download Zip.**

![A screenshot of a computer Description automatically generated with medium confidence](media/808ac5d02a5c520201f81022d201b507.png)

Navigate back to the **Arduino IDE**.

Navigate to **Sketch \> Include Library \> Add .ZIP Library**.

**![Graphical user interface, text, application, email Description automatically generated](media/8ae96e2e6d2b61b9b3ceb620ab6e94c9.png)**

Find and open the downloaded library.

![Graphical user interface, text, application, email Description automatically generated](media/ace85de2e0afa4f78caaf34b48574a18.png)

Create a new header file. Name this file **Lab02.h**.

![](media/1f951208ab0513eb3b1876db0ad8d01c.png)

![](media/faaf22322c88ec96ea3d6242c950775f.png)

In this file, we will keep our dependencies, preprocessor macros, global variables, and global objects.

![](media/7078ac763ef66f355956d881352f64b3.png)

Lastly, lets instantiate some global objects for classes that we will be using throughout the code.

This concludes the header file. Let’s move back to the implementation file.

Firstly, include our header file.

![](media/a78dcffaa8b0a9cb0d4a7221663f48fc.png)

Next, set up the void setup() function.

![](media/87c3e7c66961cd5a97b035df5f4ffcc5.png)

Moving onto the void loop() function, it should be noticed that both the Temperature and Light Intensity sensors are being polled in different ways.

![](media/d10b2c6efdff72163ae0507073bbcbef.png)

To upload to the board, change the board to ESP32 Dev Module.

![](media/60bb3db0159aed6599592c0c0d08c8bf.png)

Leave the default communication settings the same, with the exception of the COM port. Select the COM port that your microcontroller is connected to.

![](media/8b7a3377da8ab7c6d4db800cff20afe0.png)

Uploading to the MacIoT board can be somewhat unintuitive. Follow the following steps:

1 - Hold down **both** the **FLASH** and **RESET** buttons

![No description available.](media/33839c0efb4eb80c916c58f4475e3bfe.jpeg)

2 - After 2 seconds, **release** the **RESET** button. Continue to hold the **FLASH** button

![No description available.](media/a06af5b94f5daceaecd2f0cdc004a42f.jpeg)

3 - Once the code finishes compiling and begins to upload, **release** the **FLASH** button.

![Text Description automatically generated](media/f6cd78d2627d6f9e00bf83e9f4c5f40e.png)

![No description available.](media/0d9dc3cfee4b3e27dec81af8f8c68224.jpeg)

A successful upload should look like this:

![](media/1ac86430e781145178e642944c4804f4.png)

After the upload is complete (NOT DURING), launch the **Serial monitor** to view the microcontroller output.

![Graphical user interface, application Description automatically generated](media/a6835e9537334399e4c1cc0eb07fd3fb.png)

![Graphical user interface, text, application, email Description automatically generated](media/0f3f05f7c0b9b795859bd5b5f4714f9f.png)

# Transmitting Over Bluetooth

Navigate back to your **Lab02 folder**. **Copy** Lab02A and **rename** it to **Lab02B**.

![A screenshot of a computer Description automatically generated with medium confidence](media/c29c0eff9db4af8bb972036acd7fed6a.png)

![A screenshot of a computer Description automatically generated with medium confidence](media/175bf0a83197f21b85e9acbfa5315a03.png)

Rename the constituent files.

![A screenshot of a computer Description automatically generated with medium confidence](media/d1ec4fc6f8a288b95389ced1135faf24.png)

![A screenshot of a computer Description automatically generated with medium confidence](media/01801f31850181ca0390dc5bc1f0a7db.png)

Open the project in **Arduino IDE**.

Rename the header file import to match the new name.

![Graphical user interface, text, application Description automatically generated](media/ea488abc761e75e46184f6966b77b088.png)

Modify the header file to include the built-in **BluetoothSerial** library. Instantiate a serial object for use in the implementation file.

![](media/cd4c6fc6e5bd948cc261d00cddde7873.png)

In the **setup()** function of the implementation file, use the **begin()** method of the **SerialBT** object to initialize the Bluetooth link.

![](media/a0bbe1dbaf77d25bcae02b7bd759978b.png)

In the **loop()** function of the implementation file, concatenate a JSON object with your desired data. This JSON String is then interpreted as a C-style character array and pushed into the Bluetooth output buffer one element at a time.

![](media/bbf6b38f72af9f25ac8af54ead8d22c4.png)

Upload the modified project to your MacIoT board.

Open **Serial Monitor** and observe the serial output.

![Graphical user interface, text, application, email Description automatically generated](media/de66a559c9a1d43584a9026e0b02b151.png)

# 

# Viewing a Bluetooth Serial Device

Navigate to the following URL and install **MobaXTerm Home Edition**.

<https://mobaxterm.mobatek.net/download-home-edition.html>

Choose the **Installer Edition**.

![Graphical user interface, text, application Description automatically generated](media/8f125753991a59dbb747744c2113540a.png)

A **ZIP** file will be downloaded. This file must be extracted and the **MSI** installer must be ran as **Administrator**.

![Graphical user interface, website Description automatically generated](media/010d25ae4afe55d289e55628f28f1096.png)

![A screenshot of a computer Description automatically generated](media/a7eb86ba596653722b06c0f03b668ba6.png)

Install using the default options.

![Graphical user interface, text, application, email Description automatically generated](media/a821f61edc02964897c5472ac471605e.png)

Launch **MobaXTerm**.

![A screenshot of a computer Description automatically generated with medium confidence](media/fb653f92136a5ca380c0808926af870a.png)

MobaXTerm is a feature filled application that is used to manage servers and ports. We will be using it to open the Bluetooth serial port and ensure that data is being transmitted between the MacIoT board and our PC.

Before proceeding, enable Bluetooth on your PC and connect to the microcontroller.

![A screenshot of a computer Description automatically generated with medium confidence](media/fda2dd47864b74fee35c9091a848e885.png)

Toggle Bluetooth **On** and press **Add device**.

![Graphical user interface, application Description automatically generated](media/737dab630a6256917b1a871fd30c227b.png)

Choose **Bluetooth**.

![Graphical user interface, application Description automatically generated](media/cc573b70964e995a19e60105cbf570c0.png)

Press on your microcontroller to connect.

![Graphical user interface, application Description automatically generated](media/c1c30de219dbd4a4c2ce082028c3ddeb.png)![A screenshot of a computer Description automatically generated with medium confidence](media/880594a2bf4f6598fb2a4ad46536e246.png)

Navigate back to **MobaXTerm** and press **Session**.

Select **Serial** from the top ribbon.

Choose a Bluetooth serial port. You may need to try all that are available to find which one is transmitting.

![A screenshot of a computer Description automatically generated with medium confidence](media/385be157d42cebfd3c897deae1e02830.png)

In my case, this ended up being **COM10** at **9600 baud**.

![A screenshot of a computer Description automatically generated with medium confidence](media/fd48e912934693d5962bfb4aca57eddf.png)

## Exercise A

Modify the MacIoT code so that **Humidity** is read from the sensor, formatted as a **JSON attribute**, and transmitted to MQTT.

*NOTE: The Python routing script will automatically parse the new parameter*.

*IIC Humidity Command = 0xF5*

*IIC Humidity Address = 0x40 (same as temp)*

*What is JSON?:* [*https://www.w3schools.com/js/js_json_syntax.asp*](https://www.w3schools.com/js/js_json_syntax.asp)

# Parsing Data using Python

It may not be enough to view the data. We want to be able to act on the data being sent, collect it over time, and visualize it on an HMI or familiar format.

## Installing Python

Navigate to the following website and install the latest version of Python 3.

<https://www.python.org/downloads/>

![Graphical user interface, website Description automatically generated](media/ca9143fb4b629b0a705a4bb7fbedb27a.png)

Install using the default options. If there is a checkbox to **Add to Path**, please **check this checkbox**.

![Graphical user interface, text, application, chat or text message Description automatically generated](media/13e03fe95cb371b95454929ef9c533b0.png)

![](media/1f623584cbcf73aa384f5bc949d5516a.png)

![Graphical user interface, text, application Description automatically generated](media/8661e76f2ff46b5ae587a57367bdbe47.png)

Once Python is installed, please **restart** your computer.

## Installing VSCode

Navigate to the following URL:

<https://code.visualstudio.com/download>

![Graphical user interface Description automatically generated with medium confidence](media/a51ac6cef1131e090dac6380117527eb.png)

Run the installer using the default install options.

Once installed launch VSCode.

Open the **Extensions** tab using the ribbon on the left-side.

![](media/fa8f715aa326960ad9a980de1ce36e69.png)

Search for **Python** and **Install** the one provided by **Microsoft**.

Within the **Lab02** folder, create a new folder named **Scripts**.

![](media/4ac5e1e3caac9d05ae1a8b6ecf9a0fbe.png)

![A screenshot of a computer Description automatically generated](media/572bad658cf8d00c755b210b4cc354b1.png)

Within VSCode, do **File \> Open Folder**.

![A screenshot of a computer Description automatically generated with medium confidence](media/e155b349a9ccb68e7b95d603e332318a.png)

Open your local repository.

![A screenshot of a computer Description automatically generated with medium confidence](media/46df760c3389c68fc2d5edb75fea1be0.png)

You should be able to see your **Scripts/** folder in the **File Explorer** on the left-tab of your **VSCode Editor**.

![A screenshot of a computer Description automatically generated with medium confidence](media/9ee411723259d61c5817b146c171b93f.png)

## MQTT Routing

The first script that we will write will parse the JSON string with our smart device data and route it to its appropriate MQTT path.

Right-click and select **New File**.

![A screenshot of a computer Description automatically generated with medium confidence](media/c240a098f85c27794c06ad70f4a0f871.png)

Name it **btserial2mqtt.py**.

![Graphical user interface, application Description automatically generated](media/168e00332ad9417fad8d718e4e1ae1b6.png)

Double-click to open it in the text editor.

![A screenshot of a computer Description automatically generated with medium confidence](media/2925c2cb209d6acbb1fe3d70bee1e413.png)

Copy out the following python script:

*import serial*

*import json*

*import paho.mqtt.client as mqtt*

*import time*

*mqttIp = None*

*mqttPort = None*

*bluetoothCOM = None*

*mqttIp = input("MQTT Broker IP: ")*

*if(mqttIp == None or mqttIp == ''): mqttIp = 'test.mosquitto.org'*

*mqttPort = input("MQTT Broker Port: ")*

*if(mqttPort == None or mqttPort== ''): mqttPort = 1883*

*bluetoothCOM = input("Bluetooth COM (e.g. COM7): ")*

*if(bluetoothCOM == None or bluetoothCOM == ''): bluetoothCOM = 'COM7'*

*print(f'\\n-------\\nCONFIGURATION\\n-------\\nIP: {mqttIp}\\nPORT: {mqttPort}\\nBT COM: {bluetoothCOM}')*

*def on_connect(client, userdata, flags, rc):*

*print("Connected to "+str(rc))*

*def on_message(client, userdata, msg):*

*print(msg.topic+" "+str(msg.payload))*

*client = mqtt.Client()*

*client.on_connect = on_connect*

*client.on_message = on_message*

*print("Connecting to MQTT")*

*for x in range(7):*

*print(".")*

*time.sleep(0.7)*

*client.connect(mqttIp, mqttPort, 60)*

*print("Connecting to serial: " + bluetoothCOM)*

*time.sleep(1)*

*try:*

*ser = serial.Serial(bluetoothCOM, 9600)*

*print("Bluetooth COM opened")*

*except:*

*exit(1)*

*while True:*

*client.loop()*

*cc=str(ser.readline())*

*\#cc = cc[6:][:-3]*

*firstSplitIndex = cc.find('{')*

*secondSplitIndex = cc.rfind('}')*

*cc = cc[firstSplitIndex: secondSplitIndex+1]*

*\#print(cc)*

*try:*

*jDict = json.loads(cc)*

*\#print(jDict)*

*groupName = list(jDict.keys())[0]*

*\#print(groupName)*

*deviceId = list(jDict[groupName])[0]*

*\#print(deviceId)*

*print(f'DeviceID: {deviceId} -\> {jDict[groupName][deviceId]}')*

*for key, val in jDict[groupName][deviceId].items():*

*print(f'{groupName}/{deviceId}/{key} -\> {val}')*

*client.publish(f'{groupName}/{deviceId}/{key}', val.encode("UTF-8"))*

*\#client.wait_for_publish()*

*except:*

*print("Failed to decode: ")*

*print(cc)*

*client.loop_forever()*

*ser.close()*

For the above script to work, we must install 2 libraries.

Open **Powershell** as **Administrator**.

![Graphical user interface, application, Teams Description automatically generated](media/c964b850325d3870fb9a00b7d3a9e7e4.png)

Run the following two commands:

*pip install pyserial*

*pip install paho-mqtt*

![](media/6e5f55c6f48d9e4e512ce2686543ae0c.png)

Within VSCode, navigate to **Terminal \> New Terminal**.

![Text Description automatically generated](media/f6eb4e4525d5fca3c5d7d48210e08f58.png)

A new Powershell terminal window will open inside VSCode.

Navigate to your **Lab02/Scripts/** directory.

![A screenshot of a computer Description automatically generated with medium confidence](media/39ba256688aeee7e9307799bb0119c3c.png)

To launch the python application, run the following command:

*python ./btserial2mqtt.py*

![Text Description automatically generated](media/ac7404df9271e0fca2cf7aa4c43c1088.png)

Fill in the prompted information. Press **enter** to use test.mosquitto.org defaults.

Ensure that your MacIoT board is still transmitting. Press **RESET** to restart it. Wait 10 seconds.

**ENSURE THAT NO OTHER BLUETOOTH SERIAL MONITORS ARE OPEN, BLOCKING THE PORT.**

Run btserial2mqtt.py using the following command:

*Python ./btserial2mqttt.py*

![Text Description automatically generated](media/6e085ab9130f973da3ff88788998e076.png)

![Text Description automatically generated](media/75933bb6614b2c5284f170f416906191.png)

## Verify MQTT

Use the MQTT application on your phone or the Mosquitto MQTT client installed previously to verify that data is being transmitted to the correct paths.

![No description available.](media/ef877f14a7284218a59db932b70bf3f5.jpeg)![No description available.](media/1ee53f332be16048da05c5b01db8bf9c.jpeg) ![No description available.](media/19615336dfcd2a6adb8b99d54b3e853c.jpeg)

![Text Description automatically generated](media/4cd0be546d1bd15b72562b34296674e9.png)

## Exercise B

Now that data is being transmitted to MQTT, using knowledge from previous labs, set up a **NodeRED** **flow** to **read** this data from the public MQTT broker and **visualize** it.

## Exiting the Python Application

Press **CTRL + C** to exit the Python application.

![Text Description automatically generated](media/ee250c144f141a64547a7e753b1111e0.png)

# *Optional:* Connecting to a Database

Navigate to the following URL and download **MongoDB Community**.

<https://www.mongodb.com/try/download/community-kubernetes-operator>

![](media/d5a48e0879586527cfdce8840de6e7f9.png)

Run the installer using default settings. It will say **This may contain malicious software**. Ignore this warning, this software is very reputable, the packaging format is just out-of-date.

![A picture containing chart Description automatically generated](media/e9e505ac8b2dd6d5ff65b99f6f53715d.png)

Perform a **Complete** installation.

![Graphical user interface, text, application Description automatically generated](media/d14e864ebeeafdf0e9151768fdedf037.png)

Leave **Service Configuration** as default.

![Graphical user interface, application Description automatically generated](media/d1e172a8db1492021530840ad52caa09.png)

Ensure that **Install MongoDB Compass** is **checked**.

![Graphical user interface, text, application, email Description automatically generated](media/dbbaf3b08f4063373d8fa9dc37afdc9b.png)

![Graphical user interface, text, application Description automatically generated](media/0c144a41f7315f46e19280dfad59bddc.png)

Launch **MongoDB Compass**.

![A screenshot of a computer screen Description automatically generated with medium confidence](media/2f189ad2e417f3f1d7d33dbe76bf8b78.png)

![Graphical user interface, application Description automatically generated](media/8c18a451382a9c87f8a8a5ee80c97174.png)

Press **Connect**.

![Graphical user interface, text, application, chat or text message Description automatically generated](media/a77b4cab5dbb5deb1900918758ad1d0b.png)

Navigate back to **VSCode** and create a **new Python script** in the **Scripts/** folder named **btserial2mongodb**.

![A screenshot of a computer Description automatically generated with medium confidence](media/af560bd0df33620f989accc1cfb4dc20.png)![Graphical user interface, application Description automatically generated](media/f9506c608e87c85fb66ac0818cf4fe24.png)

Using **Powershell** as **Administrator**, install the following dependencies using **pip package manager**.

*pip install pyserial*

*pip install pymongo*

![Text Description automatically generated](media/ce0870277e12f64c75d6b4f2a860e412.png)

Paste the following Python script into the blank python file:

*import serial*

*import json*

*import time*

*import pymongo*

*myclient = pymongo.MongoClient("mongodb://localhost:27017/")*

*bluetoothCOM = None*

*bluetoothCOM = input("Bluetooth COM (e.g. COM7): ")*

*if(bluetoothCOM == None or bluetoothCOM == ''): bluetoothCOM = 'COM7'*

*print(f'\\n-------\\nCONFIGURATION\\n-------\\nIP: {mqttIp}\\nPORT: {mqttPort}\\nBT COM: {bluetoothCOM}')*

*print("Connecting to serial: " + bluetoothCOM)*

*time.sleep(1)*

*try:*

*ser = serial.Serial(bluetoothCOM, 9600)*

*print("Bluetooth COM opened")*

*except:*

*exit(1)*

*while True:*

*cc=str(ser.readline())*

*\#cc = cc[6:][:-3]*

*firstSplitIndex = cc.find('{')*

*secondSplitIndex = cc.rfind('}')*

*cc = cc[firstSplitIndex: secondSplitIndex+1]*

*try:*

*jDict = json.loads(cc)*

*\#print(jDict)*

*groupName = list(jDict.keys())[0]*

*deviceId = list(jDict[groupName])[0]*

*\#print(f'DeviceID: {deviceId} -\> {jDict[deviceId]}')*

*mydb = myclient[groupName]*

*mycollection = mydb[deviceId]*

*dbDict = dict({})*

*for key, val in jDict[groupName][deviceId].items():*

*dbDict[key] = val*

*ret = mycollection.insert_one(dbDict)*

*print("Inserted successfully")*

*except:*

*print("Failed to decode: ")*

*print(cc)*

*ser.close()*

![](media/09f5ad930d433c1611702547ece89ec0.png)

Run the python program while the MacIoT board is connected with Bluetooth and transmitting data.

![](media/acafd24d15fad21ce39160ee6b385e39.png)

![Text Description automatically generated](media/9d7fd13df16dd6f26864e3f569812dc6.png)

If the data is being parsed correctly and it can access the MongoDB database, then **Inserted Successfully** should be printed.

Reload your MongoDB Compass client:

![Graphical user interface, application Description automatically generated](media/85babad685efd479721557fb15d5affe.png)

Observe that a new database has been generated. Open this database.

![Graphical user interface Description automatically generated with medium confidence](media/d5033144145b70ddad9b64cd62ac057d.png)

You should see all of your data being inserted.

![Graphical user interface, text, application, email Description automatically generated](media/a2a56a0f2cbfb8e4cfbf4fcc62e36401.png)

## *Optional:* Exercise C

Collect sensor data for 2 minutes then export the dataset from the database. Using excel or another spreadsheet software, graph the data and identify temperature and light intensity trends. Include the graphs with your lab submission.

# Pushing Changes to GitHub

Open **git bash** in your local repository.

![](media/d01f2a4639ce9da35ba4fd8c1bdc11c6.png)

Add and commit your changes.

![Text Description automatically generated](media/d4afb9d048634a35ff476bab97174dba.png)

Push your changes.

![A screenshot of a computer Description automatically generated with medium confidence](media/e9e4b6bfec60f2dfaf121b93291ed000.png)

Check that they’ve been synced correctly.

![A screenshot of a computer screen Description automatically generated with medium confidence](media/be86bf7661ee9d4de7ce5d4165864665.png)

| END |
|-----|
