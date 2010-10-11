TO DO: format

## Getting started with the built-in example

When you create a mojolicious (non lite) app through

    mojolicious generate app hello

a hello.pm file is created in the /hello/lib folder.



The hello.pm file contains the following route

    $r->route('/:controller/:action/:id')->to('example#welcome', id => 1);

which acts as kind of a fallback default route.




You can now start the server

    perl hello/script/hello daemon --reload

    Server available at http://*:3000

and start playing around. The reload option makes sure that changes in your files are recognized by the server eliminating the need to restart.


Enter 

    http://localhost:3000/

in your browser and a "Welcome to the Mojolicious Web Framework!!" message should appear on your screen!

Calling this URL actually calls the welcome method of the example controller which is located at

    hello/lib/hello/Example.pm


Now lets change the URL a bit

    http://localhost:3000/test/me

and a website not found (404) error should appear.

In order to get some content beeing displayed, we have to create a "Test" controller that contains the "me" method.

So create a file 

    hello/lib/hello/Test.pm

which should look like this:

    package hello::Test;
    
    use strict;
    use warnings;
    
    use base 'Mojolicious::Controller';
    
    sub me {
        my $self = shift;

        $self->render_text('The me method from controller test is called!');
    }

Hit the reload button or enter

    http://localhost:3000/test/me

again and you shoud see the message "The me method from controller test is called!".



Let's look at the route again:

    $r->route('/:controller/:action/:id')->to('example#welcome', id => 1);

Using routes that way, when you add a new controller "Foo" with an action "bar" it will always be available as /foo/bar right away.



Also check out the "->to" part. "to" is just a set of default values.

So when you enter

    http://localhost:3000/example/

the default "welcome" method (as defined in to) will be called.

"example#welcome" is just a shortcut for 

    controller=>'example', action=>'welcome'

so one could also write
    $r->route('/:controller/:action/:id')->to(controller=>'example', action=>'welcome', id => 1);

Or enter

    http://localhost:3000/

and the default "welcome" method (as defined in to) of the default controller "example" (as also defined in to) will be called.



Now you can start to define more specific routes ahead of the existing route, e.g.
    
    $r->route('/test/you/')->to('example#welcome');
    $r->route('/:controller/:action/:id')->to('example#welcome', id => 1);

The request for

    http://localhost:3000/test/you

would always use the same controller (example) and action (welcome).


Finally lets look at the "id" part of the route:

    $r->route('/:controller/:action/:id')->to('example#welcome', id => 1);

Including an "id" in the URL has no effect on which controller or action is finally called. However, the "id" value is saved in the so called "stash".

To make things a bit more clear, we change the Test.pm controller a bit:

    sub me {
        my $self = shift;
    
        $self->render_text('The me method from controller test is called, the passed id is:'.$self->stash('id') );
    }

Now
    http://localhost:3000/test/me

should output

    "The me method from controller test is called, the passed id is:1"

As we haven't passed an id value, the default as defined in the "to" part of the route is used (value: 1).

    http://localhost:3000/test/me/2

results in

    "The me method from controller test is called, the passed id is:2"




## Routes and file extensions

Let's create an app that provides you with information on the worlds biggest cities.

First, create a route

    $r->route('/city/:name/')->to('city#info');

As explained in the previous example, routes for the "hello" sample app are defined in

    /hello/lib/hello.pm

Also delete the routes created in the previous example, to avoid any conflicts, as we start with a fresh new example!

Now add a controller that can handle the route (at /hello/lib/hello/City.pm):

    package hello::City;
    
    use strict;
    use warnings;
    
    use base 'Mojolicious::Controller';
    
    sub info {
        my $self = shift;
    
        my $city_info = $self->param('name');

        $self->render_text($city_info);
    }
    
    1;

Note: make sure that the second part of the package name starts with a capital letter:

    package hello::City
    not: package hello::city.

as the controller filename "City.pm" also starts with a capital letter.

Now enter

    http://localhost:3000/city/paris

and the word "paris" should appear on your screen!

The route

    $r->route('/city/:name/')->to('city#info');

dispatches all requests to the "city" controller and the "info" method as defined in the "to" part of the route.

In contrast to :controller and :action (used earlier directly in the route), :name is NOT a reserved word and as a result, has also no effect on which action or controller is called and also has no other side effects.

The :name placeholder in the route is saved in the so called stash, and can be used in the "info" method of the "city" controller:

    my $city_info = $self->param('name');

    $self->render_text($city_info);

In our example, the value contained in :name is just saved in $city_info and than printed via render_text.

Enter

    http://localhost:3000/city/newyork

and the string "newyork" is delivered to your browser!

Lets modify the request a bit, add .html (dot html) to the end of the URL.

Reload or enter

    http://localhost:3000/city/newyork.html

again.

Surprise, the request still works and "newyork" is printed on the screen again.

Mojolicious is able to detect file extensions like .html and .txt at the end of a route automatically. Even better, the file extension is also saved in the stash and can be accessed in the controller methods.

For testing purposes, we modify the "info" method in the "cities" controller 

        my $city_info = $self->param('name');
        my $format    = $self->param('format') || 'no special format';
        $self->render_text($city_info.' format:'.$format);

Now the name of the city and the format should be displayed on your screen: 

    http://localhost:3000/city/newyork.html

outputs: newyork format:html

    http://localhost:3000/city/newyork.txt

outputs: newyork format:txt

    http://localhost:3000/city/berlin

outputs: berlin format:no special format

Now we want to display information on each city. As we do not want to deal with real databases like MySQL at this point, we save all data in a Perl hash. Our controller should look like this now:

    package hello::City;
    
    use strict;
    use warnings;
    
    use base 'Mojolicious::Controller';

    my %cities = (
        new_york => 'New York is famous for its Statue of Liberty.',
        paris    => 'Paris is famous for its Eiffel Tower.'
    );
    
    sub info {
        my $self = shift;

        my $city_info = $cities{ $self->param('name') };

        if ( $city_info ){
            $self->render_text($city_info);
        }
        else {
            $self->render_text('City not found!');
        }
    }
    
    1;

A bit offtopic:

What are we doing here? We just use $self->param('name') (e.g. paris) as the hash key to get a corresponding hash value from the %cities hash. If the hash key exists and contains a true value, the hash value with information on the city is returned and rendered. It only works if the cities hash is defined as a "class hash". So after the "City" controller has been compiled and as long as the "City" controller exists in memory, the data is save :). All this won't work if you define the cities hash directly in one of the methods (e.g. the "info" method), as the hash would only be alive for the time the method is executed. In real live, you should use a database, of course, to save data permenantly!

Enter:

    http://localhost:3000/city/new_york.html

and "New York is famous for its Statue of Liberty." should appear on your screen!

As the render_text method is really "boring", we will set up templates first, before we learn more about routes.

We will modify our City controller file once again, now it looks like this:

    package hello::City;
    
    use strict;
    use warnings;
    
    use base 'Mojolicious::Controller';

    my %cities = (
        new_york => 'New York is famous for its Statue of Liberty.',
        paris    => 'Paris is famous for its Eiffel Tower.'
    );
    
    sub info {
        my $self = shift;

        my $city_info = $cities{ $self->param('name') };

        $self->stash( our_data => $city_info );

    }
    
    1;

Instead of using the render_text method, we now just put our $city_info into the stash (as a hash value, hash key is "our_data", hash value is $city_info). Do not try to load the URL right now! To get the whole thing working, we first have to create a template file.

So switch to the /hello/templates folder and create a new sub folder called "city" (the name of our controller).

Now create a template file called

    info.html.ep

Full path is /hello/templates/city/info.html.ep

"info" is the name of our action, "html" is the desired format, and "ep" is the templating language, in this case embedded perl (mojolious default templating language).

The template file should look like this:

    <%= $our_data %>
    (Called from our HTML template!)

Thats it! Now reload or enter 

    http://localhost:3000/city/new_york.html

You should see: "New York is famous for its Statue of Liberty. (Called from our HTML template!)"

Earlier, we have saved $cities_info to the stash, using "our_data" as the hash key. Now we can access this data from our templates via

    $our_data

We put this variable between <%=  %> tags to tell Mojolicious to print this perl var to the screen!

But Mojolicous is smart. Enter:

    http://localhost:3000/city/new_york.txt

now we add .txt instead of .html to the end!

Reloading the page results in a 404 error. This is because we have only created a template for the "html" format, but not for the "text" format!

Create a template for "txt" format, full path is

    /hello/templates/city/info.txt.ep

with similar content:

    <%= $our_data %>
    (Called from our TXT template!)

Enter

    http://localhost:3000/city/new_york.txt

again and the displayed message should like this:

    New York is famous for its Statue of Liberty.
    (Called from our TXT template!)

You can enter a URL with a specific file extension (like txt or html) and the format is automatically detected! Even more important, the template name is automatically detected as well, based on the names of the controller and the action and the format! If you add the html extension, an html template is deliverd (if it exitst), and if you add the txt extension, than the txt template is delivered, if it exists, and this also works with all kind of file extensions, like xml, jpeg and so on!

Mojolicious is smart: depending on what extension you request, it renders the correct template file!



## Routes request methods (via)

We will now not only display existing data, but create new data, of course with a tight focus on routes.

As we not only want to display information, but also create some, we create another route:

    $r->route('/city/create')->to('city#create_form');

This route has to appear before

    $r->route('/city/:name/')->to('city#info');

otherwise it would never match. The URL

    http://localhost:3000/city/create/

would (if done in wrong order) look for a city with the name "create", which is not what we want! So the order of routes is extremly important.

Now lets define a "create_form" method in our "City" Controller:

    sub create_form {
        my $self = shift;
    }

and a template file, full path is:

    /hello/templates/city/create_form.html.ep

Put

    Create a new city:

in this file.

Enter

    http://localhost:3000/city/create/

in your browser and "Create a new city:" should appear on your screen.

Actually, the create_form method does nothing! So the question is: does all this still works if we remove the "create_form" method completely from our "City" controller? Let's do that. Remove the "create_form" method!

Enter

    http://localhost:3000/city/create/

in your browser and an exception is thrown! Oh no.

So it doesn't work? It works. However, because of certain Perl limitations, the --reload option of our build-in server does not support this.

Second trial: restart the development server manually, that means stop the server via CRTL+C, than

    perl hello/script/hello daemon --reload

again.

Now

    http://localhost:3000/city/create/

and "Create a new city:" should appear on your screen again.

So basically, it's enough to define a route and a template, a controller method is only required if you want to change something!

Our goal is to display a form that allows us to enter the name of a new city as well as additional information on the city.

The data of the new city than should be send back to the same path, i.e.

    http://localhost:3000/city/create/

and saved to our database (in our case, actually to our hash, see chapter before)!

So how is it possible to use the same URL for just showing a form and for modifying data at the same time?

Answer: by implementing different behaviour based on the request method!

If you enter

    http://localhost:3000/city/create

a so called "get request" is processed. In this case, we just want to display a form. Get requests are useful if you do NOT want to change the state of your data (RESTful behaviour).

So let's modifiy the route:

    $r->route('/city/create')->via('get')->to('city#create_form');

The route will only match if http://localhost:3000/city/create is requested via GET, e.g. by just typing in your browser:

    http://localhost:3000/city/create

The route will not match, if http://localhost:3000/city/create is requested via POST (which will be the case when we submit a form)

Try it out, everything should still work.

Now let's change the "create_form" template a bit. We want to add two input fields and a submit button, and in order to do this, we use the Mojolicious tag helper. The create_form template should now look like this:

    Create a new city:
    <%= form_for '/city/create' => (method => 'post') => {%>
        Name: <%= input 'name' %>
        Info: <%= input 'info' %>
        <input type="submit" value="Submit!" />
    <%}%>

"form_for" creates a HTML form tag, submitted data is send to 'http://localhost:3000/city/create', and the information is send via "POST" method (method => 'post').

Enter http://localhost:3000/city/create and you should see two input fields and a submit button!

Press the submit button and you will see "(Called from our HTML template!)".

This is because so far we do not have a route that matches our post request correctly. Instead, the info method is looking for a city called "create", which is not intended.

So let's create a third route:

    $r->route('/city/create')->via('post')->to('city#create');

From now on, all post requests are dispatched to controller city and method create.

Now, we finally need a create method in the city controller, otherwise, we would have a route, but still get a 404 not found error:

    sub create {
        my $self = shift;

        my $new_city_name = $self->param('name');
        my $new_city_info = $self->param('info');

        $cities{$new_city_name} = $new_city_info;

        $self->redirect_to('/city/'.$self->param('name'));

    }

Enter

    http://localhost:3000/city/create

and

    in the name field: berlin

    in the info field: Berlin is famous for its Brandenburg Gate 

and press the Submit button!

In the create method, we use the submitted "name" (berlin) as the hash key, and the submitted info ("Berlin is famous for its Brandenburg Gate") as the hash value for the %cities hash. That way, new data is added.

You should then be redirected to

    http://localhost:3000/city/berlin

and "Berlin is famous for its Brandenburg Gate" should appear on your screen!

So, first of all, info on berlin has been saved to our %cities hash, and a request for

    http://localhost:3000/city/berlin

prints this info to our screen!

The value "berlin" has been saved into the cities hash successfully. However, it will only be there as long as your server is running. If you restart your server, the cities hash will be set to it's initial state (containing just paris and new_york)! Use a real database to save data permanently.


The via method allows to dispatch requests based on the request method. Get and Post are most common. Use get, if you just want to retrieve data, use Post if you want to modifiy data on the server (in your database).
