The product list brick has the following option:
- `:title` (required)

`data.products` ([data.products](https://github.com/EasterPeanut/legobox/wiki/Data:-products)) are required to be available on the page 

Usage example:
```ruby
<%= partial("bricks/product/list/list", locals: { title: "Our products" }) %>
```

The product item brick has the following option:
- `:product` (required) ([data.products](https://github.com/EasterPeanut/legobox/wiki/Data:-products))

Usage example:
```ruby
<% data.products.each do |product| %>
  <%= partial("bricks/product/grid/item/item", locals: { product: product }) %>
<% end %>
```