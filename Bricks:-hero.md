The hero brick has the following options:
- `:image` (required)
- `:image_alt` (required)
- `:variant` (required)
  - Translates to the hero's class.
  - Possible hero variants are: `narrow`, `wide`, `full`
- `:color_overlay` (optional)
  - Possible overlay colors are: `primary`, `secondary`, `tertiary`, `white`, `black`
- `:title_tag` (optional)
  - Defaults to `:h1` if not passed.
- `:title` (optional)
- `:text` (optional)
- `:button_link` (optional)
- `:button_text` (only required if `:button_link`)

Usage example:
```ruby
<%= partial("bricks/hero/hero", :locals => { :image => "/images/example1.jpg",
                                             :image_alt => "Example1",
                                             :variant => "full",
                                             :color_overlay => "black",
                                             :title => current_page.data.title,
                                             :title_tag => :h2,
                                             :text => current_page.data.description,
                                             :button_link => "/images/example1.jpg",
                                             :button_text => "Contact us" }) %>
```