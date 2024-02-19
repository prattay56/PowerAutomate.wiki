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
`Headers: "Content-Type": "application/json" `
`Body: { "@odata.type": "#microsoft.graph.plannerRoster" }`

6.  From the Body response, grab the ID using parse json as "RosterID".

Jsonschema

`{`
    `"type": "object",`
    `"properties": {`
        `"@@odata.context": {`
            `"type": "string"`
        `},`
        `"@@odata.etag": {`
            `"type": "string"`
        `},`
        `"id": {`
            `"type": "string"`
        `}`
    `}`
`}`

![image](https://github.com/prattay56/PowerAutomate/assets/74849664/90ee7784-486c-40fd-a899-975456f46613)

7. Add user to the Roster. 

`Method: POST`
`URI: https://graph.microsoft.com/beta/planner/rosters/@{body('RosterID')?['id']}/members`
`Body:`
`{`
    `"@odata.type": "#microsoft.graph.plannerRosterMember",`
    `"userId": "@{variables('OwnerEmail')}"`
`}`

![image](https://github.com/prattay56/PowerAutomate/assets/74849664/6e822fcd-6ce4-4375-8bf8-7c35fab126ea)


8. Create the Planner Plan linked with the roster.
`Method: POST`
`URI: https://graph.microsoft.com/beta/planner/plans`
`Body:`
`{`
    `"container": {`
        `"url": "https://graph.microsoft.com/beta/planner/rosters/@{body('RosterID')?['id']}"`
    `},`
    `"title": "@{variables('PlannerName')}"`
`}`


![image](https://github.com/prattay56/PowerAutomate/assets/74849664/20cdb3c2-0e1d-4a8a-bb43-5f52ea842c46)


9. Grab the Planner ID using Parse JSON action as "PlannerID"
jsonschema:
`{`
    `"type": "object",`
    `"properties": {`
        `"@@odata.context": {`
            `"type": "string"`
        `},`
        `"@@odata.etag": {`
            `"type": "string"`
        `},`
        `"id": {`
            `"type": "string"`
        `}`
    `}`
`}`


![image](https://github.com/prattay56/PowerAutomate/assets/74849664/2297a87f-04a5-4386-8213-a32d59e4db7f)


10. Create a compose action with below code. Make sure to change the domain name as per your tenant. (https://tasks.office.com/YOURDOMAIN.onmicrosoft.com)


`https://tasks.office.com/YOURDOMAIN.onmicrosoft.com/en-US/Home/Planner/#/plantaskboard?groupId=@{body('RosterID')?['id']}&planId=@{body('PlannerID')?['id']}`

![image](https://github.com/prattay56/PowerAutomate/assets/74849664/b1ece19d-855d-4a8e-b352-29022e5b3371)

11. Add Response to powerapps.

![image](https://github.com/prattay56/PowerAutomate/assets/74849664/b7d62eab-198e-457d-af65-0299b9f142d4)

12. Finally add the Send Email v2
html of the email body

`<!DOCTYPE html>`
`<html>`
`<head>`
    `<meta charset="UTF-8">`
    `<title>Email Body</title>`
`</head>`
`<body>`
    `<p>Hello <a href="mailto: @{variables('OwnerEmail')}"> @{variables('OwnerEmail')} </a>,</p>`
    `<p>Here are the details of the new private planner:</p>`
    `<ul>`
        `<li>Name: @{variables('PlannerName')}</li>`
        `<li>Url: <a href="@{outputs('PlannerURL')}">@{variables('PlannerName')}</a></li>`
    `</ul>`
`</body>`
`</html>`


![image](https://github.com/prattay56/PowerAutomate/assets/74849664/5399ef1d-0610-4446-83a5-af9ebb68de77)


Video: https://github.com/prattay56/PowerAutomate/assets/74849664/929c2797-1975-463b-aafe-52dd198050c3

<video src="https://github.com/prattay56/PowerAutomate/assets/74849664/929c2797-1975-463b-aafe-52dd198050c3" controls="controls" style="max-width: 730px;">
</video>