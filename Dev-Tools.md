## Node editor
To make our lives easier, we've decided to create a node editor page to make adding new story nodes way easier.
It's modular so we can always modify it quite fast if we need to add more types of story nodes, and makes adding to the existing story much easier.
It uses the factory for story nodes created as to make sure we always have all types of nodes available

We use the useState hook from react to make state variables, making it easier to change and set the values.
Example of useState:

``` 
export default function Editor() {
    const [nodes, setNodes] = useState<StoryNode[]>([]);
    const [newNode, setNewNode] = useState({
        id: "",
        text: "",
        type: "default",
        choices: [] as { text: string; next: string; }[],
        item: "",
        itemsForSale: [] as string[],
    });
    const [newChoice, setNewChoice] = useState({ text: "", next: "" }); ```

Example of usage of the set Functions:

``` 
const addChoice = () => {
        if (newChoice.text && newChoice.next) {
           
            setNewNode((prev) => ({
                ...prev,
                choices: [...prev.choices, newChoice],
            }));

        }
    };  
```

Example of why it makes it much easier to add nodes to a node array so we can technically write a lot of story and choices in one go:

``` 
const addNode = () => {
        if (!newNode.id || !newNode.text) return;

        let node: StoryNode;
        if (newNode.type === "item") {
            node = StoryFactory.createItemNode(newNode.id, newNode.text, newNode.choices, newNode.item);
        } else if (newNode.type === "shop") {
            node = StoryFactory.createShopNode(newNode.id, newNode.text, newNode.choices, newNode.itemsForSale);
        } else {
            node = StoryFactory.createBasicNode(newNode.id, newNode.text, newNode.choices);
        }

        setNodes([...nodes, node]);
        setNewNode({ id: "", text: "", type: "default", choices: [], item: "", itemsForSale: [] }); // Reset form
    }; 
```

## saveNodes API
Of course we also have to be able to save our newly created nodes to the JSON, and this is why the need arose to create a different API to handle this nicely and cleanly.

Code:

```
export default function handler(req:NextApiRequest, res:NextApiResponse) {
    if (req.method === 'POST') {
        try {
            // Read existing story data
            let storyData = {};
            if (fs.existsSync(filePath)) {
                const fileContent = fs.readFileSync(filePath, 'utf8');
                storyData = JSON.parse(fileContent);
            }
            //Because the req body is an array, we have to parse each node in it
           req.body.forEach(node => {
               storyData[node.id] = {
                   ...node,
                   choices: node.choices
               };
           })

            // Write back to file
            fs.writeFileSync(filePath, JSON.stringify(storyData, null, 2)); ```
