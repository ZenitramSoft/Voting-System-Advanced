🛑 IMPORTANT — Before You Begin
You must log in to the Q-SYS Core’s IP address, navigate to the Files section, and create a new folder named exactly:
My Files
✅ The folder name must be spelled exactly as shown — with a capital M and F, and a space in between.
❗️If this folder does not exist, the ExportVote function will fail, even if you're live with a Core.
________________________________________
✅ What’s Included in the Voting Interface
Control Name	Type	Purpose
VoterName[i]	Arrayed Text Box	Where each voter types their name
ChoicesComboBox[i]	Arrayed Combo Box	Dropdown menu for each voter to select "Yes", "No", or "Abstain"
LED[i]	Arrayed LED	Shows live color feedback based on the vote
VoterNameFB[i]	Arrayed Text Box	Displays the name entered by each voter
VoteFB[i]	Arrayed Text Box	Displays each voter's name, vote, and agenda item
AgendaItem[i]	Arrayed Text Box	Enter meeting agenda items (topics to be voted on)
AgendaItemFB[i]	Arrayed Text Box	Displays agenda items for feedback (read-only)
VotingFor	Combo Box	Select the agenda item/topic to vote on
StartVote	Toggle Button	Starts the voting session
EndVote	Button	Ends the voting session and shows results
VoterCount	Numeric Knob	Sets the number of active voters
Results	Text Box	Displays full vote summary
Talley	Text Box	Displays vote tally (Yes/No/Abstain count)
VoteCount	Text Box	Displays how many people voted out of the total
ExportVote	Button	Exports voting results as a uniquely named .txt file
________________________________________
⚙️ How to Use the Voting System
1. Set Up Agenda Items
•	Enter each agenda item/topic in the AgendaItem[i] boxes.
•	AgendaItem[i] and AgendaItemFB[i] must always correspond in numbers.
•	AgendaItemFB[i] is read-only and used for feedback display.
2. Prepare for Voting
•	Set the number of voters using the VoterCount knob.
o	Example: If you have 15 voters, set VoterCount to 15.
•	Ensure all arrayed controls (e.g., VoterName[1] to VoterName[15]) match this number.
•	Select the agenda item/topic to vote on using the VotingFor dropdown.
3. Start Voting
•	Toggle StartVote ON to begin voting.
•	Each voter:
o	Enters their name in VoterName[i] → appears in VoterNameFB[i].
o	Selects their vote from ChoicesComboBox[i].
o	LED changes color:
	🟩 Yes → Green
	🟥 No → Red
	🟨 Abstain → Yellow
o	Vote appears live in VoteFB[i] as:
"Name - Vote (Agenda Item)"
e.g., Billy - Yes (Budget Approval)
4. End Voting
•	Toggle StartVote OFF or press the EndVote button.
•	The system will:
o	Turn all LEDs black
o	Display full vote summary in Results
o	Show vote tally in Talley
o	Show number of voters in VoteCount
5. Export Results
•	Press ExportVote to export results as a .txt file (e.g., VoteResults_2025-09-12_16-45-23.txt).
•	⚠️ Only one export is allowed per voting session.
•	You must be live with a Q-SYS Core — exporting does not work in emulation or offline mode.
________________________________________
🔁 What Happens When the Script Restarts or Voter Count Changes
✅ Automatically:
•	All dropdowns are cleared
•	All LEDs are set to black
•	Results, Talley, and VoteCount are cleared
•	StartVote is set to OFF
•	Voter names are preserved until changed manually
•	Agenda items and feedback are preserved until changed manually
⚠️ Only one export per voting session is allowed.
________________________________________
⚠️ Notes
•	The system is expandable: it works with any number of voters as long as:
o	VoterCount matches the number of active voters
o	All arrayed controls are defined for that number
•	Maximum tested limit: 32 voters
•	Exported files are saved in the Core’s file system with a unique timestamp
•	AgendaItem[i] and AgendaItemFB[i] must always correspond in numbers
•	You must be live with a Q-SYS Core for the export to work
