The button brick has the following options:
- `:to` (required)
- `:text` (required)
- `:variant` (optional)
  - Defaults to `button default` if not passed and translates to the button's class.
  - Possible button variants are: `primary`, `secondary`, `white`, `ghost`, `large`

Usage example:
```ruby
<%= partial("bricks/button/button", :locals => { :to => button_link,
                                                 :text => button_text,
                                                 :variant => "primary ghost large" }) %>
```
