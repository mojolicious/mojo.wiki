It's really this simple thanks to L<MojoX::AIO>. :)

    use Mojolicious::Lite;
    use MojoX::AIO;
    use Fcntl qw( O_RDONLY );

    get '/passwd' => sub {
        my $self = shift;
        aio_open( '/etc/passwd', O_RDONLY, 0, sub {
            my $fh = shift;
            my $buffer = '';
            aio_read( $fh, 0, 1024, $buffer, 0, sub {
                my $passwords = shift;
                $self->render(text => $passwords);
            });
        });
    };

    app->start;

Enjoy!

    ./myapp.pl daemon