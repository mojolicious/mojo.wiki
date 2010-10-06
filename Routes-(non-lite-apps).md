TO DO: format

**Getting started with the built-in example**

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

