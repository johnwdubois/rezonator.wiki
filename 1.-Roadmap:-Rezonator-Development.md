This document presents a list of features, representing desiderata for the development of Rezonator. The features are to be discussed, prioritized, sequenced, and amended, and in some cases deleted. The most critical features will be implemented in the course of developing the first public beta version of Rezonator 0.8, and ultimately Rezonator 0.9 (target: end of summer 2018). Not all features listed here will be developed in this round; the closer to the top, the higher the priority.    

## Summer 2018

Feature	| 	Description
---	| 	---
LinkGrid 	|	for Rez, Track, Stack... . Build structure around linkID, Source, Goal, Role.
Track	|	Mark trackChains (formerly AnaphChains); center them, etc.
Delete	|	Delete a word from a chain, or a line from a stack; mark it as dead
Name changes 	|	wordToken > Text; wordTranscript > Transcript; anaphChain > trackChain; wordSeq > Place
Play 	|	Play audio (space-bar toggles on and off; play current line, stack, screen, etc.)
Save/load 1	|	Use JSON, following youtube videos by Juju Adams and Shaun Spalding    
---	| 	---   
Navigator	|	Basic navigator window functionality
Sort	|	up/down; forward/reverse; column header arrows; checkbox/sort order list
Filter	|	Exclude or include chains/links based on checkbox: Prior, Gap, Post 
Find	|	FindNext, Findall (hits light up in situ, within the standard text display)
HitGrid 1	|	Basic functionality for concordance (single search; sort context columns)
---	| 	---   
Spans 	|	Mark arbitrary span of words; span of lines; create wordID for new spans    
Ratings 	|	Allow user rating of pairs of lines (etc) using 5 or 7-point scale; stars or digits    
Pair	|	Show a pair of lines in context: 1st is highlighted, 2nd is focused, for rating 
Roll	|	Roll through a stack or discourse, showing each pair of lines in succession
Initial pause    |    Checkbox: Reserve display column 1 for initial pause; show initial pause (or not)
Final endtone    |    Checkbox: Reserve display column -1 (last col) for endtone ("TC"; treat as last word of IU (or not)
Word width    |    Checkbox: Set word width to sum of character widths, so text is "close set", displaying as in a typical text editor
Maximize 	|	Maximize Rezonator window size when Rezonator opens
Unicode	|	Use Noto Sans font for all functions
---	| 	---   
Race to infinity 	|	monitor runaways; cap runaway distance; swap; ghost; prevent race to infinity; ghost vs. swap
Swap	|	Swap two adjacent words (to avoid Race to Infinity); mark them as swapped
Jump	|	Jump a word over more than word, to make rez-match easier (e.g. question words, like who, what, where...)
Publish 1    |    Beta version to PC and Mac for testing by Rezonator team    

## Next up

Feature	| 	Description
---	| 	---
Games 1	|	RezTet: Guide each line of words into place, to make a Duet, Trio, Quartet...
Stick/Float	|	each unit in stack becomes an object, called a "stick", that can float around the screen
Stick & ball	|	Words (balls) on a stick (unit); letters (balls) on a stick (word)
Sign    |	User signs in securely with username, leaves signature on all links created, games played etc.
Session    |    Each session gets a unique ID, which is attached to all links created, games played, etc.
HitGrid 2	|	Search by Place (formerly WordSeq): 1 = 1st (forward), -1=last (reverse)
Selective load    |    Let user choose start unit and end unit for loading from file 
Save/load 2	|	Export data to spreadsheet format (CSV) for ease of user access    
LoadAll 1	|	Load all 60 SBCorpus files from XML; save as JSON
LoadAll 2	|	Load all 60 SBCorpus files from JSON
Undo	|	Control-Z undoes most recent function

## Future development

Feature	| 	Description
---	| 	---
Tagging 	|	Allow users to assign tags from a drop-down list    
Coding 	|	Allow users to type ad hoc strings as values/labels attached to words, lines, links, etc.    
Clone/ditto 	|	Create new word by cloning a word in a parallel line, using strikethrough font  
Zero	|	Insert Zero as new word with wordID
Trace    |	Insert Trace as new word with wordID
Columns 	|	Option for more columns (automatic response to large screen size?)
gapGrid 1	|	display gap statistics (length in words, seconds, etc.) 
gapGrid 2	|	display gap words, lines, etc. 
Publish 2    |    Beta version to PC, Mac, and Android, iPhone for testing by Rezonator team    
---	| 	---   
Tiers	|	Develop structures and tools for coding, representing, selecting, displaying, hiding, visualizing, and saving tiers    
Nesting	|	One-to-many relationships: side, turn, prosodic sentence, unit, word, letter screen, etc., suitable for game play. Each word in the unit becomes an object too, and can participate in the game play.    
Pack	|	The player packs up a diagraph, to prep it for scoring. A very important step in game play, with lots of key moves    
Ship	|	The player finalizes the diagraph and submits it for a final score and tournament play
Score	|	The player's diagraph receives a score, according to the Rezonator scoring algorithm
Diffs	|	Calculate the differential between one resonating line and the next
HitGrid 3	|	Advanced functionality: "dual search" concordance 
Turn	|	Tag for backchannel, turn, etc.
---	| 	---   
Copy	|	Copy the links in a chain into a chain of a different type
Merge	|	Merge two chains of the same type
Subtract	|	Subtract the words in one chain from another chain
---	| 	---   
Games 2	|	MemRez: Discover the text that evokes its own prior text
Games 3	|	PokeRez: Draw a good "hand", and play your words well for a high score!
Games 4	|	PeekaChuz: Reveal the hidden words to your partner to help them choose!
Games 5 |       Rez du Jour: A clash of MemRez; MemRez of the Day, Week, Month, Year...
Teams	|	Build structure to support teams working together with Rezonator
Web	|	Develop a web-based framework for Rezonator games, with multi-player online games, central tournament management, central storage of game data, etc. Publish a web-based version of Rezonator, games, etc.