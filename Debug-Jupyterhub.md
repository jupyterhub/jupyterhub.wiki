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

All logs will appear in console