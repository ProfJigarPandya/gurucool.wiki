YOU MAY LOGIN cloud.ibm.com AND FIND OUT DETAILS OF YOUR ACCOUNT FROM TOP MENU BAR Manage->Account->Account Resources

You may want to create appropriate Resource Group, Org and Space ahead of time in selected region.



Below Commands are to be learn and run from command line where the app folder source is available:

ic is actually alias for ibmcloud



ic login

With username/emailid and password of ibm cloud.


List out all regions code:
ic regions

Select the region of your choice if the default selected is not appropriate:
ic target -r us-south

Learn about your current env
ic target

List out all resource groups availalbe:
ic resource groups

If the resource group is not set 
ibmcloud target -g <RESOURCE_GROUP_ID>


Set the org:
ic target -o <CLOUD_FOUNDRY_ORG>


Set the Space:
ic target -s dev-ussouth



ibmcloud dev build

ibmcloud dev run

ibmcloud dev deploy


dev-ussouth