You must write and compile a plugin that implements all methods:
* `public void GetVoteDisplayMessage(int iClient, char[] sDisplayMsg)` - Forms a message in the vote.
* `public void GetVoteEndMessage(int iClient, char[] sMsg)` - Generates a message if the vote is successful.
* `public Action OnMixInProgress()` - Forward that is called if the vote was successful.

Plugin example:
```pawn
#include <sourcemod>
#include <mix_team>

public void OnAllPluginsLoaded()
{
	// Add mix type with minimum number of players 4 and timeout 60sec (can be interrupted). 
	// Run: "!mix supermix"
	AddMixType("supermix", 4, 60);
}

public void GetVoteDisplayMessage(int iClient, char[] sTitle) {
	Format(sTitle, DISPLAY_MSG_SIZE, "My vote title!");
}

public void GetVoteEndMessage(int iClient, char[] sMsg) {
	Format(sMsg, VOTEEND_MSG_SIZE, "Vote done!");
}

public Action OnMixInProgress()
{
	// Payload
	
	return Plugin_Continue;
}
```

A fragment of a plugin that implements a mix in several steps:
```pawn
public Action OnMixInProgress()
{
	CreateTimer(1.0, Timer_NextStep));

	// If the mix goes beyond the life cycle of the function, then you need to return Plugin_Handled
	return Plugin_Handled; 
}

public Action Timer_NextStep()
{
	// Payload
	if (/*success*/)
	{
		CallEndMix(); // Required if returned Plugin_Handled in OnMixInProgress();
		return Plugin_Stop;
	}

	CreateTimer(1.0, Timer_NextStep));

	return Plugin_Stop;
}
```