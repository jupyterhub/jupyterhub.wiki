> [Wiki](Home) ▸ **Authenticators**

## Custom Authenticators for JupyterHub

  - [OAuthenticator](https://github.com/jupyterhub/oauthenticator): OAuth support for GitHub, BitBucket, MediaWiki, CILogon, and Google as well as a generic implementation that can be extended.
  - [Dummy Authenticator](https://github.com/yuvipanda/jupyterhub-dummy-authenticator) (For testing only! Not for production use.)
  - [Native Authenticator](https://github.com/jupyterhub/nativeauthenticator): Native (to Jupyterhub) authentication with signup, password, optional 2fa and more. 
  - [LDAP Authenticator](https://github.com/jupyterhub/ldapauthenticator)
  - [Kerberos Authenticator](https://github.com/jupyterhub/kerberosauthenticator): authentication using Kerberos
  - [REMOTE_USER Authenticator](https://github.com/cwaldbieser/jhub_remote_user_authenticator) (For when intermediate login infrastructure such as Apache offloads authentication and forwards REMOTE_USER header.)
  - [JSONWebToken Authenticator](https://github.com/mogthesprog/jwtauthenticator) (For Authenticating/Authorising users based on a JSONWebToken forwarded in an `Authorization: bearer <token>` header.)
  - [HashAuthenticator](https://github.com/thedataincubator/jupyterhub-hashauthenticator) (Each user comes with a predefined password which is a hash of their username. A separate authenticator may be used for admins.)
  - [CASAuthenticator](https://github.com/cwaldbieser/jhub_cas_authenticator) for 
    [CAS Single Sign-on SSO](https://apereo.github.io/cas/5.1.x/protocol/CAS-Protocol-Specification.html)
  - [SAML Authenticator](https://github.com/bluedatainc/jupyterhub-samlauthenticator)
  - [LTI Authenticator](https://github.com/jupyterhub/ltiauthenticator) - for EdX, Canvas, Moodle and other tools supporting the [LTI standard](https://www.imsglobal.org/activity/learning-tools-interoperability)
  - [SSH Authenticator](https://github.com/andreas-h/sshauthenticator) validates username and password by attempting SSH login to a specific host
  - [CouchDBAuthenticator](https://github.com/1kastner/CouchDBAuthenticator) validates username and password by looking up the corresponding CouchDB document for the plaintext (!) password. Not for production use.

### Example setups

  - [Local+Google OAuth](https://github.com/compmodels/jupyterhub/blob/master/docker_oauth.py) (from within a Docker container)