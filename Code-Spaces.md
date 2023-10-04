CodeSpaces feature enables provisioning of predefined Visual Studio Code environments that are running on the remote environment reducing onboarding time by removing need to install tools on the local computer.
Collaboration feature enables multiple developers to work together on one application/solution.
Beside working, CodeSpaces enables one click deployment of the solution to the target environment as per predefined templates.

After clicking on CodeSpaces tile:

![image](https://github.com/mercedes-benz/DnA/assets/46560523/cc2c2fcf-5233-4369-ba86-bad06a4cd941)

User gets a list of existing CodeSpaces workspaces:

![image](https://github.com/mercedes-benz/DnA/assets/46560523/0aed5c2f-8db5-4206-9951-56ff8b997f83)

Creating new CodeSpace workspace is done by clicking on "Create new CodeSpace":

![image](https://github.com/mercedes-benz/DnA/assets/46560523/709867bf-3c09-4217-b45a-73ef2877bdff)

![image](https://github.com/mercedes-benz/DnA/assets/46560523/e59f6a9b-fcab-4609-adce-b317c386956b)


Editing existing one is done via click on Edit button on Code Space itself:

![image](https://github.com/mercedes-benz/DnA/assets/46560523/457f7ea2-0df2-4d7c-a01d-c4966f6154f9)

After opening workspace, standard Visual Studio code user interface is shown:

![image](https://github.com/mercedes-benz/DnA/assets/46560523/e530478a-87d3-4249-8a20-9973b34ca2b3)

In there in the upper part user has a possibility to visit productiona and staging environment (notice that in the text it is stated from which branch of the code deployment was done - in this case main one):

![image](https://github.com/mercedes-benz/DnA/assets/46560523/7c76e3f7-68a9-4e75-aeb1-66979151b845)

Redeployment is done by clicking on:

![image](https://github.com/mercedes-benz/DnA/assets/46560523/46d4506f-bc41-4f79-ba73-cca1a2dc4871)

User has a simple possibility to define which branch of code should be taken to which environment and if resulting endpoint should be protected with standard Identity and Access MAnagement solution.

![image](https://github.com/mercedes-benz/DnA/assets/46560523/34d3a3c9-cc09-4296-8cd7-4dedd0416950)

Finally ruser can also either open Visual Studio Code in maximized mode or fully in new tab:

![image](https://github.com/mercedes-benz/DnA/assets/46560523/a1ca0850-1ac7-48ce-8243-5c1ed6ce0587)

Current solution utilizes GitHub Enterprise Actions to create, deploy and start Code Spaces - we are planning to replace this with some open source solution that would run directly in DnA platform in the future.
