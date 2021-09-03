# Brief Intro

These are all commands related to hosting an event in a specific text channel for a discord server. Typically used for organising maplestory boss expeditions.

It's important to know you can only be a host or cohost of only one event per text channel. This means a text channel may have several events, but a discord user can only be host in one of them simultaneously. The only way for a single discord user to be host or cohost of multiple events at the same time is by hosting in different text channels.

Another important thing to note is that hosts and cohosts have exactly the same permissions over events.

Let's look at an example of what can be done with these commands:

![Loading image](https://imgur.com/cXbFIMy.png)

The first part of the message contains the main host of the event and which channel said user is hosting the event at. In our example it is:

**Host**: `@David|UnluckyAndy`

**Channel**: `#🐸|toad`

This means that if `@David|UnluckyAndy` wanted to host or cohost another event in `#🐸|toad`, he wouldnt be able to, he would have to either resign as host by giving cohost to someone first (we will go over this on the promote and quit commands section) or finalise the event by reacting or using the finalise command which we will also go over later. Below is example of the message sent by the bot when you try to host a new event when you are already host/cohost of an ongoing event:

![Loading image](https://imgur.com/mGRvao8.png)

The following section in the message is the description. This will display the message that the host chose for the hosted event. This description can always be modified with the description modify command. In our example, the description chosen by the host was: `toad slayers sept 1 22:15`.

Next, we have the Cohosts section which will show any existing cohosts for said event. The example does not have cohosts.

Following up, the Roster section contains the list of signed up people to the event. This list can contain either discord user mentions like in the example or can just contain plain text which we will see examples of in the add command.

Finally, the last section is a brief explanation of the reaction options that the users have available.

Users can react with (✔️) to join or with (❌) to leave the event hosted. As users react, the bot will refresh the list of signed up people and provide the total amount of members signed up. Another possible reaction is (👌) which is only usable by a host of the event and it automatically finishes said event.

Now let's go into detail with the available commands for the hosts...

# Host

This is the main command of the category. It's aliases for usage are: `~h` and `~host`

The host command is used to start hosting an event in the text channel you send the command in. This will generate a basic automated message like the one seen in the introduction.

The only parameter expected by this command is a description for the event: `~h [description]`

For example: `~h This is a test description`

The usage for this would make the description section in the message display the following: `This is a test description`.

The description message can contain both paragraphs and discord emojis as long as the bot is in the discord server which contains that emoji.