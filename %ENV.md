ALL GLORY TO GLORIA!!!

## List of the environment
! ! ! list is incomplete ! ! ! Will be ready as far as possible, dont worry, happy new year!!!

### [Mojo](http://mojolicio.us/perldoc/Mojo)
* [**MOJO_HOME**](http://mojolicio.us/perldoc/Mojo/Home#detect) - Home dir for your work.


### [Mojolicious](http://mojolicio.us/perldoc/Mojolicious)
* [**MOJO_MODE**](http://mojolicio.us/perldoc/Mojolicious#mode) - The operating mode for your application.
* [**MOJO_LOG_LEVEL**](http://mojolicio.us/perldoc/Mojo/Log#level) - Active log level.


***
### TODO (Will be removed on ready)
`$ for f in $(`
`find $(`
`perl -MMojo -e 'print map {$INC{$_} =~ s/Mojo.pm//; $INC{$_};} grep {/Mojo.pm/} keys %INC;'`
`) -name '*.pm' -path '*ojo*'`
`); `
`do `
`echo $f; `
`cat -n  $f | grep "MOJO_" ; `
`done`
