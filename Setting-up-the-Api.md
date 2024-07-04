# Software
## Nginx
Run the following commands on the Pi<br />
`sudo apt update; sudo apt install nginx`
## Dotnet
run the command to install the dotnet runtime<br />
`curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel STS`<br />

Then run<br />
`echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc;
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc;
source ~/.bashrc`<br />
To make path resolution easier

Then run to verify installation<br />
`dotnet --version`

# Install web app
## Building
We need to change our publish to be able to run on the raspberryPi<br />
In Visual Studio Right click project (RaspberryPiLights)
> Click publish<br />
> Pulish to folder<br />
> Click show all settings<br />
> Change target runtime to: ubuntu.16.04-arm<br /> 
Then publish the project
## Transfer to Pi
CD into the root of the project (folder containg all the cloned repo)
Run this command to copy over the folders<br /> 
`scp -r RaspberryPiLights/bin/Release/net6.0/publish/* pi@{your pis ip}:/home/pi/Source/LightApi`<br /> 
You will need to enter your pi's password if configured
# External connection
## Run api on start
## Start web server