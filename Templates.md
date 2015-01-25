### Introduction
Template are plain text file that describe the HTTP request that must be sent in order to login to the web application. You can specify to use a given Template through the `--template` option.

An example of template is the follow:

```
POST /wp-login.php HTTP/1.1
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 6.3; rv:36.0) Gecko/20100101 Firefox/36.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Connection: keep-alive

log={USERNAME}&pwd={PASSWORD}&rememberme=forever&wp-submit=Login+%C2%BB&testcookie=1
```

this template it is used to check for weak password in a Wordpress installation. 

In every template are defined a number of placeholder that are changed at runtime during the bruteforce process. The currently supported placeholders are:

* **{USERNAME}** will be replaced with the username that will be checked for weak password
* **{PASSWORD}** is the password taken from the wordlist, that is used to check for weak password

### Creating a new Template
If you are auditing a custom web application or simply there is any template for a given Web App, you need to create a new template. In order to do so you need:

* Create a new Directory in the `Data\Templates` directory with the name of the template that you want to create (eg. MyTemplate)
* Create in the newly created directory a file with the same name and with `.txt` extension (eg. MyTemplate.txt)
* Include in this file the template of your request. To do that you need to known what is the exact request that is sent to the server. However isn't necessary to include the `Host` and `Content-Length` headers. Pay attention that if it is a POST request you need to include the `Content-Type` header

### Creating a .NET Template
Mandolin0 is also able to load template created with the .NET framework. In this way it is possible to execute specific action before to start the bruteforce process. For example you need to creare this kind of template if a valid session token is needed before to send the authentication request. In order to create a .NET template you need to:

* Create a new .NET project with the namespace: Mandolin0.Templates.<name of the template>
* Define a type named Builder 
* Define a static public method named GetTemplate that take as input a string that is the url to bruteforce and return a string that represent the HTTP request that must be parsed by the bruteforce process. The request returned must contains the placeholder to insert the Username and Password, basically what is returned is a normal .txt template described in the previous paragraph. Pay attention that the GetTemplate method is invoked to each auth request, so must be very performant.