The first step is to get the right credentials for the API that you will be using. Depending on the API, the process may be a bit different. We offer a summary, but please check docs.blackboard.com for the full picture.

#### For Blackboard Learn

1. **Register a new application** in the Blackboard developer portal (developer.blackboard.com), grab key, secret and application id.

2. **Configure the application in your Learn instance**. You will need the application id and a user with the right permissions. **DO NOT USE AN ADMIN USER!**

3. **Fill the configuration template (config.json).** You may want to rename to "learn_config.json" to keep track of the changes.

#### For Blackboard Collaborate

1. **Use REST API credentials or LTI integration credentials.** REST credentials are standalone (not connected to your institution´s login group) and can be obtained by writing to developers@blackboard.com. LTI credentials are the same that you would use to configure Collaborate in your LMS, and can be obtained from Blackboard support. Any changes in your production system as a result of API testing are at your sole responsability.

2. **Fill the configuration template (config.json).** you may want to rename to "collab_config.json" to keep track of the changes.

#### For ALLY as a service

1. **You need a client id, key and secret.** At this time, the best way to obtain this information is to engage your Account Executive to discuss pricing and request credentials. As the API continues to grow, this process may change.

2. **Fill the configuration template (config.json).** you may want to rename to "Ally_config.json" to keep track of the changes.

&nbsp;