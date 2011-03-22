Global blocks should be used when you have code that needs to be repeated amongst multiple controllers, or is utilized directly in the layout files.

Writing a controller-level partial is extremely easy to do. It works just like any partial. The major difference is that any parameters that you pass in to a "controller-level block" will become local variables in the partial.

For example, if we have have the following code in a file "views/stories/show.html.erb":

```
<%= blocks.use :story_details, :story => @story, :greeting => "Some Random Greeting" %>
```

and we decided to create a controller-level block in the file "views/stories/_story_details.html.erb":

```
<h2>Story <%= story.title %></h2>
<h3><%= greeting %></h3>
```

Now when we render the show page for a particular story, we'll see:

```
<h2>Story WHATEVER_OUR_STORY_TITLE_IS</h2>
<h3>Some Random Greeting</h3>
```

What makes this useful, is that now, when we define a different view, we can reuse our controller-level block. For example, we may define our file "views/stories/index.html.erb":

```
<%= blocks.use :story_details, :story => @story, :greeting => "A different greeting" %>
```

Now when we render the show page for a particular story, we'll see:

```
<h2>Story WHATEVER_OUR_STORY_TITLE_IS</h2>
<h3>A different greeting</h3>
```

This, in itself, isn't any more powerful to running "<%= render :partial => "stories/story_detail", :locals => {:story => @story, :greeting => "Some greeting!"} %>". The real power comes in the fact that global-level blocks, controller-level blocks, and inline-blocks are all used the same way, using "blocks.use". What this means is "blocks.use" has three different sources that may provide the block definition it's looking for. That is what makes it powerful. 