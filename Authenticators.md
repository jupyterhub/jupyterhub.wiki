> [Wiki](Home) ▸ **Authenticators**

## Custom Authenticators for JupyterHub

### OAuth

  - [GitHub/BitBucket/MediaWiki/CILogon OAuth](https://github.com/jupyter/oauthenticator)
  - [Google OAuth](https://github.com/ryanlovett/jh-google-oauthenticator)
  - [Local+Google OAuth](https://github.com/compmodels/jupyterhub/blob/master/docker_oauth.py) (from within a Docker container)

### Other

  - [Dummy Authenticator](https://github.com/yuvipanda/jupyterhub-dummy-authenticator) (For testing only! Not for production use.)
  - [LDAP Authenticator](http://github.com/yuvipanda/ldapauthenticator)
  - [REMOTE_USER Authenticator](https://github.com/cwaldbieser/jhub_remote_user_authenticator) (For when intermediate login infrastructure such as Apache offloads authentication and forwards REMOTE_USER header.)
