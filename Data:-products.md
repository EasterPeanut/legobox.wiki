A product has the following properties:
- `name`
- `link` The link to the product page.
- `summary` Will be shown on product tiles or product list items.
- `content` Will be shown on the product page.
- `image`
  - `src`
  - `alt`

JSON structure:
```json
{
  "products": [
    {
      "name": "Bricks",
      "link": "/products/bricks",
      "summary": "Bricks in all kinds of sizes and colors. From 1x1 to 2x8. From red to medium lilac.",
      "content": "The most common and most known Lego piece in history: the brick. Simple yet effective.",
      "image": {
        "src": "/images/example1.jpg",
        "alt": "A turtle made out of Lego"
      }
    }
  ]
}
```