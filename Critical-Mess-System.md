# Content Management Solutions
This is an attempt to improve flexibility on a CMS. A final goal is the option to put anything in there, at the risk, that some people/servers may actually not have any app to read it.  
It turned out that, relating to searches, the whole thing will be a bit more complicated because it was too easy without search. And we really need that search.  
_Remember, that the search module will not even enable automatically. It's required to initiate them after adding at least 1 content. The cms module will not do this for you._  
Within this document, the term "search" relates to operations on sorted indexes as described in [`system.data.abc`](data/abc). 

## Contents and users
Having typeless contents within a cms is a big fault. As mentioned above, apps, that are able to use specific content types, may or may not be available. For this reason, servers should allow users to access contents directly, instead of using some server interface (Or just limit the users to contents it is aware of). One possible solution would be to expose parts of the system using [PyNet](pynet), but please be careful with this thing.

## Data, metadata and more data!
We can't get enough of it! This cms creates three stores: base, permit and data.  
The data store remained unused so far and it's not yet close to be something real. It's supposed to provide meaningful storage for really big data (this could also ease access to the pure content without meta). Should really get going on this, as it gives several advantages in means of efficiency.  
The permit store is all new in our tech 2 revision. It's adding the option to reuse a permission set (basically it's a permission requirements set). More about permissions later.  
The base store contains all the fun with searching stuff. It's a database table (yes, only one table) that holds things along with some meta.

### Meta!
Nah, meta. The cms does that partially in special ways. It will, for example, allow to create contents with multiple users. But besides of such basic meta (including creation time), there are dynamic fields that allow to be configured by the user. In particular, those are the base and revision columns in the database table. They are dictionaries that may contain basic data types. Within interfaces for this cms, a [new rule for meta](adn) has been designed, which makes use of them. The data column can do the same when it is a dictionary.  
When sorting along meta keys (creating a kind of nested tables), chained hash values may be used instead of the real keys to reduce their size. An index of those keys should be kept anyway.

## Database things
Some databases you may already know are using "indexes". We are not going to use it and neither need it. The database will provide us the row numbers of the things within, which will be our "unique index". It's a technical aspect, using this number, the system can just calculate the location of a given row within it's storage. This is in close relation to each other; It's not only giving us that index (which may not change - or else...) _and bricking our option to simply delete rows_, it also allows the system to use database logic, that does not even support deletion (or insertion). I know I made a real mess within the database modules, but this is going to allow funny things like de-multiplexing the rows.  
The deletion problem comes up with three potential solutions:  
- Add a column that marks deleted rows.   
- Really delete the contents, even though we can't remove the row itself.  
- Keep track of deleted rows to reuse them.  
- Never delete anything. Just set permission requirements appropriately.  

If we reuse deleted rows, it would be pointless to add a column just to mark them as deleted. We'd rather check whether the row is in our "track of deleted rows". I'm mostly preferring the never-delete option as it has simplicity and offers to be a recycle bin. Users should still be able to override their data, accepting to have empty contents within their recycle bin.

## Database layout
This is a critical aspect of this frame. Search actually even deals badly into which columns will be useful.  
We want an option to leave things (like commentary) everywhere, but we don't want to modify the related row (of the related content) each time to keep a ref to it. _The ref will most likely be the row number, more details above._ This is why we need that search. With it, we can "loosely" link things together by reversing this. Instead of adding the comment/thing to the related row, we add the related row to an extra database column of the comment/thing. This way, if we want to find everything, that relates to a given content, we are just going to search that extra column for our content's ref.  
Sorry, we're not done yet. But that's good, everything looks great so far. There's just a small problem that's easily solved: If we sort for the ref only, many items may represent "the same place" within the search order. The system can detect the first item, no problem. It's just not good enough for us. Because of how the underlying level works, _with the ref/address having a fixed size in bytes_, we can have it being sub-sorted!  
_Consider the number of possibilities when doing so. Giving aspects with less possibilities (like just yes and no) a lower "priority" in searching/sorting results most likely in a more effective query. However, you should still carefully manage the specific needs of your situation._

### Database sorting
Sorting the database has it's own problem. We need to flatten it, so we can reassign the things in our sorter back to the things in our database (if we have multiple users in creators for example). We can do this by modifying the abc module to a minimal extent. As we (probably) won't get lots of data in there, this module should hold it just perfectly.
So let's create a list of what's up:
- **full text search**
  - search among supported documents
  - search through meta
- **relational search**
  - search through creators, refs

In details, the search logic for refs is the easiest. In our B tree, the leaf nodes will just contain 2 links: target, source. The leaf nodes for creators are similar: creator, source.  
A bit more complicated are full text searches. Assuming that we can easily re-search single documents, we are not going to add the same document for each time it contains a duplicate word/key. This will also waste our information about where within the document a specific key was found. However, when storing to fixed-size fields, we can try to catch up free bytes by adding some detail. An easy attempt to do so appears to be adding counts to the keys, so if we search for a key, the store will return results with the most occurrences first.  
_The downside is the limitation in key length. In the creators tree, for example, if the users name was too long, we would need to cut it in favor of the source (it's what's being looked for). Just limit the users to something reasonable. The source shall be right-justified, unused bytes shall be zeroed, just as usual._  
In our full-text tree, leaf nodes will look like this: key (the cut-padded word)[, count], source.  
Making this even more complicated, the tree shall still contain an abstract information on where it was found. At least one bit, so we can distinguish between data matches and metadata matches in sorted order. Assuming that the number of results will mostly be small, a querying app can rapidly do further inspection on metadata matches to display them appropriately (as title matches for example).  
Meta tree leaf nodes are even worse. We want to look for meta fields of given types (keep the adn specs in mind). _If we'd like to search by values of those fields, we'll rather use the normal full-text-tree._ This tree will result in allowing us to accomplish queries like "find everything that is a sci-fi or fantasy movie with that guy". This query will automatically only dig for things, that have the required genre fields in their adn store _(while the sorted index, in which it's being looked for, contains many more)_. In fact, this query can also be accomplished by using the ref field/column correctly (making an entry for sci-fi and adding it as a ref to movies). This could be done for anything, so adding an "I'm this thing" field to those "indexing" entries (like sci-fi) can gently cause nested searches in the ref tree.  
However if we add up more detail to the movies meta, like a "fantasy-meter", the meta tree is our only option to search that.  

Note: **Invert the source** (which will be the row number in bytes) to get newer results before older ones. Because of technical manners, this matters. _If you omit that, the search results will be oldest first by default. It's a bit hard to explain how it matters. This is totally reverse able by the querying tool._