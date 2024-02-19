I have created the complete solution using Canvas PowerApps and PowerAutomate.
Note: this solution uses premium connectors and premium power apps license.

You can leverage any other solution which is free of cost. The MS Graph beta APIs used are free to consume.

Lets begin.

Start with the Front end using canvas Power App.

Here is the complete render of the app.

![image](https://github.com/prattay56/PowerAutomate/assets/74849664/dd5cc0d9-c856-4fb7-b268-869130949cee)

1. Use basic **Text input** for Planner name.
2. Use a **combo box** for people picker.

For combo box  **Items** control use the below code,

`Filter(Office365Users.SearchUserV2({searchTerm:Trim(Self.SearchText),isSearchTermRequired: false }).value,AccountEnabled= true &&Not("#EXT" in UserPrincipalName))`

3. For the button control **OnSelect** , use code:

`Set (varStatus, planroster.Run(TextInput1.Text,M365User.Selected.UserPrincipalName).status );`
`Notify( varStatus , NotificationType.Success, 0);Reset(TextInput1);Reset(M365User);` 

4. Add a reset button. Add code:

`Reset(TextInput1);Reset(M365User)`


Now for the PowerAutomate part.
1. Go to PowerAutomate tab from left pane in the canvas app.
2. Add flow. Create Flow.
3. Add 2 text inputs and save them in 2 separate string variable.
It will look like this.

![image](https://github.com/prattay56/PowerAutomate/assets/74849664/864b7f2a-38a9-4e10-8694-2b33b24b6d86)

4. Use : Invoke an HTTP with Microsoft Entra ID (preauthorized)
![image](https://github.com/prattay56/PowerAutomate/assets/74849664/51de0caa-efa0-4088-9798-e696574981fb)

5. For the connection use: https://graph.microsoft.com
![image](https://github.com/prattay56/PowerAutomate/assets/74849664/2a3dc6fc-5f7d-4c63-b02d-dbf05ef988ad)

Then fill in the details as per MS documentation.
![image](https://github.com/prattay56/PowerAutomate/assets/74849664/925dfb27-fa7b-4af3-9a6a-cd13ec9c50f4)

`Method: POST`
`URI: https://graph.microsoft.com/beta/planner/rosters`
`Headers: `
`{`
  `"Content-Type": "application/json"`
`}`

`Body:`

`{ `
`"@odata.type": "#microsoft.graph.plannerRoster"`
`}`