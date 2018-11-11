The button brick has the following options:
- `:to` (required)
- `:text` (required)
- `:button_class` (optional)
  - Defaults to `button default` if not passed. 
  - Possible button classes are: `primary`, `secondary`, `white`, `ghost`, `large`

Usage example:
```ruby
<%= partial("bricks/button/button", :locals => { :to => button_link,
                                                 :text => button_text,
                                                 :button_class => "primary ghost large" }) %>
```
