For microcontroller software development based on [Arduino](https://www.arduino.cc/) environment we decided to use [Sloeber](http://eclipse.baeyens.it/) as IDE. There are several other good and operating system independent IDEs, e.g. [PlatformIO](http://platformio.org/) with [Visual Studio Code](https://code.visualstudio.com/), but only with Sloeber we could use our own software repository structure and naming conventions for projects.

If You also want to use Sloeber for Your software development based on our libraries for decentral homeautomation, here is a short description for installing the IDE and using the libraries (on Windows, for LINUX there are a few things to change). The test installation for this description was done November 2017 with Sloeber 4.1 on Windows 7, 64 bit. And we used Arduino Due as example hardware (extra Download in Sloeber). At the time we use also [ESP32](https://github.com/espressif/arduino-esp32). There will be a description how to use ESP32 with Sloeber and decentral homeautomation in the near future (it simply takes a lot of time to do these descriptions).

1. Check Your operating system. With the following hints OS stands for the operating system and XX stands for either 32 or 64 bits.
2. Check, if there is an unpacker (e.g. WinZIP) installed on Your computer. If not, install one (e.g. [7-zip](http://7-zip.org/).
3. Open Your browser and go to [Sloeber](http://eclipse.baeyens.it/)
4. In the upper menu line click [Install] and choose [Stable / OS]
5. Click the fat green button [Download XX bundle]
6. Save the download at .../User/Downloads/ (or any other folder You are using for downloads).<br/>
It is more than 200 MB, so it may take longer time depending on Your Internet connection.
7. Unpack the downloaded file (e.g. V4.1_win64.2017-05-25_16-52-16.tar.gz) into a writable folder (if appropriate create one, e.g. C:/ExtraPrograms). Now the folder [sloeber] should exist there.<br/>
(May be your unpacker creates a folder with the name of the downloaded file before and stores the content into that folder. I told my unpacker to extract just folder [sloeber].) 
8. In explorer open folder [sloeber] and start the IDE (sloeber-ide.exe). Be patient, when Eclipse/Sloeber starts the first time, it takes a while.<br/>
Choose a workspace (the folder you want to store your project in, e.g. C:/Development/MyHome/Arduino).<br/> 
Now (automatically) the Arduino environment will be installed. That takes some time and it may be that your firewall asks for permission to access Internet via Eclipse.
9. There is a new folder [arduinoPlugin] in [sloeber] now. In [arduinoPlugin] there is a folder [libraries] which contains folders with the standard Arduino libraries (Ethernet, Keyboard, etc.).
10. Now fetch the libraries for the decentral homeautomation from GitHub.<br/>
Go to our [root](https://github.com/RobertPatzke/homeautomation) and click the green button [Clone or download]. Select [Download ZIP] and store the file in .../User/Downloads.<br/>(Or any other folder, but remind the path. If you have a comfortable unpacker you also may directly open the ZIP-File instead of storing it in that download folder.)
11. Create a writable folder for the new libraries (e.g. C:/Development/MyHome/homeautomation) and extract the content of folder [homeautomation-master] (from the downloaded ZIP-file) into the new folder. It should now contain:<br/>
[apps] [devices] [libraries] README.md
12. Close the welcome-Tab in Eclipse/Sloeber. The work screen comes up. In the upper menu line click Arduino->Preferences. In the right frame you see two text boxes with path information. Clear that content by clicking the path and then the button [Remove].<br/>For the upper text box now click [New] and search the folder [C:/Development/MyHome/homeautomation/libraries] (see hint 11. above). Window stays open ...
13. Now click [Platforms and Boards] in the tree of the left frame. In the new box open folder []arduino, then []Arduino SAM Boards (... Cortex-M3) and mark 1.6.11.<br/>After closing the window by clicking OK the environment for Arduino Due will be loaded. This may take several minutes (depending on the speed of Your Internet connection).
14. Use the time of the Due libraries installation to connect Your Arduino Due via USB at the programming port (see text on the backside of the board).<br/>It may be necessary to install extra USB driver. Please browse Internet for this task if necessary.<br/>If everything is ok, there will be a message like [Arduino Due installed on COMx].
15. Create a new project in Sloeber by clicking [Arduino]-New Sketch (or click the green button with the white sheet). For this example use the project name [baseDevice].<br/>After clicking Next select .../sam/1.6.11 at Platform folder and then [Arduino Due (Programming Port)] at Board. Opening Port: should display a list of COM-ports containing COMx with our connected Arduino Due. Select it.<br/>Close these settings with [Finish].
16. The project is created. Open it (click on the node) and find beside the folders [includes], [core] and [Release] the created file baseDevice.ino.<br/>Now open in Explorer the folder [C:/Development/MyHome/homeautomation/devices/arduino] (see hint 11. above, we call this environment repository). You will find the files baseDevice.ino and baseDevice.h there.<br/>Open also Your project in Your workspace at [C:/Development/MyHome/Arduino/baseDevice] (see hint 8.) with the Explorer and find there the automatically created file baseDevice.ino.<br/>Copy from the repository the files baseDevice.h and baseDevice.ino to the project with overwriting baseDevice.ino.
17. In Eclipse/Sloeber double click on baseDevice.ino and follow the request to update the file by hitting F5. We could extend the content now for developing a new device. But we have to make some other editing before.
18. Open folder [libraries] in the project tree and then the folder [environment]. Double click on socManNetUser.h, it will open in editor. Near at the beginning of the file You find #define TestAtMFP. Please comment it out with **//**#define TestAtMFP. Now change the content of the file according to your Intranet (LAN). For the MAC address look at the backside of the Arduino Ethernet Shield.
19. Now double click on file environment.h in [environment] of project tree. The file opens in editor. If you study the content of environment.h you will find, that it is prepared for using ESP8266 with NodeMCU10. We have to adapt the content for Arduino Due.<br/>
Go to area // Hardware, Boards and comment out the definition for NodeMCU with **//**#define smnNodeMCU10. Then delete comment characters at **#define smnArduinoDue** and **#define smnArduinoShieldEthernet**.<br/>
Go to area // Prozessoren, Mikrocontroller, ... and comment out the definition for ESP8266 with **//**#define smnESP8288. Then delete comment characters at **#define smnSAM3X**.
20. Finally we have to load the Ethernet library (for using the shield). Open at upper menu line [Android]-Add a library ... and mark Ethernet.
21. Now it should work: Compile the program and upload it on Arduino Due. You should get broadcast messages in Your Intranet. The program is waiting for another network member broadcasting "TestTwitter". This is the example application smnTwitter in [homeautomation][apps][SocManNet][examplesAndroid][smnTwitter] (see hint 11.) for Android smartphones and tablets.

**Some extra hints for using Eclipse/Sloeber:**<br/>
If it happens, that You get unexpected syntax errors in the editor, though compiling works without errors, right click on the project node and click [Index]->Rebuild.<br/>
if it happens, that You get unexpected syntax errors when compiling, though there are no errors shown in editor, right click on the project node and click [Clean Project].

**Some extra hints for using file environment.h**<br/>
It seems, that You need an extra file environment.h for each processor/board selection with different commenting out of definitions. But if You study the content of environment.h at the beginning, You will find, that there is an alternative usage with the external definition of **smnDEFBYBUILD** and just another, e.g. **smnSLOEDUE**.<br/>
(Add many other to environment.h according to your needs.)<br/>
You can make these external definitions extra for each project by:
1. Click right on the project node and open [Properties].
2. Select Arduino in the tree (left frame) and then select Compile Options tab in the right frame.
3. Insert -DsmnDEFBYBUILD -DsmnSLOEDUE in the textbox of [append to C and C++].
<br/>
Now Your environment.h will be controlled by these project specific definitions.