# Welcome to the Mojolicious wiki!

These pages contain documentation from users, for users. Become part of the project and contribute new documentation wherever you can.
And don't forget to also check out the [official tutorial and guides](http://mojolicio.us/perldoc) if you haven't already!

## Development
* [[Installation of Mojolicious|Installation]]
* [[Installation of newer versions of Perl|The way to install newer version perl]]
* [[Installation of HTTPS support|Using https]]
* [[Installation of FastCGI support|Installation of FastCGI]]

### Plugins
* [[Plugins on CPAN]]

### Routes
* [[Routes for non lite apps]]

### Controllers
* [[Request data]] - accessing POST and GET parameters

### Templates
* [[Working with the templating system]]
* [[Recipes for templates]]
* [[Working with helpers]]
* [[Form Data Validation|Validator::Custom]]

### Working with databases
Mojolicious is database agnostic. You are free to choose the way you want to store your data.
* [[Database support]]
* [[SQLite]]
* [[MySQL]], also [[non-blocking|Non-blocking MySQL]]
* [[ORMs|O/R Mapper]] for Mojolicious, for example [[ORLite|Using ORLite]]
* [[CouchDB and Mojo::UserAgent|Using-CouchDB-and-Mojo::UserAgent]]
* [[MongoDB|Using MongoDB]]
* Using [[Redis|Using Redis]] as a key/value store, both blocking and non-blocking.

### Miscellaneous
* How to work with [[UTF-8|UTF-8 Manipulation]]?
* How to change the [[Character set|Character Set Support]] in Mojolicious?
* How to use [[logrotation|logrotate]] with Mojolicious?

## Deployment
### Server environments
* Deploying on [[Apache|Apache deployment]]
* Deploying on [[Lighttpd|Deploying-on-Lighttpd-with-FastCGI]] with FastCGI
* Using the [[Hypnotoad Prefork Web Server]]

### Services
* Mojolicious on [[Dreamhost|Dreamhost]] using FastCGI
* Mojolicious on [[Uberspace|Uberspace]] using Hypnotoad

### Distribution
* [[Portable Web Application]]

## Examples
* [[Websocket chat|Writing websocket chat using Mojolicious Lite]]
* [[Example applications]]

### IDE/Editor support
* [[TextMate]]
* [[Vim]]
* [[Perl::Tidy|Perl-tidy]]
* [[jEdit]]
* [[Padre, The Perl IDE|Padre]]

### Porting legacy cgi
* [[Porting CGI-Application]]

## Documentation translation
* [Japanese](https://github.com/yuki-kimoto/mojolicious-guides-japanese/wiki)

## Users
* [[Projects and Companies using Mojolicious]]

## Support and Contribution

### Support
* Official [[Homepage|http://mojolicio.us/]]
* Official [[Mailing-List|http://groups.google.com/group/mojolicious?pli=1]]
* IRC-Channel [#mojo on irc.perl.org](irc://irc.perl.org/#mojo)
* [[Twitter|http://twitter.com/kraih]] account of the main developer
* [[CPAN|http://search.cpan.org/dist/Mojo/]]

### Contribution
You can [[fork Mojolicious on GitHub|Fork on github]] and contribute patches to the code.
Please follow the [[Coding Guidelines|http://mojolicio.us/perldoc/Mojolicious/Guides/CodingGuidelines]] in these cases! Bug reports and feature requests can be send as issues on GitHub.
If you have new awesome features in mind, it's a good idea to discuss them in the [IRC channel](irc://irc.perl.org/#mojo) before you start coding!