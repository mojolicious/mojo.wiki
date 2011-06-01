# How do I get the physical path of the public directory?
Assuming `$self` is an instance of Mojo::Controller (which is what your action instances are), here is how:

`$self->app->static->root` 
