The logo brick has the following options:
- `:logo_image_path` (required)
- `:show_company_name` (optional)
  - Defaults to `false` if not passed and translates to the logo's company name div tag.

Usage example:
```ruby
<%= partial("bricks/logo/logo", locals: { logo_image_path: "legobox-logo.svg",                                       
                                          show_company_name: true }) %>
```