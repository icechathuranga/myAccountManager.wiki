# Welcome to the myAccountManager wiki!

## **How To Install and Configure**
1. Clone the git repository from : `https://github.com/icechathuranga/myAccountManager.git`
`git clone https://github.com/icechathuranga/myAccountManager.git `
1. Navigate to your application folder
1. Open app/config/parameters.yml
1. Change database configurations accordingly.
1. Run `php bin/console doctrine:database:create`
1. Run `php bin/console doctrine:schema:create`
1. Run `php bin/console cache:clear`

1. Source following sql [Add a client with password and refresh_token]

    ```
INSERT INTO oauth2_clients VALUES (NULL, '3bcbxd9e24g0gk4swg0kwgcwg4o8k8g4g888kwc44gcc0gwwk4', 'a:0:{}', '4ok2x70rlfokc8g0wws8c8kwcokw80k44sg48goc0ok4w0so0k', 'a:2:{i:0;s:8:"password";i:1;s:13:"refresh_token";}');
```

### Create admin user

**We are going to use the command fos:user:create, provided by FOSUserBundle :**

`$ php app/console fos:user:create`
Please choose a username:`admin`
Please choose an email:`admin@example.com`
Please choose a password:`admin`
Created user admin

## Start your application
Symfony leverages the internal PHP web server (available since PHP 5.4) to run applications while developing them. Therefore, running a Symfony application is a matter of browsing to the project directory and executing this command:

`$ php bin/console server:run`

## You need to learn a bit of oAuth2

You need to understand that there are different "ways" to "connect" with oAuth2 and retrieve an `access_token` that you will use to hit your API. They are well explained in this [Tankist blog post](http://blog.tankist.de/blog/2013/07/18/oauth2-explained-part-3-using-oauth2-with-your-bare-hands/) (read them all, they are just great).

Whatever the way you use to retrieve the `access_token`, you want to get something like this :

```
{
    access_token: "NGM3NDI2OGQ0MTRjMjhkYzY5ZGQ1YjViODhmYzNlZmRiNGI3YjIxN2IxZDcxY2ZjMDI3MmY3NjI2N2ZhODJjYQ"
    expires_in: 3600
    token_type: "bearer"
    scope: null
    refresh_token: "MjQyNTM0NjBiMmZlYjY3MGM2OGJmMDllZjE0ZjNhYTMxZmIyN2ZmMGRlOGJlOGUwYjRkZmJkMWU4NmY5NDVlYQ"
}
```

These ways are defined by a `grant_type` that you set to an `oauth_client` (multiple `grant_type` is possible) (it might be specific to [FOSOAuthServerBundle](https://github.com/FriendsOfSymfony/FOSOAuthServerBundle), but I presume you will not use something else) :

### `grant_type=authorization_code`

The "usual" process you have with Facebook : login, authorize app, redirection. So the user want to connect to your front. Simplified, here is what's happening :

1. The front try to get the login form from the back, with its `oauth_client` `id`.
2. The user put its credentials in the form, and if it's valid, can allow the "app" (which is the `oauth_client`, _i.e._ the front) to access the back.
3. The user is then redirected to the front, with a nice cookie (`access_token`) that allow the front to request the back API.

No example here, we will come back on that process later.

### `grant_type=password`

You still want an `access_token` but you get it in one request, by sending everything you have : `oauth_client` `id` and `secret`, and user credentials.

```
your_back/oauth/v2/token?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&grant_type=password&username=USERNAME&password=PASSWORD
```

The process is of course simpler, but your front is storing the `oauth_client` `secret`. It might be ok because our front is in PHP, but if it's one day in Javascript, it might not be good. Also the process is not as cool as the real "Facebook/Google/GitHub" one :)

### `grant_type=client_credentials`

Simplest request, no user credential, you only send `oauth_client` `id` and `secret` :

```
your_back/oauth/v2/token?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&grant_type=client_credentials
```

This might be usefull when your back is requesting another of your API. User credential might not be needed.

### `grant_type=refresh_token`

This one is to refresh your `access_token`. As your token will expire in one hour, you can ask to refresh it :

```
your_back/oauth/v2/token?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&grant_type=refresh_token&refresh_token=REFRESH_TOKEN
```

As you need to have the `oauth_client` `secret`, this is not usable between our front and back, where `grant_type=authorization_code` will be used.

