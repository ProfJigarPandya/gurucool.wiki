Select CloudFounddry 

Deploy and wait till stages pass.

Goto App and click Visit APP Url which shall open up another window like https://captionit.mybluemix.net/ where captionit is your app name.

Scroll down and follow steps create username and password. Note it down. Its just for nodered ide edits. Password needs to be complex.


Learn how to install additional nodes
Node-RED provides a huge catalog of extra nodes you can install into the editor.

Many of these nodes can be installed directly from the editor's palette manager feature. However that can cause issues due to the limited memory of the default Node-RED starter application.

The recommended approach is to edit your application's package.json file to include the additional node modules and then redeploy the application. This can be done using the Continuous Delivery feature on the application's IBM Cloud dashboard.

https://developer.ibm.com/tutorials/how-to-create-a-node-red-starter-application/

For more information, follow this tutorial on IBM Developer.


Finish the install
You have made the following selections:

Secure your editor so only authorised users can access it
You can change these settings at any time by setting the following environment variables via the IBM Cloud console:

NODE_RED_USERNAME - the username
NODE_RED_PASSWORD - the password
NODE_RED_GUEST_ACCESS - if set to `true`, allows anyone read-only access to the editor