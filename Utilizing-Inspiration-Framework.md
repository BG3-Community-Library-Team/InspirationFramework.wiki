### Usage
1. Create `Mods/ModName/ScriptExtender/InspirationFrameworkConfig.json`: (See [Sample Config](https://github.com/BG3-Community-Library-Team/InspirationFramework/blob/main/InspirationFrameworkConfig.sample.json) for how it should look)
```json
{
  "FileVersion": 1,
  "Backgrounds": [
    {
      "Name": "Name of Background",
      "Id": "UUID of Background Entry",
      "Goals": [
        {
          "Name": "Identifier for your Background Goal - Convention: Act#_BackgroundName_ShortGoalDescriptor",
          "Id": "UUID of BackgroundGoals Entry",
          "Global": "Optional. Defaults to Global if not supplied. Should be either Global or GlobalAvatar"
        }
      ]
    }
  ]
}
```
2. In your mod, ensure you've defined a Background, a Background Goal, and a custom tag for your Background (a vanilla tag will not work).
3. In your mod, create an event listener and logic for the situation in which your Background Goal should be completed. Once the conditions are met, add the following line to your logic:
```lua
Mods.IF.Api.CompleteGoal({
  modGuid = "UUID of mod",
  Goals = {
    GoalName = { -- This should match the "Name" field of the relevant goal from your Json.
      GoalId = "UUID of Goal"
      CharacterId = "UUID of Character completing the conditions"
    }
  }
})
```

An example might look like:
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