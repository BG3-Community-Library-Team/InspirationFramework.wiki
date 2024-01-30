## Configuration
Whether you're adding new backgrounds and goals, or new goals for existing backgrounds, you'll need to supply an `InspirationFrameworkConfig.json` file. This file is what allows Inspiration Framework to register custom backgrounds and custom goals into the game. A [Sample Config](https://github.com/BG3-Community-Library-Team/InspirationFramework/blob/main/InspirationFrameworkConfig.sample.json) is provided in the repo.

Your file will look something like this:
```json
{
  "FileVersion": 1,
  "Backgrounds": [
    {
      "Name": "Name of Background",
      "Id": "UUID of Background Entry",
      "Goals": [
        {
          "Name": "Identifier for your Background Goal - Convention: Act#_BackgroundName_ShortGoalDescriptor or GLO_BackgroundName_ShortGoalDescriptor",
          "Id": "UUID of BackgroundGoals Entry",
          "Global": "Optional. Defaults to Global if not supplied. Should be either Global or GlobalAvatar"
        }
      ]
    }
  ]
}
```
Example:
```json
{
  "FileVersion": 1,
  "Backgrounds": [
    {
      "Name": "AGTT_BS_Apprentice",
      "Id": "ecb6ee29-5805-474b-9eb7-1d5ee7b89eba",
      "Goals": [
        {
          "Name": "Act1_AGTTBS_Apprentice_DivinityUndone",
          "Id": "261cf8cb-a978-4560-b8f4-9db43a734509"
        }
      ]
    }
  ]
}
```