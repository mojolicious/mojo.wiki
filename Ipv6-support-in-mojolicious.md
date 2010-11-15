While native IPv6 support in Mojolicious has been delayed until Perl itself gets better support, there is a very simple workaround in the meantime.

    BEGIN { use Net::INET6Glue }
    use Mojolicious::Lite;

    get '/' => sub {
        my $self = shift;
        $self->render(text => 'Hello IPv6!');
    };

    app->start;

You just have to load L<Net::INET6Glue> before Mojolicious.

    ./myapp.pl daemon --listen http://[::1]:3000