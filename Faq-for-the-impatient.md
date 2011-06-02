# FAQ for the impatient

## How do I get the physical path of the public directory?
Assuming `$self` is an instance of [Mojolicious::Controller](http://mojolicio.us/perldoc/Mojolicious/Controller) (which is what your action instances are), here is how:

`$self->app->static->root` 

## How do I specify the port for the Mojolicious daemon?
`perl startapp.pl daemon --listen=http://*:$port`

