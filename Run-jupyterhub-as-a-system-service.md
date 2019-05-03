# Ubuntu/Debian

Save [https://gist.github.com/lambdalisue/f01c5a65e81100356379](https://gist.githubusercontent.com/lambdalisue/f01c5a65e81100356379/raw/ecf427429f07a6c2d6c5c42198cc58d4e332b425/jupyterhub) as `/etc/init.d/jupyterhub` and follow

```sh
$ sudo chmod +x /etc/init.d/jupyterhub
# Create a default config to /etc/jupyterhub/jupyterhub_config.py
$ sudo jupyterhub --generate-config -f /etc/jupyterhub/jupyterhub_config.py
# Reload systemctl daemon to notice the init.d script
$ sudo systemctl daemon-reload
# Start jupyterhub
$ sudo service jupyterhub start
# Stop jupyterhub
$ sudo service jupyterhub stop
# Start jupyterhub on boot
$ sudo update-rc.d jupyterhub defaults
# Or use rcconf to manage services http://manpages.ubuntu.com/manpages/natty/man8/rcconf.8.html
$ sudo rcconf
```


# CentOS/Fedora/Generic systemd
Assuming you're using /etc/jupyterhub for your configs, save this as `/lib/systemd/system/jupyterhub.service`:
```
[Unit]
Description=Jupyterhub

[Service]
User=jupyterhub
ExecStart=/usr/bin/jupyterhub --JupyterHub.spawner_class=sudospawner.SudoSpawner
WorkingDirectory=/etc/jupyterhub

[Install]
WantedBy=multi-user.target
```

*NOTE*: You may need to add `After=network-online.target` in the `[Unit]` section, otherwise enabling this as a service on boot will fail if networking hasn't loaded yet. Set the correct `User` with correct permissions to run `/usr/bin/jupyterhub`. 

Now run: `sudo systemctl daemon-reload`.  That's it!  Now you can use `sudo systemctl <start|stop|status> jupyterhub`.

*NOTE*: Make sure to install `sudospawner.SudoSpawner` by running: `pip3 install git+https://github.com/jupyter/sudospawner`

# Ubuntu/Debian Anaconda3 with systemd

Similar to the above but with a couple changes. Assuming you're using `/opt/anaconda3/jupyterhub` for your configs, save this as `/etc/systemd/system/jupyterhub.service`

```
[Unit]
Description=Jupyterhub
After=syslog.target network.target

[Service]
User=root
Environment="PATH=/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/opt/anaconda3/bin"
ExecStart=/opt/anaconda3/bin/jupyterhub -f /etc/jupyterhub/jupyterhub_config.py

[Install]
WantedBy=multi-user.target
```

If you want `c.JupyterHub.cleanup_servers = False` in the JupyterHub config to be respected by systemd, you need to add `KillMode=process` in the `[Service]` section. By default systemd kills all child processes on exit.

As above use `sudo systemctl daemon-reload` and `sudo systemctl <start|stop|status> jupyterhub`.
`sudo systemctl enable jupyterhub` will make jupyterhub automatically start when boot.

*NOTE*: This was for an anaconda3 install and so we added the anaconda3 to the path.

# OSX

Add your jupyterhub_config.py in /etc/jupyterhub (create directory if non-existent).
Create the file /Library/LaunchDaemons/com.jupyterhub.plist and paste this 
and edit for path to jupyterhub:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>Label</key>
        <string>com.jupyterhub.app</string>
        <key>ProgramArguments</key>
        <array>
            <string>/opt/anaconda3/bin/jupyterhub</string>
            <string>-f</string>
            <string>/etc/jupyterhub/jupyterhub_config.py</string>
        </array>
        <key>KeepAlive</key>
        <true/>
        <key>StandardErrorPath</key>
        <string>/var/log/jupyterhuberr.log</string>
        <key>StandardOutPath</key>
        <string>/var/log/jupyterhubout.log</string>
        <key>EnvironmentVariables</key>
        <dict>
          <key>PATH</key>
            <string><![CDATA[/usr/local/bin:/usr/local/sbin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/anaconda3/bin]]></string>
        </dict>

    </dict>
</plist>
```

Load and start the service with:

```
sudo launchctl load -w /Library/LaunchDaemons/com.jupyterhub.plist
sudo launchctl start -w /Library/LaunchDaemons/com.jupyterhub.plist
```

Your jupyterhub should be accessible at localhost:8000 (with default config)
If not, you can use the `/var/log/system.log | grep jupyter` and the output
of /var/log/jupyterhubout.log for debugging.

# Other
You may want to check https://github.com/jupyter/jupyterhub/issues/317 or share your tips ;)