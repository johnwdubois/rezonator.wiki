<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html>
<head>
	<meta http-equiv="content-type" content="text/html; charset=windows-1252"/>
	<meta name="generator" content="LibreOffice 6.0.4.2 (Windows)"/>
	<meta name="created" content="2018-07-24T07:09:24.620000000"/>
	<meta name="changed" content="2018-07-30T17:08:44.466000000"/>
</head>
<body lang="en-US" dir="ltr">
<p>This document describes the various search functions in Rezonator,
presenting the functions as well as the strategies, variables, and
data structures (e.g. grids) that are relevant to implementing the
functions. Beginning with the familiar findAll function, it goes on
to describe related functions including the Heat Map, concordance,
and dual search (a.k.a. gap search) functions. The functions are
listed in priority order, most important first.</p>
<p>	The distinctive Rezonator approach to search functions depends on
creating a hitGrid, containing the results of the search (&quot;hits&quot;)
plus other relevant information, such as a list of gap words. Thus
the page describing the hitGrid should be consulted in conjunction
with the current page.</p>
<h1 class="western">FindAll</h1>
<p>	The findAll function is designed to collect hits from a search
space (i.e. a search domain), and to display them in an intuitive and
useful fashion. A &quot;hit&quot; is a word instance that matches a
user-specified search expression. In the simplest case, the user
types a string that defines the search expression, directly
representing the string to be searched for. 
</p>
<p>	To achieve its results, the FindAll function constructs the
hitGrid. Because each hit is a word instance (a.k.a. word token), it
has a unique wordID, which is represented in the hitGrid. By default,
the FindAll function (1) searches for whole words; (2) searches in
the Text field of the word (not the Transcript field); (3) is
case-insensitive.</p>
<p>	In the simplest version of the display, the hits are simply
highlighted &quot;in place&quot;, i.e. displayed in their normal
location in the discourse view. (This is similar to the FindAll
function in a standard text editor such as Notepad++). 
Alternatively, in the Concordance view, the hits are centered in a
column running down the middle of the display (&quot;Column 0&quot;),
and text that is not associated with any hit is not displayed. 
</p>
<p>	For more advanced searches, a wild card may be included along
with the literal string. In addition, an advanced search may specify
the word class (noun, verb, etc.), and may specify the Place of the
word, or the location/sequence within its Unit.  (That is, users can
search for a specific word when it appears as the first word of the
intonation unit, or the last word, or second to last word, etc.).
Another advanced search function is the double search, in which two
search expressions are specified, along with a &quot;gap&quot; which
allows one or more words to appear between them. In the Concordance
view, important Gap statistics (information about Gap length, etc.)
can be displayed in the right margin.</p>
<p>	Most of the values for the variables indicated below are retained
and represented in the hitGrid itself. (A few variables, such as
searchSpace, may not be needed.)</p>
<p>	The FindAll function may be used as the basis of a concordance
display, as well as a a simple findNext function, and the Heat Map
(see below).</p>
<p><br/>
<br/>

</p>
<table width="100%" cellpadding="7" cellspacing="0">
	<col width="60*">
	<col width="196*">
	<tr valign="top">
		<td width="23%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><font face="Arial, sans-serif"><b>Variable</b></font></p>
		</td>
		<td width="77%" style="border: 1px solid #000000; padding: 0.04in">
			<p><font face="Arial, sans-serif"><b>Description</b></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>hitID</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>unique identifier for each hit (Hit = word instance that
			matches the  search expression; represented by its wordID)</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>Hit</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>If the word is a hit (i.e. matches the search expression), set
			to TRUE. <br/>
But if the word is only in the hitGrid as a &quot;guest&quot;
			(i.e. it is only present because it is part of the context of a
			word that actually is a hit), set to FALSE.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>Dead</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>By default, set to FALSE, meaning that the hit is alive or
			active. If the user manually deletes a hit from the list of hits,
			set Dead = TRUE. 
			</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchSpace 
			</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Where to search for hits (e.g. unitGrid, lineGrid, current
			Stack, current Rezchain, current Trackchain, etc.). Default:
			searchSpace = unitGrid.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>displayConcordance</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>By default, set to FALSE. That is, hits are highlighted &quot;in
			place&quot;, in their normal location in the discourse view
			(similar to Notepad++ FindAll). <br/>
If set to TRUE, hits are
			centered in a column running down the middle of the display
			(&quot;Column 0&quot;), and information about Gap length (etc.) is
			displayed in the right margin.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchTokens</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>By default, the search is limited to words only (i.e. entries
			for actual words, which the wordGrid value for Kind = word).
			(Default: searchTokens = FALSE)  <br/>
Alternatively, the search
			can include not just words but all tokens, e.g. pause, breath,
			laugh, grunt (searchTokens = TRUE).  
			</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchTranscript</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>By default, the search looks at the word's Text field to see if
			it matches the search expression (searchTranscript = FALSE).
			Alternatively, it can look at the word's Transcript field
			(searchTranscript = TRUE).</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>matchCase</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>By default, the search is case insensitive (matchCase = FALSE).
			Alternatively, the user can specify that the search is case
			sensitive (matchCase = TRUE).</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchExpression1</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>user-specified string to search for. <br/>
May include wild
			cards (* = any number of characters; % = 0 or 1 character).
			Eventually, may include regular expressions.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchPlaceMin1</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>user-specified minimum value for Place (formerly wordSeq),
			counting within the Unit of the current word; to be included as an
			additional constraint on the words returned as hits. 
			</p>
			<p>Positive integers count forward from the first word in the
			Unit; <br/>
negative integers count backward from the last word in
			the unit.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchPlaceMax1</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>user-specified maximum value for Place (same as
			searchPlaceMin1). <br/>
Cannot be less than the minimum value. 
			</p>
			<p>If minimum and maximum value are the same, specifies exactly
			one Place.</p>
			<p style="font-style: normal">If no value is specified by user,
			set searchPlaceMax1 to the same as searchPlaceMin1.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchTag1</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>user-specified tag (e.g. wordClass = noun, verb, etc.), to
			included as an additional constraint on the words returned as hits</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>hit1WordID</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>wordID of the hit (for hits corresponding to the first search
			expression)</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>hit1Text</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>wordText of the hit  (for hits corresponding to the first
			search expression)</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>contextPriorLength</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>User-specified number of words to collect as the pre-hit
			context (default=50 words)</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>contextPostLength</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>User-specified number of words to collect as the post-hit
			context (default=50 words)</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>contextPriorList</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Ordered list of wordID's for words that appear in the immediate
			prior context of the hit.<br/>
In a single search, these are the
			words that precede the search expression. <br/>
In a double
			search, these are the words that precede the first search
			expression.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>contextPostList</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Ordered list of wordID's for words that appear in the immediate
			post context of the hit.</p>
			<p>In a single search, these are the words that follow the search
			expression. <br/>
In a double search, these are the words that
			follow the second search expression.</p>
		</td>
	</tr>
</table>
<h1 class="western">FindNext</h1>
<p style="margin-bottom: 0in; line-height: 100%">FindNext is a simple
function, which moves the cursor to the next instance of a word that
satisfies the search expression. This resembles the &quot;Find Next&quot;
function of many text editors, word processors, etc. (The default is
to search down, but searching up can be specified by the user too.)</p>
<p style="margin-bottom: 0in; line-height: 100%">(The FindNext
function can be considered a simplified version of the FindAll
function, with a limited subset of options.)</p>
<h1 class="western">Heat Map</h1>
<p>Once the FindAll function is in place, it is a fairly simple next
step to create a basic Heat Map. In effect, the Heat Map uses the
FindAll function to implement a ready-made search that focuses on
certain elements that correlate with emotional, affective, or
interactional &quot;heat&quot;. For example, laughter, interjections,
speech overlap, etc. are likely to point to relatively lively
portions of the discourse. In the Heat Mpa, laughter may be specially
marked (for example, highlighted with a yellow background). The Heat
Map is sensitive to the intensity of the laughter: the more laugh
pulses in a given intonation unit, the deeper the color saturation.
(Note that one pulse of laughter corresponds to one &quot;@&quot;
sign.) In addition, words that are nearby get a spill-over effect:
within a specified distance of a cluster of multiple @ signs, the
words receive a mild yellow coloring (less saturated).</p>
<h1 class="western">Dual Search</h1>
<p>The dual search function is largely based on the single search
function. It mostly uses the same strategies and variables, plus a
few more. Each pair of search expressions in a dual search produces a
pair of hits, but also allows for a gap between them. The gap between
the paired hits contains one or more words (actually, zero or more).
The list of words occurring in the gap can be interesting. Also
interesting is the length of the gap (measured in words or seconds,
etc.)</p>
<p><br/>
<br/>

</p>
<p style="font-style: normal"><font size="4" style="font-size: 14pt"><span style="font-weight: normal">T</span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">his
is a schematic mock-up of the dual search screen</span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">.
The first </span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">4
rows</span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">
</span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">show</span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">
the</span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">
user input</span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">,
specifying the two search expressions, and also specifying how long
the gap should be (by default, zero to 5 words). For &quot;Place&quot;,
a positive integer indicates where in the unit the word appears (1st
word, 2nd word, 3rd word....). In contrast, a negative integer (-1,
-2, -3) counts off from the end of the unit (last word, 2nd to last
word...).</span></font></p>
<table width="100%" cellpadding="7" cellspacing="0">
	<col width="30*">
	<col width="55*">
	<col width="19*">
	<col width="46*">
	<col width="19*">
	<col width="60*">
	<col width="27*">
	<tr valign="top">
		<td width="12%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="right"><br/>

			</p>
		</td>
		<td width="22%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center" style="font-weight: normal"><font face="Arial, sans-serif"><i>Prior
			Context</i></font></p>
		</td>
		<td width="7%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Arial, sans-serif"><i><b>Hit 1</b></i></font></p>
		</td>
		<td width="18%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Arial, sans-serif"><i><b>Gap</b></i></font></p>
		</td>
		<td width="7%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Arial, sans-serif"><i><b>Hit 2</b></i></font></p>
		</td>
		<td width="23%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center" style="font-weight: normal"><font face="Arial, sans-serif"><i>Post
			Context </i></font>
			</p>
		</td>
		<td width="11%" style="border: 1px solid #000000; padding: 0.04in">
			<p align="center"><font face="Arial, sans-serif"><i><b>Gap Stats</b></i></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="right"><font face="Arial, sans-serif"><i><b>Search Term</b></i></font></p>
		</td>
		<td width="22%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><br/>

			</p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font size="2" style="font-size: 10pt">I</font></p>
		</td>
		<td width="18%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><br/>

			</p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font size="2" style="font-size: 10pt">that</font></p>
		</td>
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><br/>

			</p>
		</td>
		<td width="11%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p><br/>

			</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="right"><font face="Arial, sans-serif"><i><b>Place</b></i></font></p>
		</td>
		<td width="22%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><br/>

			</p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font size="2" style="font-size: 10pt">1</font></p>
		</td>
		<td width="18%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font size="2" style="font-size: 10pt">0-5</font></p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font size="2" style="font-size: 10pt">-1</font></p>
		</td>
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><br/>

			</p>
		</td>
		<td width="11%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p><br/>

			</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="right"><font face="Arial, sans-serif"><i><b>Tag</b></i></font></p>
		</td>
		<td width="22%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><br/>

			</p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><br/>

			</p>
		</td>
		<td width="18%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><br/>

			</p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><br/>

			</p>
		</td>
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><br/>

			</p>
		</td>
		<td width="11%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p><br/>

			</p>
		</td>
	</tr>
</table>
<p><br/>
<br/>

</p>
<p style="font-style: normal"><font size="4" style="font-size: 14pt"><span style="font-weight: normal">The
following table shows a partial sample of the </span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">search
results</span></font><font size="4" style="font-size: 14pt"><span style="font-weight: normal">:</span></font></p>
<p style="margin-bottom: 0in; font-style: normal; line-height: 100%"><br/>

</p>
<table width="100%" cellpadding="7" cellspacing="0">
	<col width="30*">
	<col width="55*">
	<col width="19*">
	<col width="46*">
	<col width="19*">
	<col width="60*">
	<col width="27*">
	<tr valign="top">
		<td width="12%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="right"><font face="Arial, sans-serif"><i><b>Hits</b></i></font></p>
		</td>
		<td width="22%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center" style="font-weight: normal"><font face="Arial, sans-serif"><i>Prior
			Context</i></font></p>
		</td>
		<td width="7%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Arial, sans-serif"><i><b>Hit 1</b></i></font></p>
		</td>
		<td width="18%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Arial, sans-serif"><i><b>Gap</b></i></font></p>
		</td>
		<td width="7%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Arial, sans-serif"><i><b>Hit 2</b></i></font></p>
		</td>
		<td width="23%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center" style="font-weight: normal"><font face="Arial, sans-serif"><i>Post
			Context </i></font>
			</p>
		</td>
		<td width="11%" style="border: 1px solid #000000; padding: 0.04in">
			<p align="center"><font face="Arial, sans-serif"><i><b>Gap Stats</b></i></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="right"><font face="Arial, sans-serif"><i><b>Hits</b></i></font></p>
		</td>
		<td width="22%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><font size="2" style="font-size: 10pt">if that's what you
			think.</font></p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font size="2" style="font-size: 10pt">... <b>I </b></font>
			</p>
		</td>
		<td width="18%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font size="2" style="font-size: 10pt"><b>think
			that's nice</b></font></p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font size="2" style="font-size: 10pt"><b>that,</b></font></p>
		</td>
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><font size="2" style="font-size: 10pt">... they invited you to
			his birthday,</font></p>
		</td>
		<td width="11%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p><font size="2" style="font-size: 10pt">4 words</font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="12%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="right"><br/>

			</p>
		</td>
		<td width="22%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><font face="Liberation Serif, serif"><font size="2" style="font-size: 10pt">...
			be utilized, .. effectively and efficiently, ... to get a bigger
			bang for the buck. PATTY; ... kay ##,</font></font></p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Liberation Serif, serif"><font size="2" style="font-size: 10pt"><b>I</b></font></font></p>
		</td>
		<td width="18%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Liberation Serif, serif"><font size="2" style="font-size: 10pt"><b>just
			wanted to say </b></font></font>
			</p>
		</td>
		<td width="7%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p align="center"><font face="Liberation Serif, serif"><font size="2" style="font-size: 10pt"><b>that,</b></font></font></p>
		</td>
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p style="margin-bottom: 0in"><font face="Liberation Serif, serif"><font size="2" style="font-size: 10pt">..
			there's also some other opportunities for,</font></font></p>
			<p><font face="Liberation Serif, serif"><font size="2" style="font-size: 10pt">...um,
			... organizations that are new, .. in the networking process,</font></font></p>
		</td>
		<td width="11%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p><font face="Liberation Serif, serif"><font size="2" style="font-size: 10pt">4
			words</font></font></p>
		</td>
	</tr>
</table>
<p><br/>
<br/>

</p>
<p><br/>
<br/>

</p>
<p>	The additional variables pertain to the specification of two
search expressions instead of one, and to the gap between the two
hits. The following table lists the variables relevant to the dual
search function.</p>
<table width="100%" cellpadding="7" cellspacing="0">
	<col width="60*">
	<col width="196*">
	<tr valign="top">
		<td width="23%" style="border-top: 1px solid #000000; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0.04in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p><font face="Arial, sans-serif"><b>Variable</b></font></p>
		</td>
		<td width="77%" style="border: 1px solid #000000; padding: 0.04in">
			<p><font face="Arial, sans-serif"><b>Description</b></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchExpression2</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>A second user-specified string to search for. This is a &quot;double
			search&quot;. Users may choose to specify this or not. Same as
			searchExpression1.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchPlaceMin2</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Similar to searchPlaceMin1.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchPlaceMax2</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Similar to searchPlaceMax1.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>searchTag2</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Similar to searchTag1.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>gapLengthMin</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>User-specified value for the minimum number of words that can
			occur between the first and second search expression. Only
			relevant for double searches (searches with two search expressions
			specified). Default is 0.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>gapLengthMax</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>User-specified value for the maximum number of words that can
			occur between the first and second search expression. Only
			relevant for double searches (searches with two search expressions
			specified). Default is 5.</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>hit2WordID</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>wordID of the hit, for hits corresponding to the second search
			expression. (Similar to hit1WordID)</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>hit2Text</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>wordText of the hit, for hits corresponding to the second
			search expression.(Similar to hit1WordText)</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>gapList</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Ordered list of wordID's for words that appear in the gap
			between the two hits (when two search expressions are specified)</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>gapLengthWords</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Count of the number of words in the gap</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>gapLengthTokens</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Count of the number of tokens in the gap</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>gapLengthUnits</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Count of the number of boundaries between units in the gap</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="23%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">
			<p>gapLengthTime</p>
		</td>
		<td width="77%" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">
			<p>Count of the number of seconds (and milliseconds) in the gap</p>
		</td>
	</tr>
</table>
<h2 class="western"></h2>
</body>
</html>