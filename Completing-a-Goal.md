`TODO: Provide examples of actual listeners`

## How to Complete a Goal
Once your Custom background and/or goals have been registered, completing a goal is all that's left. 

You'll need to utilize Script Extender to create Osiris Listeners, watching for events that you will then provide logic to in order to determine if the Goal is completed or not. Once the conditions are met, make sure you have both the Goal's Name as well as the Character meeting the criteria's UUID. Pass those in to `Mods.IF.Api.CompleteGoal()` like so:

```lua
Mods.IF.Api.CompleteGoal({
  modGuid = "UUID of Mod",
  Goals = {
    GoalName = {
      GoalId = "UUID of Goal"
      CharacterId = "ID of Character"
    }
  }
})
```

Example:
```lua
{
  modGuid = "33d8dcef-c9e2-4e19-9a90-86f6e35d065a",
  Goals = {
    Act1_AGTT_BS_Apprentice_TestGoal = {
      GoalId = "fc8b0dcc-01fc-4d18-818e-457f37a2516b"
      CharacterId = "Elves_Female_High_Player_39cda0f1-b0e1-15c9-a896-3bd8f0abb6ae",
    }
  }
}
```