The featured grid brick has the following option:
- `:title` (required)

`data.featured` ([data.featured](https://github.com/EasterPeanut/legobox/wiki/Data:-featured)) are required to be available on the page 

Usage example:
```ruby
<%= partial("bricks/featured/grid/grid", locals: { title: "The benefits of going static" }) %>
```

The featured tile brick has the following option:
- `:featured` (required) ([data.featured](https://github.com/EasterPeanut/legobox/wiki/Data:-featured))

Usage example:
```ruby
<% data.featured.each do |featured| %>
  <%= partial("bricks/featured/grid/tile/tile", locals: { featured: featured }) %>
<% end %>
```