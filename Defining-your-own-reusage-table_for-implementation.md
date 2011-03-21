Sometimes it makes sense to create your own table implementation that utilizes table_for at it's core but helps you avoid repeating yourself for every table_for usage. The easiest way to do this would be to add a new method to application_helper.rb:

```application_helper.rb
  def standard_table(records, options = {}, &block)
    internal_options = options.clone
    internal_options[:block] = block
    internal_options[:records] = records    
    internal_options[:table_html] = {:class => "archive"}.merge(options[:table_html] ? options[:table_html] : {})
    
    options[:view] = self
    options[:template] = "blocks/standard_table"
    options[:internal_options] = internal_options
    options[:variable] = "table"
    
    Blocks::Builder.new(options).render
  end
```

Then you can create a file _standard_table.html.erb in your views/blocks directory (the default directory for block definitions partials):

```_standard_table.html.erb
<%= table.before :rows do %>
  <% if internal_options[:records].total_pages > 1 %>
    <tr>
      <td colspan="8" align="center">
        <%= will_paginate internal_options[:records] %>
      </td>
    </tr>
  <% end %>
<% end %>

<%= table.after :rows do %>
  <% if internal_options[:records].total_pages > 1 %>
    <tr>
      <td colspan="8" align="center">
        <%= will_paginate internal_options[:records] %>
      </td>
    </tr>
  <% end %>
<% end %>

<%= table_for internal_options[:records], internal_options, &internal_options[:block] %>
```

In this example, we are utilizing the before and after hooks, such that before and after all of the data rows are rendered, we output another row that consists of the pagination links for that table (assuming we are using the will_paginate gem). In addition, notice that the standard_table helper method we added to application_helper.rb provides a default value for the "table_html" parameter.

Now we can utilize this new helper method just as we would table_for:

```
  <%= standard_table @payment_methods do |table| %>
    <%= table.column :name_on_card do |payment_method| %>
      <%= "#{payment_method.first_name} #{payment_method.last_name}" %>
    <% end %>
  <% end %>
```