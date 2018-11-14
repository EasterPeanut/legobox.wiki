The button brick has the following options:
- `:to` (required)
- `:text` (required)
- `:icon_left` and `icon_right` (optional)
  - Should be a path to an SVG file
- `:variant` (optional)
  - Defaults to `button default` if not passed and translates to the button's class.
  - Possible button variants are: `primary`, `secondary`, `tertiary`, `white`, `ghost`, `large`, `rounded`

Usage example:
```ruby
<%= partial("bricks/button/button", locals: { to: button_link,
                                              icon_left: "images/icons/_phone.svg",
                                              text: button_text,
                                              variant: "primary ghost large" }) %>
```
