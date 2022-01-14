> [Wiki](Home) ▸ **Spawners**

## Custom Spawners for JupyterHub

- [BatchSpawner](https://github.com/jupyterhub/batchspawner) for spawning remote servers using batch systems (Torque, PBS, Slurm, etc)
- [DockerSpawner](https://github.com/jupyterhub/dockerspawner), which actually has two different spawners in it:
    - [dockerspawner.DockerSpawner](https://github.com/jupyterhub/dockerspawner/blob/HEAD/dockerspawner/dockerspawner.py), for spawning identical Docker containers for each user
    - [dockerspawner.SystemUserSpawner](https://github.com/jupyterhub/dockerspawner/blob/HEAD/dockerspawner/systemuserspawner.py), for spawning Docker containers with an environment and home directory for each user
- [FargateSpawner](https://github.com/uktrade/fargatespawner) for spawning Docker containers on AWS Fargate (ECS)
- [ImageSpawner](https://github.com/ryanlovett/imagespawner) for allowing users to choose which Docker image to spawn.
- [KubeSpawner](https://github.com/jupyterhub/kubespawner) for use with [Kubernetes](https://k8s.io).
- [libcloudSpawner](https://github.com/tristanlt/jupyter-libcloudspawner) for spawning OpenStack instance ([doc](https://jupyter-libcloudspawner.readthedocs.io/en/latest/about.html))
- [MarathonSpawner](https://github.com/vigsterkr/marathonspawner) for spawning instances on Marathon.
- [UCRSpawner](https://github.com/dtaniwaki/ucrspawner) for spawning GPU instances on Marathon.
- [RemoteSpawner](https://github.com/zonca/remotespawner) (Archived, no longer maintained)
- [SimpleSpawner](https://github.com/jupyterhub/jupyterhub/blob/2.0.2/jupyterhub/spawner.py#L1640), for testing purposes.
- [SystemdSpawner](https://github.com/jupyterhub/systemdspawner), spawns notebooks with the isolation / security benefits of containers without the complexity of image management.
- [SudoSpawner](https://github.com/jupyterhub/sudospawner) uses sudo. SystemdSpawner is recommended instead of SudoSpawner, if it is available to you.
- [WrapSpawner](https://github.com/jupyterhub/wrapspawner) allows spawner class and options to be chosen at runtime. Includes ProfilesSpawner for doing this from a spawner options form. Formerly part of [BatchSpawner](https://github.com/jupyterhub/batchspawner).
- [YarnSpawner](https://github.com/jupyterhub/yarnspawner) for spawning instances on an Apache Hadoop/YARN cluster.