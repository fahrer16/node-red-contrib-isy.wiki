## Device Node Example
The raw XML received from the websocket might be useful for advanced applications, so nodes are available for devices, scenes, variables, and programs to interact with those objects more easily.  Let's start with a device node as an example:
1. From the left palette, drag an "ISY Device" node to the editing area.  It will have an orange triangle on it indicating required parameter have not yet been defined and a blue circle indicating it has un-deployed updates pending.![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Device%201.PNG)
2. Double click the new device node.  The controller we defined earlier while setting up the websocket node will already be selected.  Click the name of a device in the scrolling list, let's choose a light for now.  Click "Done" when finished.  The orange triangle on the node should go away.![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Device%202.PNG)
3. Let's command the light on and view the result.  Drag an "Inject" node from the "Input" section of the left palette to the left of the device node.  Wire the output of the inject node to the input of the device node.![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Device%203.PNG)
4. Double click the inject node to configure it. Change the Payload selection from "timestamp" to "boolean".  Leave "true" selected and click "Done".![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Device%204.PNG)
5. Drag a debug node from the output section and wire the output of the device node to the debug node input. ![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Device%205.PNG)
6. Click the red "Deploy" button in the top right to start the new nodes.
7. The device node should indicate it is connected.  Switch the right pane to the "debug" tab then press the blue button to the left of the inject node.  
8. An entry should appear in the right pane including the current status of the device.  You can also turn off the device locally or from the admin console and see the number change to 0. ![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/Device%206.PNG)
9. Some additional details can be displayed if we change the debug node to display the "complete msg object".  Double click the debug node connected to the device and on the output line, select "complete msg object".  Click "Done" and re-deploy.
10. Now the debug pane contains additional info about the device.  All of this info can be accessed by other nodes as we start to build our own custom flows/logic.

An example of a more complicated implementation of a device node is the below flow.  When the front door is opened (Insteon TriggerLinc), a camera is commanded to go to a position and an e-mail is generated to send screenshots.
![Screenshot](https://raw.githubusercontent.com/fahrer16/node-red-contrib-isy/master/Screenshots/FrontDoorExample.PNG)

* Cmd Function Code: 
```
var cmd = "POSITION";
var params = [3];
return {cmd, params};
```

* Create E-Mail Function Code (This is using a Blue Iris instance located at cameraserver-01:81 as an example:
```
if (msg.payload === 0)
{
    var d = new Date();
    var n = d.getTime();
    
    msg.topic = 'Front Door Opened';
    msg.payload = 'Front Door Opened: ' + d.toLocaleString();
    msg.attachments = [{   // use URL as an attachment
                filename: 'FrontDoor.jpg',
                path: 'http://cameraserver-01:81/image/Cam2?time=' + n
            },
            {   // use URL as an attachment
                filename: 'FrontYard.jpg',
                path: 'http://cameraserver-01:81/image/Cam1?time=' + n
            },
            {   // use URL as an attachment
                filename: 'All.jpg',
                path: 'http://cameraserver-01:81/image/index?time=' + n
            }];
    return msg;
}
```
