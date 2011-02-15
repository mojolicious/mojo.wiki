=head1 Building application local environment

If you want to build application local environment, do the following way.

**Create application user

At first, you create application user. B<This must be done as root user>.

    useradd app1

and set password for the user.

    passwd app1

B<From this, you must the following works as user app1>

    su - app1

**Installation cpanm

you install cpanm. cpanm is CPAN module install tool.
You can install CPAN module easily into your home directory

    curl -L http://xrl.us/cpanm > cpanm
    perl cpanm App::cpanminus

If you install CPAN module by cpanm, the module is installed into directory under "~/perl5".

**Setting to use command and module

You write the following setting in ".bashrc". I assume you use bash as shell.

    export PERL_CPANM_OPT="--local-lib=~/perl5"
    export PATH=$HOME/perl5/bin:$PATH;
    export PERL5LIB=$HOME/perl5/lib/perl5:$PERL5LIB;

　PERL_CPANM_OPT is environment variable for cpanm configuration. Directory where module is installed is specified. PATH is setting for using installed command. For example, you use C<cpanm>. PERL5LIB is additional module include path.

Edit ".bashrc" and add above setting.

    vi ~/.bashrc

Reflect this settting.

    source ~/.bashrc

**Module installation

Try to install Data::Page.

    cpanm Data::Page

You can see Data::Page in "~/perl5/lib/perl5" by C<ls>.

    ls ~/perl5/lib/perl5

Try to use moudle from command line. If you don't see error message, Data::Page installation is success.

    perl -MData::Page -e 1
