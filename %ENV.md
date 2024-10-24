¡ ¡ ¡ _ALL GLORY TO GLORIA_ ! ! !

## List of the environment
! ! ! **Warn** ! ! ! There is no guarantee on the list is always complete ! ! ! Dont worry ! ! ! Happy new 2014 year ! ! !

[[Full, unexplained list as of 9.38 with all module references listed per environment variable|%ENV_list]]

* [**MOJO_HOME**](https://docs.mojolicious.org/Mojo/Home#detect) [Mojo::Home, Mojolicious::Commands (command line opt), Mojolicious::Lite] - Home dir for your work.
* [**MOJO_LOG_LEVEL**](https://docs.mojolicious.org/Mojo/Log#level) _/debug|info|warn|error|fatal/_ [Mojo::Log, Test::Mojo] - Active log level.
* [**MOJO_MODE**](https://docs.mojolicious.org/Mojolicious#mode) _/'development'|'production'/_ [Mojolicious, Mojolicious::Commands (command line opt), Mojolicious::Lite, Mojo::Server::Hypnotoad] - The operating mode for your application.
* **MOJO_HELP** [Mojolicious::Commands (command line opt)] - print any help.
* [**MOJO_APP**](https://docs.mojolicious.org/Mojolicious/Commands#start) [Mojolicious::Commands] - start the command line interface for application from the value of the MOJO_APP environment variable or Mojo::HelloWorld.
* [**MOJO_CONFIG**](https://docs.mojolicious.org/Mojolicious/Plugin/Config#file) [Mojolicious::Plugin::Config] - Full path to configuration file, defaults to the value of the MOJO_CONFIG environment variable or myapp.conf in the application home directory.
* [**MOJO_NO_DETECT**](https://docs.mojolicious.org/Mojolicious/Commands#run) _bool_ [Mojolicious::Commands] - no detect environment (PSGI, CGI, ...). Automatic deployment environment detection can be disabled with the MOJO_NO_DETECT environment variable.
* [**MOJO_INACTIVITY_TIMEOUT**](https://docs.mojolicious.org/Mojo/Server/Daemon#inactivity_timeout) [Mojo::Server::Daemon, Mojolicious::Command::daemon (command line opt), [Mojo::UserAgent](https://docs.mojolicious.org/Mojo/UserAgent#inactivity_timeout)] - Maximum amount of time in seconds a connection can be inactive before getting closed, defaults to the value of the MOJO_INACTIVITY_TIMEOUT environment variable or 15(20 to UserAgent!). Setting the value to 0 will allow connections to be inactive indefinitely.
* [**MOJO_LISTEN**](https://docs.mojolicious.org/Mojo/Server/Daemon#listen) [Mojo::Server::Daemon, Mojolicious::Command::daemon (command line opt)] - Comma separated list of one or more locations to listen on, defaults to the value of the MOJO_LISTEN environment variable or 'http://*:3000'.
* [**MOJO_REVERSE_PROXY**](https://docs.mojolicious.org/Mojo/Server/Hypnotoad#proxy) _bool_ [Mojo::Server::Hypnotoad, Mojolicious::Command::daemon (command line opt), Mojo::Message::Request, Mojo::Transaction] - Activate reverse proxy support, which allows for the X-Forwarded-For and X-Forwarded-Proto headers to be picked up automatically, defaults to the value of the MOJO_REVERSE_PROXY environment variable.
* [**MOJO_MAX_BUFFER_SIZE**](https://docs.mojolicious.org/Mojo/Content#max_buffer_size) [Mojo::Content] - Maximum size in bytes of buffer for content parser, defaults to the value of the MOJO_MAX_BUFFER_SIZE environment variable or 262144.
* [**MOJO_MAX_LEFTOVER_SIZE**](https://docs.mojolicious.org/Mojo/Content#max_leftover_size) [Mojo::Content] - Maximum size in bytes of buffer for pipelined HTTP requests, defaults to the value of the MOJO_MAX_LEFTOVER_SIZE environment variable or 262144.
* [**MOJO_MAX_LINE_SIZE**](https://docs.mojolicious.org/Mojo/Headers#max_line_size) [Mojo::Headers, [Mojo::Message](https://docs.mojolicious.org/Mojo/Message#max_line_size)] - Maximum header line size in bytes, defaults to the value of the MOJO_MAX_LINE_SIZE environment variable or 10240.
* [**MOJO_MAX_MESSAGE_SIZE**](https://docs.mojolicious.org/Mojolicious/Lite#File_uploads) [Mojolicious::Lite, [Mojo::Message](https://docs.mojolicious.org/Mojo/Message#max_message_size), Mojolicious::Lite] - To protect you from excessively large files there is also a limit of 10MB (10485760) by default, which you can tweak with the MOJO_MAX_MESSAGE_SIZE environment variable.
* [**MOJO_MAX_WEBSOCKET_SIZE**](https://docs.mojolicious.org/Mojo/Transaction/WebSocket#max_websocket_size) [Mojo::Transaction::WebSocket] - Maximum WebSocket message size in bytes, defaults to the value of the MOJO_MAX_WEBSOCKET_SIZE environment variable or 262144.
* [**MOJO_NO_IPV6**](https://docs.mojolicious.org/Mojo/IOLoop#DESCRIPTION) _bool_ [Mojo::IOLoop, Mojo::IOLoop::Client, Mojo::IOLoop::Server, Mojo::UserAgent, Mojo::Server::Morbo, Mojo::Server::Daemon, Mojo::Server::Hypnotoad] - false to disable use IO::Socket::IP for IPv6.
* [**MOJO_NO_TLS**](https://docs.mojolicious.org/Mojo/IOLoop#DESCRIPTION) _bool_ [Mojo::IOLoop, Mojo::IOLoop::Client, Mojo::IOLoop::Server, Mojo::UserAgent, Mojo::Server::Morbo, Mojo::Server::Daemon, Mojo::Server::Hypnotoad] - false to disable use  IO::Socket::SSL for SSL.

###

* [**MOJO_MAX_MEMORY_SIZE**](https://docs.mojolicious.org//Mojo/Asset/Memory#max_memory_size) [Mojo::Asset::Memory] - Maximum size in bytes of data to keep in memory before automatically upgrading to a Mojo::Asset::File object, defaults to the value of the MOJO_MAX_MEMORY_SIZE environment variable or 262144.
* [**MOJO_TMPDIR**](https://docs.mojolicious.org/Mojo/Asset/File#tmpdir) [Mojo::Asset::File] - Temporary directory used to generate path, defaults to the value of the MOJO_TMPDIR environment variable or auto detection.
* [**MOJO_REACTOR**](https://docs.mojolicious.org/Mojo/Reactor#detect) [Mojo::Reactor] - Detect and load the best reactor implementation available, will try the value of the MOJO_REACTOR environment variable, Mojo::Reactor::EV or Mojo::Reactor::Poll.

### Mojo::UserAgent only (ojo also)

* [**MOJO_CA_FILE**](https://docs.mojolicious.org/Mojo/UserAgent#ca) [Mojo::UserAgent] - Path to TLS certificate authority file, defaults to the value of the MOJO_CA_FILE environment variable. Also activates hostname verification.
* [**MOJO_CERT_FILE**](https://docs.mojolicious.org/Mojo/UserAgent#cert) [Mojo::UserAgent] - Path to TLS certificate file, defaults to the value of the MOJO_CERT_FILE environment variable.Mojo/UserAgent#cert) [Mojo::UserAgent] - Path to TLS certificate file, defaults to the value of the MOJO_CERT_FILE environment variable.
* [**MOJO_KEY_FILE**](https://docs.mojolicious.org/Mojo/UserAgent#key) [Mojo::UserAgent] - Path to TLS key file, defaults to the value of the MOJO_KEY_FILE environment variable.
* [**MOJO_CONNECT_TIMEOUT**](https://docs.mojolicious.org/Mojo/UserAgent#connect_timeout) [Mojo::UserAgent] - Maximum amount of time in seconds establishing a connection may take before getting canceled, defaults to the value of the MOJO_CONNECT_TIMEOUT environment variable or 10.
* [**MOJO_MAX_REDIRECTS**](https://docs.mojolicious.org/Mojo/UserAgent#max_redirects) [Mojo::UserAgent] - Maximum number of redirects the user agent will follow before it fails, defaults to the value of the MOJO_MAX_REDIRECTS environment variable or 0.
* [**MOJO_REQUEST_TIMEOUT**](https://docs.mojolicious.org/Mojo/UserAgent#request_timeout) [Mojo::UserAgent] -
 Maximum amount of time in seconds establishing a connection, sending the request and receiving a whole response may take before getting canceled, defaults to the value of the MOJO_REQUEST_TIMEOUT environment variable or 0. Setting the value to 0 will allow the user agent to wait indefinitely. The timeout will reset for every followed redirect.
* [**MOJO_PROXY**](https://docs.mojolicious.org/Mojo/UserAgent#detect_proxy) [Mojo::UserAgent, ojo] - Check environment variables HTTP_PROXY, http_proxy, HTTPS_PROXY, https_proxy, NO_PROXY and no_proxy for proxy information. Automatic proxy detection can be enabled with the MOJO_PROXY environment variable.

### Debugging

* [**MOJO_EXCEPTION_VERBOSE**](https://docs.mojolicious.org/Mojo/Exception#verbose) [Mojo::Exception] - Activate verbose rendering, defaults to the value of MOJO_EXCEPTION_VERBOSE environment variable or 0.
* [**MOJO_IOLOOP_DEBUG**](https://docs.mojolicious.org//Mojo/IOLoop#DEBUGGING) _bool_ [Mojo::IOLoop] - You can set the MOJO_IOLOOP_DEBUG environment variable to get some advanced diagnostics information printed to STDERR.
* [**MOJO_EVENTEMITTER_DEBUG**](https://docs.mojolicious.org/Mojo/EventEmitter#DEBUGGING) _bool_ [Mojo::EventEmitter] - You can set the MOJO_EVENTEMITTER_DEBUG environment variable to get some advanced diagnostics information printed to STDERR.
* [**MOJO_DAEMON_DEBUG**](https://docs.mojolicious.org/Mojo/Server/Daemon#DEBUGGING) _bool_ [Mojo::Server::Daemon] - You can set the MOJO_DAEMON_DEBUG environment variable to get some advanced diagnostics information printed to STDERR.
* [**MOJO_TEMPLATE_DEBUG**](https://docs.mojolicious.org/Mojo/Template#DEBUGGING) _bool_ [Mojo::Template] - You can set the MOJO_TEMPLATE_DEBUG environment variable to get some advanced diagnostics information printed to STDERR.
* [**MOJO_WEBSOCKET_DEBUG**](https://docs.mojolicious.org/Mojo/Transaction/WebSocket#DEBUGGING) _bool_ [Mojo::Transaction::WebSocket] - You can set the MOJO_WEBSOCKET_DEBUG environment variable to get some advanced diagnostics information printed to STDERR.
* [**MOJO_BASE_DEBUG**](https://docs.mojolicious.org/Mojo/Base#DEBUGGING) _bool_ [Mojo::Base] - You can set the MOJO_BASE_DEBUG environment variable to get some advanced diagnostics information printed to STDERR.
* [**MOJO_USERAGENT_DEBUG**](https://docs.mojolicious.org/Mojo/UserAgent#DEBUGGING) _bool_ [Mojo::UserAgent] - You can set the MOJO_USERAGENT_DEBUG environment variable to get some advanced diagnostics information printed to STDERR.

***

* **MOJO_REUSE** _private_ [Mojo::IOLoop::Server] - ?
* **MOJO_EXE** _private_ [Mojolicious::Lite, Mojolicious::Plugin::Config] - executable
* **MOJO_APP_LOADER** _private bool_ [Mojolicious::Commands] - ?



###
* **PLACK_ENV** [Mojolicious::Commands::detect] - detect PSGI (Plack)
* **HARNESS_ACTIVE** [Mojolicious::Commands] - test
* **HARNESS_IS_VERBOSE** [Test::Mojo] - test

### TOOL
```bash
for f in $(find $(perl -MMojo -e 'print map { $INC{$_} =~ s/Mojo.pm//; $INC{$_} } grep /Mojo.pm/, keys %INC') -name '*.pm' -path '*ojo*')
do
  echo $f;
  grep -n "MOJO_" $f;
done
