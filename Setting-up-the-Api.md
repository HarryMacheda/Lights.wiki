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
## Transfer to Pi

# External connection
## Run api on start
## Start web server