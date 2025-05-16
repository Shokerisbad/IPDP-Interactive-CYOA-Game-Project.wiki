# Using Design Patterns
To help with coding in a team, we've decided to use some design patterns where needed, to make sure that if we needed to implement more services, it'd be easy to do so.
## Factory Pattern
Since we're likely to have different types of nodes that do different things, rather than hardcoding it for every each one it's easier to make a factory for the types of nodes we need and makes it easier to add more later on.


### Example code
```
class StoryNode {
    id: string;
    text: string;
    choices: { text: string; next: string }[];

    constructor(id: string, text: string, choices: { text: string; next: string }[]) {
        this.id = id;
        this.text = text;
        this.choices = choices;
    }
}

class ItemNode extends StoryNode {
    item: string;

    constructor(id: string, text: string, choices: { text: string; next: string }[], item: string) {
        super(id, text, choices);
        this.item = item;
    }
}



class StoryFactory {
    static createBasicNode(id: string, text: string, choices: { text: string; next: string }[]) {
        return new StoryNode(id, text, choices);
    }

    static createItemNode(id: string, text: string, choices: { text: string; next: string }[], item: string) {
        return new ItemNode(id, text, choices, item);
    }
}
export { StoryNode, ItemNode, ShopNode, StoryFactory };
```

## State Pattern

## Module Pattern

## Observer Pattern (conceptually)



