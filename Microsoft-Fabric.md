Feature for Microsoft Fabric enables users to create Microsoft Fabric workspace in fully self service manner but also providing full transparency for Data Governance teams on who is working on which data, where and for which purpose.
User can simply navigate to DnA Tools section and click on Microsoft Fabric tile:

![image](https://github.com/user-attachments/assets/9c30b0bc-4053-495b-b267-29252d458839)

User is then presented with overview of all Microsoft Fabric workspaces created till now where user has permission to in role Admin, Member, Contribution or Viewer:

![image](https://github.com/user-attachments/assets/16381903-0185-41b0-8b86-62c800d673db)

Clicking on the title of the Tile opens Microsoft Fabric UI with specific workspace.
On the other side click on the link down left in the tile, user can check current status of Microsoft Fabric workspace provisioning.
Clicking on the "Create new Fabric workspace" user will be presented with entry mask requesting following information:

![image](https://github.com/user-attachments/assets/bec00e27-d7b7-48b7-b51f-c5ba9ada860e)
![image](https://github.com/user-attachments/assets/ff24b4d8-fae3-47fb-93ca-ee70ad5c6e30)

- Type of project - Playground is automatically deleted after 2 months, PoC & Production will stay permanently there
- Name of the workspace
- Description of the workspace
- Cost center and Internal order number which is relevant for potential crosscharging of Microsoft Fabric costs
- Reference to Solution transparency projects documented in DnA Solution Transparency
- Reference to Report transparency documented in DnA Report Transparency
- Division for which this workspace is being used for
- Sub Division this workspace is being used for
- Department this workspace is used for
- Data Classification of data that will be processed in this workspace
- PII (Personal Identifyable Information) - information wether in workspace PII informations are being processed
- Reference to Data classification system
- Reference to Record of PRocessing activities for PII data

Finally after user accepts Terms & Conditions he can initiate workspace creation

Workspace creation will initiate followin activities:
- Creation of Fabric workspace itself
- Creation of Fabric Workspace identity in order to enable [Trusted Workspace Access](https://learn.microsoft.com/en-us/fabric/security/security-trusted-workspace-access)
- Creation of Roles and respectives EntraID groups
- Assigning EntraID groups to the workspace

As roles creation is async process workspace will show "In Progress" status until full delivery.
Following roles are created and assigned to the workspace reffering to standard  [Microsoft Fabric roles](https://learn.microsoft.com/en-us/fabric/get-started/roles-workspaces):
- Admin
- Member
- Contributor
- Viewer

EntraID groups are created with following pattern: "FC_"+FabricWorkspaceID+"_"+Role. 
Reason for using ID in group name is fact that name of the Fabric Workspace can be changed.