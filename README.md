# Innovation Ranker

A vector function that ranks startup ideas by their innovation depth and defensibility.

## Overview

The Innovation Ranker evaluates startup ideas across two key dimensions:

1. **Core Innovation**: Fundamental insight, innovation type depth, genuine novelty vs superficial differentiation, category reimagination, and buzzword independence
2. **Defensibility**: Network effects, proprietary technology moats, flywheel dynamics, commoditization risk, and first-mover advantages

## Input

An object with an `items` array containing startup ideas to rank:

```json
{
  "items": [
    "A neural interface with proprietary biocompatible electrodes...",
    "Yet another to-do list app with a nice color scheme...",
    {"type": "image_url", "image_url": {"url": "https://example.com/mockup.jpg"}},
    ["Multi-part pitch with text and media", {"type": "video_url", "video_url": {"url": "..."}}]
  ]
}
```

Each item can be:
- A **string** (plain text pitch or description)
- A **multimodal part** (image, audio, or video)
- An **array** combining text and multimodal parts

## Output

A vector of scores (one per item) that sum to approximately 1, representing the relative innovation strength of each idea. Higher scores indicate stronger innovation and defensibility.

## Evaluation Criteria

### Core Innovation (6 dimensions)
- **Fundamental Insight**: Does the idea identify a non-obvious truth that reframes the problem?
- **Innovation Depth**: Is there genuine technical, business model, experiential, or process innovation?
- **Genuine Novelty**: Does this introduce something new, or is it superficial differentiation ("X for Y")?
- **Category Reimagination**: Does it reimagine the category or just participate with a twist?
- **Buzzword Independence**: Does innovation remain if you remove AI/blockchain/Web3 buzzwords?
- **Holistic Innovation**: Overall, is this deep innovation or innovation theater?

### Defensibility (6 dimensions)
- **Network Effects**: Are there genuine, structural network effects?
- **Technology Moat**: Is there proprietary technology that's hard to replicate?
- **Flywheel Dynamics**: Do advantages compound over time?
- **Commoditization Risk**: Would success quickly invite replication?
- **First-Mover Advantage**: Would early entry create structural advantages?
- **Holistic Defensibility**: Overall, can this innovation be protected?

## Philosophy

The Innovation Ranker favors depth over polish. A rough idea with genuine insight ranks higher than a polished pitch with superficial differentiation. It is skeptical of buzzwords and "X for Y" formulations, looking instead for fundamental insights and structural defensibility.

Innovation without defensibility educates the market for competitors. True innovation is rare, and ideas that genuinely possess both deep innovation and strong defensibility are exceptional.
