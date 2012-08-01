# Code Snippets

Self-contained chunks of example code, a kind of mini-app-let collection.

## Mini proxy

From [gist](https://gist.github.com/42c32258713b34f3604e)
provided by [xaka](http://irclog.perlgeek.de/mojo/2012-08-01)

    use Mojo::UserAgent;
    use Mojo::Server::Daemon;

    my $ua = Mojo::UserAgent->new();
    my $daemon = Mojo::Server::Daemon->new(listen => ['https://*:443'])->unsubscribe('request');
    $daemon->on(request => sub {
        my ($daemon, $tx) =@_;

        my $req = $tx->req->clone();
        $req->url->scheme("https")->host("10.3.199.40");

        $ua->start(Mojo::Transaction::HTTP->new(req => $req) => sub {
            my ($ua, $proxy_tx) = @_;
            $tx->res($proxy_tx->res)->resume();
        });
    });
    $daemon->run;