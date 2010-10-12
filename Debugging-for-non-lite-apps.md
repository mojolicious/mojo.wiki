# Debugging

In order to follow the examples below, create a mojolicious app "test", via

    mojolicious generate app test

Several folders will be created, including
    /test/log
    /test/lib/test # where the controllers are located

You can now start the server

    perl test/script/test daemon --reload
    Server available at http://*:3000

Enter

    http://localhost:3000/

in your browser and a "Welcome to the Mojolicious Web Framework!" message should appear on your screen!

## Log files

The "/test/log" folder now contrains a "development.log" file which provides information on recent requests.

    Tue Oct 12 19:25:45 2010 info Mojo::Server::Daemon:341 [1132]: Server listening (http://*:3000)
    Tue Oct 12 19:25:50 2010 debug Mojolicious:26 [1132]: Your secret passphrase needs to be changed!!!
    Tue Oct 12 19:25:50 2010 debug Mojolicious:159 [1132]: GET /example/welcome (Mozilla/4.0 ...
    Tue Oct 12 19:25:50 2010 debug MojoX::Dispatcher::Routes:145 [1132]: Dispatching test::Example->welcome.
    Tue Oct 12 19:25:50 2010 debug Mojolicious::Plugin::RequestTimer:35 [1132]: 200 OK (0.037585s, 26.606/s).

For example, you can see that our GET request "/example/welcome" has been dispatched to the controller class "test::Example" and method "welcome".
You can also see that the request took 0.037585s, and that this would allow 26.606 requests per second.

Enter or reload

    http://localhost:3000/

again and you will notice that the request time reduces dramatically as all modules have been compiled already.

Now enter

    http://localhost:3000/nonexistant

and our log shows that the controller class

    test::Nonexistant

does not exist and that a template

    "/nonexistant/welcome.html.ep"

could also not be found.


## Get log output displayed in your console

In order to get the log messages displayed in your console, just delete the /test/log folder.


So first stop the server via CRTL+C, delete the log folder, start the server again and enter

    http://localhost:3000/

and debug log messages should immediately appear in the console window.


## Syntax errors

If you start the Mojolicious server with the reload option

   perl test/script/test daemon --reload

files are usually updated if you make any changes (e.g. in template or controller files).

However, because of certain Perl limitations, there might be problems if you accidentially create a syntax error in one of the the controller files.

For example, let's modifiy the controller file located at

    /test/lib/test/Example.pm

by just removing the "my" ahead of $self. Than enter

    http://localhost:3000/

and an exception is thrown: "Global symbol $self requires explicit package name".

Now hit reload and a misleading error message is displayed on your screen: "Helper welcome not found"!

Now, just add the "my" again and hit reload again. There is still an exception thrown, with the misleading output.

Solution: Restart the development server manually, that means stop the server via CRTL+C, than

    perl hello/script/hello daemon --reload

again. Everything should work fine than.


## Windows specific errors

Under windows vista, when starting the server, a common error message is:

    Can't unlink PID file "C:\Users\USERNAME\AppData\Local\Temp\appname.pid"

Right now, the only way to fix this is to delete the ".pid" file , e.g. "test.pid" manually.

This problem will probably be solved in a future release.
