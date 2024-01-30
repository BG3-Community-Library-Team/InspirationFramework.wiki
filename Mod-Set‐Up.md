`TODO: Flesh this out`

## Setting up your Mod for Inspiration Framework
Inspiration Framework requires a few things before it will be useful. If you want to create custom goals for existing Backgrounds, you only need new BackgroundGoal entries. Otherwise, you'll need those, in addition to Background Entries and Background Tags.

### Background Entries
If you're creating Backgrounds, you'll need to create entries in your `Backgrounds/Backgrounds.lsx` file. Your background entries will need to have a Tag (more on that later)

Example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<save>
  <version major="4" minor="0" revision="9" build="307"/>
  <region id="Backgrounds">
    <node id="root">
      <children>
        <node id="Background">
          <attribute id="Description" type="TranslatedString" handle="he2abacb3gaefeg429agba51gc5960d48e096" version="6"/>
          <attribute id="DisplayName" type="TranslatedString" handle="h78795127g018bg4dfag80c6g27bd2aec6f90" version="1"/>
          <attribute id="Passives" type="LSString" value="AGTT_BS_Apprentice;AGTT_BS_Apprentice_SpellBonus;UnlockedSpellSlotLevel2"/>
          <attribute id="UUID" type="guid" value="ecb6ee29-5805-474b-9eb7-1d5ee7b89eba"/>
          <children>
              <node id="Tags">
                <attribute id="Object" type="guid" value="9b134705-d312-41c6-b89d-d0ac41ae3f1d"/>
              </node>
          </children>
        </node>
      </children>
    </node>
  </region>
</save>
```

### BackgroundGoal Entries
In the same folder as Backgrounds, you'll need a BackgroundGoals.lsx file.

Example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<save>
  <version major="4" minor="0" revision="9" build="326"/>
  <region id="BackgroundGoals">
    <node id="root">
      <children>
        <node id="BackgroundGoal">
          <attribute id="BackgroundUUID" type="guid" value="ecb6ee29-5805-474b-9eb7-1d5ee7b89eba"/>
          <attribute id="Description" type="TranslatedString" handle="h548c153fga9bfg4d2ega10cg1a7944ca514b" version="1"/>
          <attribute id="ExperienceReward" type="guid" value="90f636c0-2d85-46d8-9760-30b57c664f4b"/>
          <attribute id="InspirationPoints" type="uint32" value="1"/>
          <attribute id="RewardLevel" type="uint32" value="2"/>
          <attribute id="Title" type="TranslatedString" handle="h3ecb1c44g0349g4cfbgaa2cg2c08cbf22b63" version="1"/>
          <attribute id="UUID" type="guid" value="261cf8cb-a978-4560-b8f4-9db43a734509"/>
        </node>
      </children>
    </node>
  </region>
</save>
```

### Background Tags
For Inspiration Framework to work, you will need to create custom tags for any custom backgrounds you create. (.lsf.lsx)

Example:
```xml
<?xml version="1.0" encoding="utf-8"?>
<save>
	<version major="4" minor="0" revision="0" build="58" lslib_meta="v1,bswap_guids" />
	<region id="Tags">
		<node id="Tags">
			<attribute id="Description" type="LSString" value="" />
			<attribute id="DisplayDescription" type="TranslatedString" handle="he2abacb3gaefeg429agba51gc5960d48e096" version="1" />
			<attribute id="DisplayName" type="TranslatedString" handle="h78795127g018bg4dfag80c6g27bd2aec6f90" version="1" />
			<attribute id="Icon" type="FixedString" value="" />
			<attribute id="Name" type="FixedString" value="AGTT_BS_APPRENTICE" />
			<attribute id="UUID" type="guid" value="9b134705-d312-41c6-b89d-d0ac41ae3f1d" />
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
	</region>
</save>
```