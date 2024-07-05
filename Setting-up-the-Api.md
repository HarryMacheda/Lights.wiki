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
We now want the api to run on start and be available to all devices on our network.
## Run api on start
### Create a service<br />
`sudo -i`<br />
`nano /etc/systemd/system/webApi.service`<br />
Then enter<br />
`[Unit]
Description=Example for .NET ConsoleApp with systemd

[Service]
ExecStart=/home/pi/.dotnet/dotnet LedStripApi.dll
WorkingDirectory=/home/pi/Source/LightApi/publish
User=pi
Group=pi

[Install]
WantedBy=multi-user.target`<br />
### Register the service
`sudo systemctl enable webApi.service`
## Start web server
run command <br />
`sudo nano /etc/nginx/sites-available/reverse-proxy.conf` <br />
and enter <br />

server {
    listen 80;
    server_name {ip of pi};

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}


<br />
Create a link by running <br />
`sudo ln -s /etc/nginx/sites-available/reverse-proxy.conf /etc/nginx/sites-enabled/`<br />
<br />
Now reboot your pi