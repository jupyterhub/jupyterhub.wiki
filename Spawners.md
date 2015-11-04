Custom Spawners for JupyterHub:

- [DockerSpawner](https://github.com/jupyter/dockerspawner), which actually has two different spawners in it:
    - [dockerspawner.DockerSpawner](https://github.com/jupyter/dockerspawner/blob/master/dockerspawner/dockerspawner.py), for spawning identical Docker containers for each user
    - [dockerspawner.SystemUserSpawner](https://github.com/jupyter/dockerspawner/blob/master/dockerspawner/systemuserspawner.py), for spawning Docker containers with an environment and home directory for each user
- [SudoSpawner](https://github.com/jupyter/sudospawner)
- [RemoteSpawner](https://github.com/zonca/remotespawner)
- [SwarmSpawner](https://github.com/compmodels/jupyterhub/blob/master/swarmspawner.py), for spawning containers using Docker Swarm