> This is an in-depth tutorial on how to set the template up.

If you have advanced experience with GitHub, you can read a summary of this tutorial [here](https://github.com/pterm/cli-template#getting-started).

# Setting your repository up

## Creating your repository from the template

To get started with the cli-template, you have to create a repository first.  
To do this, you can click the <kbd>Use this template</kbd> button, on the top of the site.

![image](https://user-images.githubusercontent.com/31022056/120296958-ee2b6080-c2c8-11eb-8bd2-107e1d5f251f.png)

After that, you have to wait for your repository to be created.

## Enable GitHub Pages

> By enabling GitHub Pages, a website, containing your generated docs, will be published automatically.

Go to `Repository Settings -> Pages` and set the source branch to `main` and the path to `/docs`.

![image](https://user-images.githubusercontent.com/31022056/120305855-89c0cf00-c2d1-11eb-8aab-a72021cfa778.png)

## Creating a `Personal Access Token`

A `Personal Access Token` is needed, to push new versions.   

You can generate a new access token here: https://github.com/settings/tokens

![image](https://user-images.githubusercontent.com/31022056/120300208-02249180-c2cc-11eb-90c7-25d4d52936fc.png)

You have to set a name, and the scope should include `repo`.

![image](https://user-images.githubusercontent.com/31022056/120300563-56c80c80-c2cc-11eb-8299-91bae38dc37a.png)

You can click <kbd>Generate token</kbd> now.

![image](https://user-images.githubusercontent.com/31022056/120300873-a0b0f280-c2cc-11eb-8241-ca61bb2873cc.png)

Copy the generated token and save it somewhere, if you want to reuse it for different projects.  

## Adding the `Personal Access Token` as a secret to your repository

You have to set the `Personal Access Token` as a secret in the repository settings, to enable automatic releases.

Go to your Repository Settings -> Secrets -> <kbd>New repository secret</kbd>

![image](https://user-images.githubusercontent.com/31022056/120301873-993e1900-c2cd-11eb-8d53-81b5c2f9c685.png)

Set the secret name to `REPO_ACCESS_TOKEN` and paste your secret into the body.

![image](https://user-images.githubusercontent.com/31022056/120302196-f0dc8480-c2cd-11eb-99d8-a51a42e629ea.png)

Now click on <kbd>Add secret</kbd>

## Making the first changes in your app

If you finished all the steps above, you can start making some changes in the code now!  
You might want to start with removing the template app, by removing the files: `/cmd/date.go` and `/cmd/time.go`.  
Then you might want to change the description of your app. Do this in `/cmd/root.go`.  
You're now ready for your first release! Don't worry, the first release does not need to contain any functionality, it's just to set up the CI system,
and automate further releases.

## First release

**The first release will not be automated!**  

To create the very first release, you can click on the `release` badge in your README.

![image](https://user-images.githubusercontent.com/31022056/120303924-96442800-c2cf-11eb-9cbb-af3ca1a44d24.png)

After that, click on <kbd>Create a new release</kbd>

![image](https://user-images.githubusercontent.com/31022056/120304127-c7245d00-c2cf-11eb-812d-ce5ea0138996.png)

You will now see the release page.  
Set the tag and title to `v0.0.1` and hit <kbd>Publish release</kbd>

![image](https://user-images.githubusercontent.com/31022056/120304673-487bef80-c2d0-11eb-8a36-18f48c7f5629.png)

You're done! 🎉  
You can now start to create your CLI tool!

## Further releases

To publish further releases, you just have to change the version in `/cmd/root.go` and push the change.  
Our custom CI-System will do the rest.