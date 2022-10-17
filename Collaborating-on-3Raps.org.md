Based off of heroku doc: https://devcenter.heroku.com/articles/collab. 

Heroku makes it easy to collaborate with others. Collaborating allows you to share access to your source code, make any changes and deploy a new version of the application quickly and easily.

This article shows how new collaborators can get started.

## Setting Up to Collaborate

First, install Ruby at https://www.ruby-lang.org. I use Windows on my dev machine so install it using the Windows Installer at https://rubyinstaller.org/. To make your life easier, install the version with the DevKit and use the x64 version if you have an x64 machine (which you probably do). As of the writing of this doc, the version we are using is Ruby 2.7.1, although 2.7.x is reaching end of life so it will be updating soon. The current version being used will be at the beginning of the Gemfile in the root directory. Install the latest 2.7.x version for now.

You may run into an ssl problem connecting to web sites. If you do then you may not have SSL certificate authorities installed (below is from https://gist.github.com/fnichol/867550).

Download the cacert.pem file from http://curl.haxx.se/ca/cacert.pem. Save this file to C:\RailsInstaller\cacert.pem.
Now make ruby aware of your certificate authority bundle by setting SSL_CERT_FILE. To set this in your current command prompt session, type:
set SSL_CERT_FILE=C:\RailsInstaller\cacert.pem
To make this a permanent setting, add this in your control panel.

Install the Heroku Toolbelt on your local workstation. This ensures that you have access to the Heroku command-line client and the Git revision control system. You can do this by running

    gem install heroku

Once it is installed, auto-update it by just running

    heroku

at the command prompt.

## Collaborating On an App

### Clone the code

Once you’ve been invited to collaborate on an application, the first step is to clone the git repo to your local machine. The invitation email included the name of the app, dmarie-staging. First ensure that your keys are already on Heroku. If this is the first time you have ever used the CLI, run:
$ heroku login
$ heroku keys:add

To clone the git repo, simply run this command:

$ git clone https://git.heroku.com/dmarie-staging.git -o staging

This will create a directory called dmarie-staging, with a full copy of the git repository. It also sets up a git remote called staging.

You might also need to install Bundler.  At the command prompt (started as admin) run:

$ gem install bundler

You should also install postgres if you do not have it installed already

## Initialize the Database

First, setup the database. The database connection strings are stored in

    config/database.yml

I suggest you use the same database name, username, password, etc. so that your db connection isn't overwritten by a git pull by mistake (or you don't mistakenly push different credentials to everyone else).

run the command

    rake db:migrate

To create the database tables and so forth.

Then run the rake task

    rake recreate_admin

to create an administrative account in the system

## Using Aptana Studio (optional)

Install Aptana Studio from http://aptana.com/.
Once installed, start Aptana studio.  Do File->Import.  Choose Git\Git Repository.  Click Next
For the URI enter: https://git.heroku.com/dmarie-staging.git

Enter a location for “Destination”. 

Edit and Test
To see/run the code on your local machine, you will need to do the following:

This can be done in Aptana studio or from the Terminal Window.

From the a console window (terminal on the Mac) go to the location that you chose for “Destination”  in Aptana Studio.

Now you are ready to start a web server.  From your directory run: 

rails s puma

It can take a couple minutes for the web server to fully start, but once it does you can go to the following URL to see the site:

http://localhost:3000

This is running on your local machine.  Any changes to the code files will show up on this site.

## Deploy

You can now make your changes. When you are ready to deploy these changes, simply commit and push your changes.  You can also do this in Aptana using the various menu options (described after these terminal commands):

$ git commit -a -m "log of the changes I made"
$ git push
-----> Heroku receiving push
-----> Launching.... done

In Aptana you “Stage” the files, then when you are ready to push a group of files live, select “Commit”.  Then from the Aptana terminal you can run:
 
$ git push

You should regularly also run from the terminal:

$ git pull

To get everyone else’s changes.

## Amazon S3

We store our image assets on Amazon’s S3 services. If you want to view those assets, you may want to install the Amazon S3 Browser for Windows.  You can get it here: http://s3browser.com/.
The information you will need is:

Account Name: D’Marie
Account Comment:
Access Key ID:  AKIAIPYB5RIMCX26MDYQ
Secret Access Key: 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

