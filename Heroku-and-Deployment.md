# What is? 
Keroku is a company that offers a way for developers to deploy their sites / servers exceedingly easily. With only a few terminal commands, you can be up and running with a live server. Heroku appears to be a good option for hobbyists and hello-world type use. At the professional level, plans start at 25$/month. While there are cheaper ways to deploy a server, Heroku is certainly one of the easiest and is therefore appropriate for this class. 

You _could_ have your own server machine at home and host for free on it, but that requires a lot of work. The hosting space has, therefore, become filled by companies that are able to provide web services at a lesser cost per user than smaller scale operations. It is a perfect example of the economics of scale.

AWS (amazon web service) is another such service, and currently hosts an enormous portion of the internet. 
Netflix is hosted with AWS.

The US navy:https://breakingdefense.com/2019/08/navy-takes-first-big-step-to-cloud-pushing-logistics-to-amazons-service/

## Dependencies
The following things need to be installed and up to date on your machine.

```
git
npm
node
```

Google how to get and install each of these things.

## Deploying
Deploying on Heroku is extremely easy. 
Terminal:

```
heroku login
git clone (or your github repo)
cd (into proper dir)
heroku create
git push heroku master
```

## 