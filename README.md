# willow

```text

  ██╗    ██╗██╗██╗      ██╗      ██████╗ ██╗    ██╗
  ██║    ██║██║██║      ██║     ██╔═══██╗██║    ██║
  ██║ █╗ ██║██║██║      ██║     ██║   ██║██║ █╗ ██║
  ██║███╗██║██║██║      ██║     ██║   ██║██║███╗██║
  ╚███╔███╔╝██║███████╗ ███████╗╚██████╔╝╚███╔███╔╝
   ╚══╝╚══╝ ╚═╝╚══════╝ ╚══════╝ ╚═════╝  ╚══╝╚══╝

  decision tree learning in JavaScript
  ──────────────────────────────────────

  training data ──fit()──► tree ──predict()──► label

```

Lightweight decision tree classifier in JavaScript. Supports continuous and discrete features with model export to portable JSON for persistence across sessions.

## Usage

```js
const tree = new DecisionTree();
tree.fit(trainingData, labels);

const label = tree.predict(sample);

// Persist
const json = tree.toJSON();
const restored = DecisionTree.fromJSON(json);
```

## Model format

Models export as a nested rule JSON spec:

```json
{
  "feature": "x",
  "value": 25,
  "op": "==",
  "children": {
    "true":  { "feature": "y", "value": 10, "op": "<", "children": { ... } },
    "false": { "label": "class_a" }
  }
}
```

## Examples

See `examples/` for worked datasets: golf (discrete, C4.5) and sunburn classification.

## Requirements

Node.js or browser — no dependencies.
