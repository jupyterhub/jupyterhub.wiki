To debug jupyterhub, launch it using ```jupyter_config.py``` with the following values set : 
```python
# Set the log level by value or name.
c.JupyterHub.log_level = 'DEBUG'

# Enable debug-logging of the single-user server
c.Spawner.debug = True

# Enable debug-logging of the single-user server
c.LocalProcessSpawner.debug = True
```
If using [SudoSpawner](https://github.com/jupyter/sudospawner), add:
```python
c.SudoSpawner.debug_mediator = True
```

Alternatively, you may instead include the ```--debug``` option when you start jupyterhub like so:
```python
jupyterhub -f /path/to/jupyterhub_config.py --debug
```

All logs will appear in console.