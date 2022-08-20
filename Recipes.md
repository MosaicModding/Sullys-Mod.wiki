Sully's Mod adds a new recipe type called **grindstone_polishing**, here you can find instructions on how to add your own recipe of this type

## Template
```
{
  "type": "sullysmod:grindstone_polishing",
  "experience": <xpAmount>,
  "ingredient": "namespace:your_ingredient",
  "result": "namespace:your_result",
  "resultCount": <resultCount>
}
```

## Elements

- **experience**: The amount of experience the player will aquire when polishing. **Doesn't** accept decimal numbers!
- **ingredient**: The ingredient that should be polished. Accepts Items & Blocks.
- **result**: The result the player receives for polishing the ingredient. Accepts Items & Blocks.
- **resultCount**: The amount of result items the player should recive when polishing. **Doesn't** accept decimal numbers!
