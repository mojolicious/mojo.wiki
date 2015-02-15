I don't know that this is the best way to do this, but it's working well enough for me.

    $ cat /etc/init/mojo.conf 
    # mojo
    
    description	"mojo upstart job"
    
    start on runlevel [2345]
    stop on runlevel [!2345]
    
    pre-start exec hypnotoad /data/web/mojo/my_app
    pre-stop exec hypnotoad /data/web/mojo/my_app
    post-stop exec hypnotoad /data/web/mojo/my_app -s

The stop and start your server with:

    $ sudo service mojo stop
    $ sudo service mojo start
