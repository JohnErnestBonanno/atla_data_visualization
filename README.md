A Text Analysis of Avatar: The Last Airbender

Pound for pound, Avatar: The Last Airbender, abbreviated as ATLA is the greatest TV show ever made. We aren't talking about "the blue people" from James Cameron's Avatar (although shout out to the intern who decided to name the valuable mineral "unobtanium"). We don't speak of [M. Night Shyamalan's 3.9](https://www.imdb.com/title/tt0938283/), [5% Tomatometer](https://www.rottentomatoes.com/m/last_airbender) "The Last Air Bender." Nor am I referring to [Netflix's live action version](https://www.imdb.com/title/tt9018736/), which I thought was okay, but didn't make it through the first season.

No we are talking about the original Nickelodeon that aired from 2005 to 2008. Similar to my other post on Animorphs, Avatar: The Last Airbender also dealt with mature themes not usually presented in children's animation including war, genocide, and imperialism. 

Given this is my favorite TV show of all time, I wanted to create a data visualization project that explored which characters spoke the most, how that differed by ethnicity/tribe (i.e Water Tribe or Fire Nation), and how this changed across episodes and seasons.

More specifically, this project was broken up into different two different parts:
1. **Pulling and enriching data** 
    * Data was pulled from the [Avatar Wiki](https://avatar.fandom.com/wiki/Avatar_Wiki) using Beautiful Soup.  High level steps included:
    * Pulling each episode transcript (BeautifulSoup) 
    * Counting the number of words each character said (Pandas)
    * Adding each character's ethnicity (i.e Water Tribe) based on the Wiki
    * Adjusting ethnicity mapping as needed (for example, I needed to map "young Zuko" as Fire Nation)
2. **Pulling Insights from the Visualizations** 
Creatively visualize the final output

Tech Used:
- BeautifulSoup
- Requests
- PATH

Use of AI:
* Claude assisted in the creation of the pulling/enriching python files. In particular, AI was helpful with:
    * setting up proper request structure with the Avatar Wiki
    * cleaning text via Regular Expressions and removing stage instructions
    * scaling a single episode to the entire series
    * iterating on data visualizations


Findings:
- TBD

Future Work:
- I could create a manual mapping file for charcters that don't have an ethnicity according to the wiki. For example, despite being obvisouly Fire Nation, neither "Young Azula" nor "Young Zuko" are listed as such. From there, specific judgment calls would have to be made. I'd argue that Appa ic clearly an Air Nomad, but I'm not sure Momo would follow that definition. Do we assume the actress that plays Katara in Book 3's "The Ember Island Players" is Fire Nation? That being said, I don't think it changes the final data visualizations.

Upskill Lessons
* Proper folder design
    * I focused on using an src structure with extract, transform, and viz to improve reproducability. 
    * Creating a seperate folder for exploratory notebooks kept my work much cleaner.
* UV instead of pip
    * Historically, I've always used pip to install packages in python, but for this project I experimented with uv which is both faster and can handle virtual environments
* Use PATH's pathlib
    * In using a proper folder structure with src, I needed a more robust way to navigate folders. Pathlib allowed me to move in and out of src's data folders
* CoCoding w/ AI
    * I personally find it better to ask AI for help on individual parts of code, rather than trying to "one-shot" the entire ask, otherwise, in my opinion, too much of the code gets abstracted away and troubleshooting becomes diffucult. However, I think it is worth it to trade speed for understanding.  
    * AI is also helpful in tweaking specific paramters within a graph


