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

An example of this in practice might look like this:

```lua
ModuleUUID = "2a4c5620-f219-4bbd-a157-04091020ea11"
GoalIds = {
  GLO_Criminal_EscapePrison = "5a217ebc-5ba2-4199-9a63-1d1edb78b923"
}

-- Registering Listener for a Prison Escape - all we need is the character variable here, so null out everything else
Ext.Osiris.RegisterListener("PROC_CRIME_Prison_Escaped", 7, "after", function (character, _, _, _, _, _, _)
  -- returns true if our character is in DB_Players
  if not not next(Osi.DB_Players:Get(character)) then
    Mods.IF.Api.CompleteGoal({
      modGuid = ModuleUUID,
      Goals = {
        GLO_Criminal_EscapePrison = {
          GoalId = GoalIds.GLO_Criminal_EscapePrison,
          CharacterId = character
        }
      }
    })
  end
end)
```