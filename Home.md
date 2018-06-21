# FOODCON App Wiki

This Wiki is accurate as of version `v0.2`

The FOODCON app is a Slack app which currently interacts via a bot user. The primary purpose for this as the moment is to learn more about API's and coding in Python in addition to using github effectively to collaborate.

### What the hell is FOODCON?

It started out as a joke in our Slack channel that we would have FOODCON levels (DEFCON but with the presence of food in the office as opposed to the likelihood of a nuclear war). The levels indicate how 'imminent' free food is to be available in the office.

### How do you use the FOODCON App?

Currently, the app is run from the starterbot.py python file. This creates an instance of the bot. It is not persistent at the moment in terms of code and deployment (it is ran off a local machine as oppose to a server). The commands for the app are as follows:

### Commands

_The bot takes commands in the following way: @FOODCON_BOT `command`_

* **help** - This command outputs the available commands to the slack channel
* **set** `1`,`2`,`3`,`4` or `5` - This command sets the FOODCON level to the given value
* **food** `description of food` - This command sets the description of the food on offer. It will be displayed once the `status` command is used
* **location** `location of food` - This command sets the location of the food on offer. It will be displayed once the `status` command is used
* **status** - This command outputs the data from `set`, `food` and `location`.   










 

 

