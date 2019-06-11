The product grid brick has the following option:
- `:title` (required)

`data.products` ([data.products](https://github.com/EasterPeanut/legobox/wiki/Data:-products)) are required to be available on the page 

Usage example:
```ruby
<%= partial("bricks/product/grid/grid", locals: { title: "Our products" }) %>
```

The product tile brick has the following option:
- `:product` (required) ([data.products](https://github.com/EasterPeanut/legobox/wiki/Data:-products))

Usage example:
```ruby
<% data.products.each do |product| %>
  <%= partial("bricks/product/grid/tile/tile", locals: { product: product }) %>
<% end %>
```