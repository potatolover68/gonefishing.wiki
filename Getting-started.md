As the [login page](https://gonefishing.toolforge.org/login) implies, 🎣 is a tool to find starting points for sockpuppetry. That is about all the login page implies. 🎣 is a tool to find starting points for sockpuppetry *using AI [stylometric](https://en.wikipedia.org/wiki/Stylometry) (writing style) analysis.*
## Basic usage
Say I want to find accounts with similar writing styles as [Drumptf](https://en.wikipedia.org/wiki/User:Drumptf). I would enter their username into the prompt:

<img width="708" height="28" alt="image" src="https://github.com/user-attachments/assets/1e605fd9-3978-407e-82f9-1163f3b70e42" />

Then press compare. "Drumptf" will then be queued for processing. Depending on the number of "useful edits", that is, edits that 🎣 is able to extract useful information from, this can take anywhere from 5 to 120 seconds, though usually less than 20 seconds. Reload to see the status of all queued accounts (including accounts queued by other users of 🎣).

> [!NOTE] 
> 🎣 automatically filters out automated edits using [XTool's list](https://meta.wikimedia.org/wiki/MediaWiki:XTools-AutoEdits.json), with additional processing to remove templates, references and other "simple" (not very unique or personal) wikitext.

<img width="716" height="93" alt="image" src="https://github.com/user-attachments/assets/f081991e-4876-4b45-8d97-e67a66e6fa37" />

### Comparison page
Once an account is processed, you will be brought to the comparison page. The biggest part of the comparison page is the accounts table, which lists previously compared accounts in order of most similar writing style.
> [!WARNING]
> A similarity greater than 0.80-0.85 is a good threshold for "these accounts might be the same person" for new users (>0.90 for more experienced editors), however, also do note that, by its very nature, good encyclopedic writing is dispassionate and bland, so when comparing ultra-experienced editors take the similarity score with an extra large grain of salt. Also do note that AI-generated text also tends to be ranked as incredibly similar to other AI text, so take from that what you will.

Here you can also filter the accounts table using the filtering options (which should be self-explanatory) and add tags (detailed below).
> [!TIP]
> Selected rows will not be unselected even when filters exclude them; when filters exclude them they will also be unaffected by the <kbd>Select all</kbd>/<kbd>Unselect all</kbd> buttons.

<img width="1267" height="208" alt="image" src="https://github.com/user-attachments/assets/5a65c6c9-247a-4b42-806f-de117e64e2e7" />

#### Tags

Tags can aggregate multiple accounts into one "pseudo-user", which will be compared against existing users like any other previously compared user. For example, in the above screenshot, notice how the queried account is most similar to "TotalTruthTeller24", which doesn't have an account creation date, edits, userpage, etc. That is a tag, aggregating the edits of all known TotalTruthTeller24 socks, so that there is more data to compare to. Existing tags can be viewed [here](https://gonefishing.toolforge.org/tags). To add one or more users to a tag, select them all with the <kbd>Select all</kbd>/<kbd>Unselect all</kbd> buttons or the checkboxes to the very left of the accounts table, enter the tag you want to add the account to, and press <kbd>Add to tag</kbd>. Tags are ordered by cosine distance from the centroid; this means that tags lower on the table are more dissimilar to other members of the tag. 
> [!WARNING]
> Tag additions, removals, and creations are computationally **expensive**.
### Log
All actions are [logged](https://gonefishing.toolforge.org/log).