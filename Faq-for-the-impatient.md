# FAQ for the impatient

## How do I get the physical path of the public directory?
Assuming `$self` is an instance of [Mojolicious::Controller](http://mojolicio.us/perldoc/Mojolicious/Controller) (which is what your action instances are), here is how:

`$self->app->static->root` 

## How do I specify the port for the Mojolicious daemon?
`perl startapp.pl daemon --listen=http://*:$port`

## How do you get the parts of the route which matched a wildcard?

Look [here](http://mojolicio.us/perldoc/Mojolicious/Guides/Routing)

## Getting an action to trigger for similar routes

I have a wildcard route like this: `"/bo/(*folder)" => sub { ... }` and it seems to only trigger for /bo/morestuff instead of just /bo  . How can I have it trigger forboth?

The best way is to two or 3 routes and point them all to one sub. Or you could get complicated with waypoints or regular expressions:

<@moritz> metaperl: either do a separate route for '/bo', or supply a regex for(*folder) that looks like qr{(?:/.*)?}
<@moritz> ... of course with that regex you'd have to have '/bo(*folder)' as theroute (with the / in the route)




