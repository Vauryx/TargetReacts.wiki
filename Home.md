# Welcome to the Target Reacts Wiki!

Hi! This is my first module, please keep that in mind while testing/using this module. This module is aimed at allowing the target to execute certain automatic actions like "shaking" in response to being hit as well as being able to play sounds specific to the target being hit.

## The Audio Database
The target reaction sound paths must be provided in module settings via a JSON file. The file should be setup like below:
	
	{

		"Thug":

			{"dead": "Audio/Neverwinter_Assets/Combat/Hurt_Sounds/Male_Humanoid/dead.wav",

				"hurt": ["Audio/Neverwinter_Assets/Combat/Hurt_Sounds/Male_Humanoid/hit1.wav",

						"Audio/Neverwinter_Assets/Combat/Hurt_Sounds/Male_Humanoid/hit2.wav",

						"Audio/Neverwinter_Assets/Combat/Hurt_Sounds/Male_Humanoid/hit3.wav"]},
		"Mimic":

			{"dead": "Audio/Neverwinter_Assets/Combat/Hurt_Sounds/Devil/dead.wav",

				"hurt": ["Audio/Neverwinter_Assets/Combat/Hurt_Sounds/Devil/hit1.wav",

						"Audio/Neverwinter_Assets/Combat/Hurt_Sounds/Devil/hit2.wav"]},
	}
	
The general structure is 
	
	{
			"NPC NAME" : {"dead" : ["DeathSound1Path", "DeathSound2Path"], 
							"hurt" : ["HurtSound1Path", "HurtSound2Path"]}
	}
The dead and hurt objects can be single paths or arrays of paths. These paths are used to register a database with sequencer and then played when the monster whose name is recognized gets hurt or dies.

<iframe width="560" height="315" src="https://www.youtube.com/embed/PV8iikcAlA8" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
