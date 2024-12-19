# Welcome to the Mojolicious wiki!

These pages contain documentation from users, for users. Become part of the project and contribute new documentation wherever you can.
Don't forget to check out the [official tutorial and guides](https://docs.mojolicious.org/) if you haven't already - they may answer most of your questions!

## Starting point
The best point to start on working with Mojolicious is by reading the official [Mojolicious::Lite tutorial](https://docs.mojolicious.org/Mojolicious/Guides/Tutorial#TUTORIAL). If you are new to Perl, see the introduction of the official [Mojolicious documentation](https://docs.mojolicious.org/Mojolicious/Guides#LEARNING_PERL).

### Screencasts
You should also take a look at the wonderful [[Mojocasts|https://vimeo.com/tempire/videos]], which, while dated, still contain a lot of valuable information. Just watch out for a few things that have changed since the screencasts have been produced.

* `$self->render_text(...)` has become `$self->render(text => ...)`
* the relaxed placeholder `/(.foo)` is now `/#foo`
* the image `http://mojolicio.us/mojolicious-black.png` has been replaced by `https://docs.mojolicious.org/mojo/logo-white.png`
* Twitter changed their API
* `$ua->post_form(...)` has been replaced with the form generator `$ua->post(... => form => ...)`
* `app->secret(...)` has been replaced with `app->secrets([...])`

## Development
### Installation
* [[Installation of Mojolicious|Installation]]
* [[Installation of newer versions of Perl|The way to install newer version perl]]
* [[Installation of CPAN modules by cpanm and cpanfile]]
* [[Installation of HTTPS support|Using https]]
* [[Installation of FastCGI support|Deploying on Lighttpd with FastCGI]]
* [[Quick Start guide for Mojolicious|Quick Start]] 

### Plugins
* [[Plugins on CPAN]]

### Routes
* Read the official [[Routing Guide|https://docs.mojolicious.org/Mojolicious/Guides/Routing]]!
* [[Routes for non lite apps]]

### Controllers
* [[Request data]] - accessing POST and GET parameters

### Templates
* Read the official [[Rendering Guide|https://docs.mojolicious.org/Mojolicious/Guides/Rendering]]!
* [[Working with the templating system]]
* [[Recipes for templates]]
* [[Working with helpers]]
* [[Form Data Validation|Validator-Custom]]

### Databases
Mojolicious is database agnostic. You are free to choose the way you want to store your data.
* [[Database support]]
* [[SQLite]]
* [[MySQL]], even [[non-blocking|Non-blocking MySQL]]
* [[ORMs|O/R Mapper]] for Mojolicious, for example [[ORLite|Using-ORLite-as-model]]
* [[CouchDB and Mojo::UserAgent|Using-CouchDB-and-Mojo-UserAgent]]
* [[MongoDB|Using MongoDB]]
* Using [[Redis|Using Redis]] as a key/value store, both blocking and non-blocking.

### Performance
Mojolicious has a built-in non-blocking I/O web server, supporting multiple event loops.  If it appears that your app isn't performing well, it's probably because it's blocking somewhere, and this doesn't scale well -- or at all.  For example, a single process daemon that blocks doesn't scale past supporting a single connection and a multi-process preforking server that blocks doesn't scale past _n_ connections.  But make your app not block, and a single process daemon will scale to thousands... imagine what a multi-process preforking server will scale to.  [[Are you ready to redesign your app to be scalable|https://github.com/mojolicious/mojo/wiki#designing-a-scalable-web-app]]?

### Designing a scalable web app
* [[Why? Why? Why??|https://web.archive.org/web/20171203222339/https://tempi.re/a-mojolicious-non-blocking-web-service-why-]]
* Check the [[FAQ|https://github.com/mojolicious/mojo/blob/c3ae16e86dda0e70150da853db28322ecc704d77/lib/Mojolicious/Guides/FAQ.pod?plain=1#L72]], [[FAQ|https://github.com/mojolicious/mojo/blob/c3ae16e86dda0e70150da853db28322ecc704d77/lib/Mojolicious/Guides/FAQ.pod?plain=1#L91]], [[FAQ|https://github.com/mojolicious/mojo/blob/c3ae16e86dda0e70150da853db28322ecc704d77/lib/Mojolicious/Guides/FAQ.pod?plain=1#L100]]
  * These questions were moved to the [Cookbook Concepts](https://docs.mojolicious.org/Mojolicious/Guides/Cookbook#CONCEPTS) in 7.26 ([2e62848](https://github.com/mojolicious/mojo/commit/2e628484f0705618c726999e54db8a385eb1111d))
* A [[note about performance vs scalability]]
* Get your non-block-fu with a primer in [[Blocking/Non-blocking 101|Blocking vs non blocking 101]]
* Consider how to [[make your app not block]]
* See some real-world evidence by [[benchmarking]]


### Miscellaneous
* How to work with [[UTF-8|UTF-8 Manipulation]]
* How to change the [[Character set|Character Set Support]] in Mojolicious
* How to use [[logrotation|logrotate]] with Mojolicious
* How to [[port CGI applications|Porting CGI-Application]] to Mojolicious
* How to [[use Mojolicious on Perl 5.8]]
* How to [[upgrade|Upgrading]] Mojolicious
* How to [[tidy|Perltidy]] your contributions to Mojolicious

### IDE/Editor support
There is documented support for Mojolicious for [[VSCode|https://github.com/mojolicious/vscode-mojo]], [[Atom|https://atom.io/packages/language-mojolicious]], [[TextMate|http://github.com/kraih/mojo-tmbundle]], [[Vim|http://www.vim.org/scripts/script.php?script_id=3168]], [[Sublime Text 2|https://github.com/SublimeText/Mojolicious]], [[jEdit|https://github.com/kberov/scratches/tree/master/tools/jedit/modes]], [[Padre|http://search.cpan.org/perldoc?Padre::Plugin::Mojolicious]] (The Perl IDE), [[Emacs Web Mode|http://web-mode.org/]], [[Camelcade|https://plugins.jetbrains.com/plugin/7796]] (IntelliJ IDEA plugin) and [[Perl::Tidy|Perltidy]].
And [[here is a tiny project|https://github.com/kberov/ctags]] for extending Exuberant Ctags support for Mojolicious.

## Deployment
* Read the official [[Cookbook|https://docs.mojolicious.org/Mojolicious/Guides/Cookbook#DEPLOYMENT]] on deployment!
* [[Tuning servers for high concurrency workloads]]

### Server environments
* Deploying on [[Apache|Apache deployment]]
* Deploying on [[Lighttpd|Deploying-on-Lighttpd-with-FastCGI]] with FastCGI
* Using the [[Hypnotoad Prefork Web Server]]

### Auto-start at system boot up
* [[With systemd|https://docs.mojolicious.org/Mojolicious/Guides/Cookbook#Built-in-web-server]] (in the Mojolicious Cookbook)
* Using [[upstart|Upstart]] (standard on Ubuntu prior to version 15.04)

### Cloud-based Services
* Mojolicious on [[Heroku|http://heroku.com]] (free service) in one easy step - [[mojo deploy heroku|http://tempire.github.com/mojolicious-command-deploy-heroku/]]
* Mojolicious on [[Dreamhost|Dreamhost]] using FastCGI
* Mojolicious on [[Uberspace|Uberspace]] using Hypnotoad
* Mojolicious on [[DigitalOcean|DigitalOcean]]
* Mojolicious on [[dotCloud (404 atm)|http://thorsen.pm/perl/2012/09/15/mojo-dotcloud-deploy.html]]

### Distribution
* [[Portable Web Application]]
* [[App Installation using Module::Build|App Installation using Module Build]]

## Example-Applications
* [[Example applications]]

## Users
* [[Projects and Companies using Mojolicious]]
* [[User quotes]]

## Support and Contribution

### Support
* Official [[Homepage|https://mojolicious.org/]]
* Official [[Mailing-List|http://groups.google.com/group/mojolicious?pli=1]]
* IRC-Channel [#mojo on irc.freenode.net](irc://irc.freenode.net/#mojo)
* [[Twitter|http://twitter.com/kraih]] account of the main developer
* [[CPAN|http://search.cpan.org/dist/Mojo/]]

### Documentation translation
* [Japanese](https://github.com/yuki-kimoto/mojolicious-guides-japanese/wiki)
* [Chinese](http://mojo.php-oa.com/)

### Contribution
If you are interested in helping out with the Mojolicious project, please take some time to review the [[contribution guidelines|https://docs.mojolicious.org/Mojolicious/Guides/Contributing]]. You can submit bug reports, patches, and feature requests through the project's [[GitHub repository|Fork on github]]. If you are planning to contribute a new feature, it's a good idea to discuss it in the [IRC channel](irc://irc.freenode.net/#mojo) before you start coding!

### Donations

Donations are no longer taken, but you are welcome to [support](http://mojolicious.org/perldoc/Mojolicious/Guides/Contributing#DONATIONS) the ongoing development of Mojolicious with your [[contributions|https://docs.mojolicious.org/Mojolicious/Guides/Contributing]].

### Swag

We have different [T-Shirts and other merchandise](https://shop.spreadshirt.com/kraih/) for you to choose from.