Game logic is basically a big state machine, where different states give you different choices. All this is made with different story nodes, each with their own options.

# How it is done:
## Story API
It fetches information from the story.json file where all the story nodes are, checks if it exists, then sends it to the front-end
## Inventory Logic
Done through react in the front end, it checks to see if the current node has the "item" attribute then adds said item to the inventory and (for the moment) saves it locally