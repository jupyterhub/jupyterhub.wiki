> [Wiki](Home) ▸ **Spawners**

## Custom Spawners for JupyterHub

- [BatchSpawner](https://github.com/jupyterhub/batchspawner) for spawning remote servers using batch systems (Torque, PBS, Slurm, etc)
- [DockerSpawner](https://github.com/jupyter/dockerspawner), which actually has two different spawners in it:
    - [dockerspawner.DockerSpawner](https://github.com/jupyter/dockerspawner/blob/master/dockerspawner/dockerspawner.py), for spawning identical Docker containers for each user
    - [dockerspawner.SystemUserSpawner](https://github.com/jupyter/dockerspawner/blob/master/dockerspawner/systemuserspawner.py), for spawning Docker containers with an environment and home directory for each user
- [jupyterhub-kubernetes-spawner](https://github.com/yuvipanda/jupyterhub-kubernetes-spawner) for use with Kubernetes.
- [RemoteSpawner](https://github.com/zonca/remotespawner)
- [SimpleSpawner](https://github.com/yuvipanda/jupyterhub-simplespawner), for testing purposes.
- [SudoSpawner](https://github.com/jupyter/sudospawner)
- [SwarmSpawner](https://github.com/compmodels/jupyterhub/blob/master/swarmspawner.py), for spawning containers using Docker Swarm