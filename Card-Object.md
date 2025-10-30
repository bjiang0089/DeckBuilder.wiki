Card information will be pulled from the [Scryfall API](https://scryfall.com/docs/api).

Cards are the smallest unit in a deck. Most cards follow the same template:
* Card Name
* Card Type
* Rules Text

Most non-land cards will also have a casting cost. Creature cards or cards that become creatures, like Vehicles, will also have a stat line (power/toughness).

Split-Cards and Dual Face cards will have two sets of characteristics.

For metadata, each card will have a unique identifier in the Scryfall database. 


***
\- card_name : String

\- card_type : String[]

\- subtypes : String[]

\- rules_text : String

\- pt : int[]