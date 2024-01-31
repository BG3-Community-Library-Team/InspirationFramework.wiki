## Mod Set-Up
First thing's first, we need to set up our mod. Chances are, by the time you're looking Inspiration Framework, you have your mod set-up already, but just in case, these are the core files you'll need:

1. `Public/Backgrounds/Backgrounds.lsx`
2. `Public/Backgrounds/BackgroundGoals.lsx`
3. `Public/Tags/[TagId].lsf`

### Backgrounds.lsx
_Note: This is unnecessary if you're just adding goals to vanilla backgrounds_

Here is where you define custom background entries. They'll look something like this:
```xml
<node id="Background">
  <attribute id="Description" type="TranslatedString" handle="h913f8f46gbf83g430cgb3d1ge7c017689ae9" version="6"/>
  <attribute id="Description" type="TranslatedString" handle="h913f8f46gbf83g430cgb3d1ge7c017689ae9" version="6"/>
  <attribute id="DisplayName" type="TranslatedString" handle="h4fce3c63ge9a2g4bfeg9248gfb0c2ee004c1" version="1"/>
  <attribute id="Passives" type="LSString" value="AGTT_BS_Warwyrd"/>
  <attribute id="UUID" type="guid" value="4f816071-1bd3-4c0c-8f3e-6d21bb4f6307"/>
  <children>
    <node id="Tags">
      <attribute id="Object" type="guid" value="1ea45ccc-f072-4d0f-880e-896dbe56038b"/>
    </node>
  </children>
</node>
```

An important think to keep in mind is that Tag object - we'll need to create a custom Background Tag to get ourselves set up properly. For now, make sure you have a newly-generated UUID as the value for your tag. We'll get back to it later.

### BackgroundGoals.lsx
_Note: Always required_

We'll need to define our Background Goals with the UUID of the relevant background and experience reward. We'll also need localization for the description and title, an amount of inspiration points to grant, and a reward level, plus a UUID to identify the goal. For more examples, see `GustavDev/Backgrounds/BackgroundGoals.lsx`

```xml
<node id="BackgroundGoal">
  <attribute id="BackgroundUUID" type="guid" value="ecb6ee29-5805-474b-9eb7-1d5ee7b89eba"/>
  <attribute id="Description" type="TranslatedString" handle="hbec913fdg613dg4b11gabc2g2e8c4130f180" version="1"/>
  <attribute id="ExperienceReward" type="guid" value="90f636c0-2d85-46d8-9760-30b57c664f4b"/>
  <attribute id="InspirationPoints" type="uint32" value="1"/>
  <attribute id="RewardLevel" type="uint32" value="2"/>
  <attribute id="Title" type="TranslatedString" handle="h35f10ee2g177dg4cecga5e3g286ffb336223" version="1"/>
  <attribute id="UUID" type="guid" value="261cf8cb-a978-4560-b8f4-9db43a734509"/>
</node>
```

### Tags
_Note: This is unnecessary if you're just adding goals to vanilla backgrounds_

Finally, we need our background tags. This file will need to be named after its UUID (which we generated in Backgrounds.lsx for that Tag object). This tag is how the underlying Larian code will find the background and its goals, so it's imperative that each background has a unique tag,

```lsx
<node id="Tags">
  <attribute id="Description" type="LSString" value="" />
  <attribute id="DisplayDescription" type="TranslatedString" handle="he2abacb3gaefeg429agba51gc5960d48e096" version="1" />
  <attribute id="DisplayName" type="TranslatedString" handle="h78795127g018bg4dfag80c6g27bd2aec6f90" version="1" />
  <attribute id="Icon" type="FixedString" value="" />
  <attribute id="Name" type="FixedString" value="AGTT_BS_APPRENTICE" />
  <attribute id="UUID" type="guid" value="694f1ffb-bb01-46ba-a6f2-1a82e6bad030" />
  <children>
    <node id="Categories">
      <children>
        <node id="Category">
          <attribute id="Name" type="LSString" value="Code" />
	</node>
	<node id="Category">
	  <attribute id="Name" type="LSString" value="Dialog" />
	</node>
	<node id="Category">
	  <attribute id="Name" type="LSString" value="Background" />
	</node>
      </children>
    </node>
  </children>
</node>
```