# Innovation Ranker

A vector function that ranks startup ideas by their innovation depth and defensibility.

## Input Schema

The input is an object with an `items` field containing an array of startup idea items to rank.

Each item is one of:
- A **string** (plain text pitch or description)
- A **multimodal part** (an image, audio clip, or video)
- An **array** of strings and/or multimodal parts (a composite item)

```json
{
  "items": [
    "An AI-powered personal stylist...",
    "Yet another to-do list app..."
  ]
}
```

## Output

A vector of scores (one per item) that sum to ~1, representing the relative innovation strength of each idea.

## Evaluation Criteria

Evaluate each idea on two dimensions:

### 1. Core Innovation
- Is there a fundamental insight, technology, or approach that distinguishes this idea?
- Is the innovation technical, business-model-based, or experiential?
- Does it represent genuine novelty or superficial differentiation?
- Is this reimagining a category or just adding a "twist"?

### 2. Defensibility
- Can the innovation be protected through network effects, proprietary tech, or regulatory moats?
- Are there sustainable first-mover advantages?
- Would success be rapidly commoditized?
- Is there a flywheel or compounding advantage?

Rank ideas from most innovative and defensible to least. Favor deep innovation over surface polish or buzzword additions.