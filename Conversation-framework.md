
## Starting a conversation
Too start a conversation you need to call the following script

	[_unit_1, _unit_2, "converation_id", {script}, _args] call pr0_fnc_dialogue_createConversation;
	
	* _unit_1 [Object]: unit who is talking to _unit_2.
	* _unit_2 [Object]: unit who is talking to _unit_1. (can't be the player, player is always _unit_1)
	* _converation_id [String]: The ID of the conversation you want to play
	* _script[Script](optional): Script you like to execute after the conversation is over (or aborted)
	* _args[Any](optional): Arguments you like to pass to all scripts that are run inside the conversation
 
## Creating conversation
All the conversations are stored in a massive array. When the createConversation script is called the framework will search in this array for the converation_id that was given. This array contains sub arrays, lets call them NODES that look as followed:

	["converation_id",{
		[
			[TYPE_SENTENCE, "Hello, player", 2],
			[TYPE_SENTENCE, "Hello, ai", 1],
			[TYPE_JUMP_TO, "next_converation_id"]
		]
	}],

As you can see its basically the following ["converation_id",_script]. The script is called by the framework when the conversation_id correspond with that of what is being called for with pr0_fnc_dialogue_createConversation. One important thing is that the script returns a array, lets call this array the converstation_array. The conversation_array needs to contain atleast a sentence or a question. There are some other types that i will try too explain now.

## Types

### TYPE_SENTENCE
Use this when you want to create a sentence.

	[TYPE_SENTENCE, _text, _int_speaker, {script}, _args];
	* _text[String,Array]: the text that will be displayed. This can be a simple string or a array of strings.
				When a array is given the framework will chose one randomly
	* _int_speaker[Int]: 1 or 2 depending on who you want to speak
	* _script[Script](optional): Script that needs to be called when the sentence is shown
	* _args[Any](optional): Arguments you like to pass too the _script 
### TYPE_HINT 
Use this when you want to create a silence sentence (usefull for hints). It only shows up for the player who has the conversation, so other players wont see this.

	[TYPE_HINT, _text, {script}, _args];
	* _text[String,Array]: the text that will be displayed. This can be a simple string or a array of strings.
				When a array is given the framework will chose one randomly
	* _script[Script](optional): Script that needs to be called when the sentence is shown
	* _args[Any](optional): Arguments you like to pass too the _script 

### TYPE_QUESTION
When you want to a question you need both a TYPE_QUESTION and also TYPE_OPTION. TYPE_QUESTION is used for the question it self and is used like this:

	[TYPE_QUESTION, _text, {script}, _args];
	* _text[String,Array]: the text that will be displayed. This can be a simple string or a array of strings.
				When a array is given the framework will chose one randomly
	* _script[Script](optional): Script that needs to be called when the question is asked
	* _args[Any](optional): Arguments you like to pass too the _script 

### TYPE_OPTION
This type needs to be used together with TYPE_QUESTION. It is used to create options(possible answers) for your question.

	[TYPE_OPTION, _text, _jump ,{script}, _args];
	* _text[String]: the text that will be displayed as option
	* _jump[String]: This is the converation_id (node_id) that is called if this option is selected
	* _spoken_text [String, Array]: This is the text that will be spoken when the option is selected.
					This allows you to name the option simple but have a bit more
					information in the spoken text can be a simple string or a array of strings.
					When a array is given the framework will chose one randomly
	* _script[Script](optional): Script that needs to be called when the question is asked
	* _args[Any](optional): Arguments you like to pass too the _script 

### TYPE_JUMP_TO
This is used at the end of a conversation_array to jump to the next node using a converation_id.

	[TYPE_JUMP_TO, _jump ,{script}, _args];
	* _jump[String]: This is the converation_id (node_id) where the framework will jump to next
	* _script[Script](optional): Script that needs to be called when the question is asked
	* _args[Any](optional): Arguments you like to pass too the _script 

### TYPE_EVENT_XXX
There are a few events that can happen that causes the conversation to end. The event types are used when you want something to happen in such a case. The following events are available:

	* TYPE_EVENT_WALKED_AWAY	triggers when player walks away when he was asked a question
	* TYPE_EVENT_OUT_OF_TIME	triggers when player 
	* TYPE_EVENT_DEATH		triggers when one of the units was killed
	* TYPE_EVENT_UNEXPECTED_END	triggers when one of the above events occur
	* TYPE_EVENT_END		triggers when the conversation is ended (always runs)

And are used as followed:

	[TYPE_EVENT_XXX, _jump ,{script}, _args];
	* _jump[String]: This is the converation_id (node_id) where the framework will jump to next
	* _script[Script](optional): Script that needs to be called when the question is asked
	* _args[Any](optional): Arguments you like to pass too the _script 

## Ending a conversation
There is only one way to stop a conversation and this is done by jumping to node #end

	[TYPE_JUMP_TO, "#end"];

Well i was not really honest 3 more ways:
* Units get to far apart
* One unit dies
* You failed to answer a question in time

# Example

## Example simple
Simple conversations without the use of optional scripts

	["math_intro",{
		[
			[TYPE_SENTENCE, "Hello, player", 2],
			[TYPE_SENTENCE, "Hello, ai", 1],
			[TYPE_JUMP_TO, "math_question"]
		]
	}],
	["math_question",{
		[
			[TYPE_QUESTION, "What is 1+1?"],
			[TYPE_OPTION, "2", "math_good"],
			[TYPE_OPTION, "4", "math_bad"],
			[TYPE_EVENT_WALKED_AWAY, "math_WALKED_AWAY"],
			[TYPE_EVENT_OUT_OF_TIME, "math_OUT_OF_TIME"]
		];
	}],
	["math_WALKED_AWAY",{
		[
			[TYPE_SENTENCE, "Yes walk away!", 2],
			[TYPE_JUMP_TO, "#end"]
		];
	}],
	["math_OUT_OF_TIME",{
		[
			[TYPE_SENTENCE, "To slow", 2],
			[TYPE_JUMP_TO, "#end"]
		];
	}],
	["math_good",{
		[
			[TYPE_SENTENCE, ["You got it!","Not bad"], 2],
			[TYPE_JUMP_TO, "#end"]
		];
	}],
	["math_bad",{
		[
			[TYPE_SENTENCE, "No stupid try again!", 2],
			[TYPE_JUMP_TO, "math_question"]
		];
	}],

## Example with some scripts
Using pushback you can create random outcomes

	["civilian_talk_hello",{
		params["_player","_civilian"];
		private _return = [
			[TYPE_SENTENCE, [
				"Hey, can I talk to you for a moment?",
				"Hi! Can I talk to you?",
				"Hey, do you have a second?",
				"Hey! Got a minute?",
				"Hey, I'd like to talk to you."
			], 1]
		];
		if (random 1000 < 5) exitWith {
			_return pushBack [TYPE_SENTENCE, [
				"I am nothing but a simulation on some computer.",
				"This all is not real! This is a simulation! What shall we do now?",
				"How can you prove that this world is real? It's all a simulation!",
				"Me and you and this world, we are just a bunch of 1s and 0s!",
				"Help! I don't remember what happened to me 3 minutes ago. I just appeared out of nowhere!!",
				"What has happened? All my furniture is gone and I must sleep on the floor now.",
				"I think therefore I am.",
				"To be is to be perceived.",
				"The only thing I know is that I know nothing",
				"Nothing is enough for the man to whom enough is too little."
			],2,{__BOOST_SUSP}];
		};
		_return pushBack [TYPE_JUMP_TO, "civilian_talk_main_question"];

		_return;
	}]

## Example with scripts 2
This shows how to use TYPE_EVENT_END and how to call scripts per sentences (see first sentence)

	["civilian_untying_complete",{
		params["_caller","_target"];
		[
			[TYPE_EVENT_END, "#end", {
				[_this, {
					params ["_caller","_target"];

					// Make sure the civilian is allowed to move again
					_target enableAI "MOVE";
					_target enableAI "AUTOTARGET";
					_target enableAI "ANIM";
					_target setBehaviour "SAFE";

					// Run far away!
					_target call pr0_fnc_CivieRunAway;

					// Increase area activity
					CALLSM("AICommander", "addActivity", [ENEMY_SIDE ARG getPos _caller ARG (10+random(20))]);
				}] remoteExec ["call", _target];
			}],
			[TYPE_SENTENCE, "There you go, tell your friends of what transpired here today!", 1,{
				params["_caller","_target"];
				// On server
				[_target, {
					// Untie them
					_this playMoveNow "Acts_ExecutionVictim_Unbow";
					// Make sure they don't get arrested again
					_this setVariable [UNDERCOVER_TARGET, false, false];
				}] remoteExec ["call", _target];
			}],
			[TYPE_SENTENCE, "Thank you! One of those thugs dropped this, perhaps it is of interest to you.", 2],
			[TYPE_SENTENCE_SILENCE, "(You take the papers handed to you)", 1],
			[TYPE_SENTENCE, "Thank you, you should get out of here now, more will be coming.", 1],
			[TYPE_SENTENCE, "I will, and you should go carefully aswell, they will be looking for you now!", 2],
			[TYPE_JUMP_TO, "#end",{systemChat "The enemy has taken note of the increased activity in this area!"}]
		];
	}]