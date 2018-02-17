#Installation

### 1. A working Node-Red Installation is required prior to being able to install this plug-in.  Several other (and better) guides are available for this.  
* [General Node-Red Installation Guide](https://nodered.org/docs/getting-started/installation)
* [Raspberry Pi Specific Installation Guide](https://nodered.org/docs/hardware/raspberrypi)

### 2. Once Node-Red has been working and tested, the ISY plugin can be installed:
1. Go to the Node-Red page from a modern web browser, Google Chrome works well.  The URL is usually http://<<node-red-host>>:1880
2. Go to the top right menu icon and select "Manage Palette" ![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Manage%20Palette.PNG)
3. Select the "Install" tab and search for "isy".  Click "Install" next to "node-red-contrib-isy".  Click "Install" on the resulting dialog.![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Instal%20Tab.PNG)
4. The installation will take a little while.  Once complete, the install button that was clicked should be grayed out saying "installed".  You should also see a new group of nodes on the left palette titled "UDI ISY994i".
5. Drag an "ISY Websocket" node to the middle section of the screen and double click on it. ![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Websocket%20Edit.PNG)
6. Define a link to the ISY controller by clicking the "pencil" icon to the right of the row labeled "Controller"
7. In the isy-controller config dialog, enter the ISY IP address, username, and password.  Press "Add" when finished. ![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/controller%20config.PNG)
8. That will bring us back to the Websocket node configuration.  Nothing else needs to be configured for now; press "Done".
9. In order to view the output of the Websocket node, we can use a "debug" node for now.  Drag one from the "output" section on the left palette.![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Websocket%201.PNG)
10. Connect a line from the websocket node to the debug node. ![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Websocket%202.PNG)
11. Now we're ready to deploy what we've configured so far so it will actually start running.  Click the red "Deploy" button in the top right.
12. The deploy button should now be grayed out indicating there are no pending changes to implement.  The Websocket node will indicate for a while that it is connecting.  Future nodes won't take this long, it's just starting up for the first time.  If the websocket node does not connect, check your ISY IP address, username, and password in the controller tab we configured earlier.![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Websocket%203.PNG)
13. While connecting, switch the right tab on the screen to "debug".  This will let us see any raw status messages coming from the ISY as raw XML.
14. The debug log will start filling up quick.  You can stop populating it by clicking the green button the right of the debug node.


The websocket node has a lot of info, but it would be difficult to work with by itself.  So there are additional nodes corresponding to objects in the ISY to make it easier.  See the [next Wiki entry for creating a device node](https://github.com/fahrer16/node-red-contrib-isy/wiki/Device-Node-Example).
 










