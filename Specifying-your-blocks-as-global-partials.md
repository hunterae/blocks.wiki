Global blocks should be used when you have code that needs to be repeated amongst multiple controllers, or is utilized directly in the layout files.

Global blocks can be overridden using controller-level blocks and inline-blocks. (See [[Render Order]] for details).

Writing a global block is extremely easy to do. It works just like any partial. The major difference is that any parameters that you pass in to a global block will become local variables in the partial.

For example, if we have have the following code in a file "views/assignments/show.html.erb":

```
<%= blocks.use :assignment_details, :assignment => @assignment, :greeting => "Some Random Greeting" %>
```

and we decided to create a global block in the file "views/blocks/_assignment_details.html.erb":

```
<h2>Assignment <%= assignment.title %></h2>
<h3><%= greeting %></h3>
```

Now when we render the show page for a particular assignment, we'll see:

```
<h2>Assignment WHATEVER_OUR_ASSIGNMENT_TITLE_IS</h2>
<h3>Some Random Greeting</h3>
```

What makes this useful, is that now, when we define a different view, we can reuse our global block. For example, we may define our file "views/assignments/index.html.erb":

```
<%= blocks.use :assignment_details, :assignment => @assignment, :greeting => "A different greeting" %>
```

Now when we render the show page for a particular assignment, we'll see:

```
<h2>Assignment WHATEVER_OUR_ASSIGNMENT_TITLE_IS</h2>
<h3>A different greeting</h3>
```

This, in itself, isn't any more powerful to running "<%= render :partial => "assignment/assignment_detail", :locals => {:assignment => @assignment, :greeting => "Some greeting!"} %>". The real power comes in the fact that global-level blocks, controller-level blocks, and inline-blocks are all used the same way, using "blocks.use". What this means is "blocks.use" has three different sources that may provide the block definition it's looking for. That is what makes it powerful. (See [[How Inline Blocks, Controller Level Blocks, and Global Blocks Work Together]] for details).