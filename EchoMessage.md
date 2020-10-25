# Description
Used for sending message to `echo` channel. This function can be copied, edited and used for different channels.
***
## Parameters
* `message` - This is a string to be passed.
***
## Function:
```squirrel
function EchoMessage(message) 
{
	if (sessions.rawin(0))
	{
		sessions.rawget(0).sendMessage(sessions.rawget(0).channels["echo"], message);
	}
}
```
***
## Example:
* `EchoMessage("Hi!");`
* This will send a message to the "echo" channel as defined in `channels{};` table.
***
**NOTE**: This function can be duplicated to be used for other channels as well.