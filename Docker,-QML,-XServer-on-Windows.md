Problems and hopefully solutions to run our app on windows

### Docker

a provider is needed. Standard is Virtual box, possible is also Hyper-V

environment variables for the active docker machine are needed (`docker-machine env` doesn't work with `cmd` or `powershell`, but shows the right values for the variables)

### Vagrant

I still need to find a way to use it with Docker/Hyper-V. Maybe It's a little problem in the `Vagrantfile`

### X-Server on the Windows-Client

to run a GUI-Application you need to forward X11 from the docker-container to the client

on the Client an X-Server needs to be installed, for example `XMing`

~~~
choco install xming
~~~

### forwarding the X-Server from the docker-container

I'll first try out [this](http://fabiorehm.com/blog/2014/09/11/running-gui-apps-with-docker/) idea to share the X11 socket directly