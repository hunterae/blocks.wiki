table_for is a useful way of building tables while minimizing the amount of code that needs to be written. table_for is best demonstrated with an example that covers all of its features:

    <%= table_for @assignments, 
                 :scope => :admin, 
                 :table_html => {:id => "assignment-table"},
                 :header_html => {:style => "color:red"},
                 :row_html => {:class => lambda { |parameters| cycle('odd', 'even')}},
                 :column_html => {:style => "color:green"} do |table| %>

      <%= table.header :status do %>
        <%= search_order_link_to(search_admin_assignments_path, :status) %>
      <% end %>

      <%= table.column :edit, :column_html => {:style => "color:blue"}, :header_html => {:style => "color:orange"} %>
      <%= table.column :status %>
      <%= table.column :editor do |assignment, options| %>
        <%= assignment.user.username %>
      <% end %>
      <%= table.column :label => "# Tasks" do |assignment| %>
        <%= assignment.tasks.length %>
      <% end %>
    <% end %>

In this example, we are creating a table using the elements in the @assignments array. We have specified a number of global parameters to table_for, such as :scope, :table_html, :header_html, :row_html (notice that :class utilizes a Proc), and :column_html. These parameters will be passed to every block that makes up the table_for component, and will be utilized when rendering the table, links, "tr's", "th's", and "td's". In our example, we are specifying that links should be within the :admin namespace (or scope), the table should have an id of "assignment-table", each "th" element should be rendered with red font, each "tr" should alternate it's class between "even" and "odd" and each "td" element should be rendered with blue font.

Inside the table_for component, we override one of the column headers, and specify that the table will consist of four columns.

The first column, "edit" is a block that is provided internally by table_for that will create a column labeled "Edit" with an edit link that is generated using each record in the @assignments array that is looped over. Since a scope of :admin is passed into this block, the edit link will be within the admin scope, i.e. /admin/assignments/:id/edit. (Note: the :edit block will assume that assignments is using restful routes in generating its URL). Additionally, we are overriding the default "th" and "td" font color for just this column to orange and blue, respectively. 

The second column has overridden the default column implementation with its own rendering of the content within the "th" element. Here it will utilize a sample method called "search_order_link_to" to generate the "th" content. The data that will be rendered within the "td" element will be the result of sending :status as a message (record.send(:status)) to each record in the @assignments array that is looped over. 

The third column has provided its own implementation for the content rendered within the "td" block. It takes a block as a parameter, and that block receives two parameters: assignment (the current record in the @assignments array being iterated over) and options (optional parameter which has all of the parameters passed into this particular block). Inside the block, we can utilize the assignment domain objects and invoke any of its methods: assignment.user.username. The title for this column will be calculated by taking the name of the block :editor and titlizing it: "Editor".

The fourth column does not provide a block name, and will be treated as an anonymous block definition. It does provide a :label, which will be used as the title of the column. This label will take priority over the block name when generating the title of the column so both may be specified. It then defines a block that takes a single parameter "assignment", choosing to ignore the second optional parameter "options". 

So what will the final result be? Here's a sample output:

    <table id="assignment-table"> 
      <thead>
        <tr>
          <th style="color:orange">Edit</th>    
          <th style="color:red">
            <a href="/admin/assignments/search?page=&amp;sort_mode=desc&amp;search=&amp;order=status">Status</a>
          </th>    
          <th style="color:red">Editor</th>    
          <th style="color:red">
            # Tasks
          </th>
        </tr>
      </thead>
      <tbody>
        <tr class="odd">
          <td style="color:blue">
            <a href="/admin/assignments/1/edit">Edit</a>
          </td>    
          <td style="color:green">Completed</td>    
          <td style="color:green">laure</td>    
          <td style="color:green">0</td>
        </tr>
        <tr class="even">
          <td style="color:blue">
            <a href="/admin/assignments/13/edit">Edit</a>
          </td>    
          <td style="color:green">
            Completed
          </td>    
          <td style="color:green">
            laure
          </td>    
          <td style="color:green">0</td>
        </tr>
      </tbody>
    </table>
