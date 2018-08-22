# Prerequisite
[Mac OS Setup](https://github.com/hasgeek/lastuser/wiki/MacOS-Setup)

# Git Access via SSH
[GitHub SSH Setup](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

# Application Setup

1. Clone dependent repositories. 
```shell
$ mkdir code; cd code
$ git clone git@github.com:hasgeek/coaster.git
$ git clone git@github.com:hasgeek/baseframe.git
$ git clone git@github.com:hasgeek/lastuser.git
```
2. Create Virtual Environment for Last User python app and activate it
```shell
 $ virtualenv ~/python/virt-env/hasgeek  
 $ source ~/python/virt-env/hasgeek/bin/activate
```

3. The local dependencies in lastuser needs to be removed for running the application in development environment.
```shell
  $ brew install gnu-sed --with-default-names  # Installs GNU Sed and replaces the MacOS sed
  $ cd code/lastuser
  $ sed -i 's/git+https/# &/' requirements.txt 
```

4. Install all dependencies of baseframe and coaster
```shell
 $ cd ~/Code/baseframe; python setup.py develop
 $ cd ~/Code/coaster;   python setup.py develop
 $ cd ~/Code/lastuser;  pip install -r requirements.txt
```

5. Create Database user in PG-SQL.  
```shell
$ createdb lastuser
```

6. Customize settings for running it locally
```shell
$ cd ~/Code/lastuser
$ sed 's,localhost/lastuser,lastuser,g' instance/settings-sample.py > instance/development.py 
```

7. Create Database models for lastuser.  
```shell
$ python manage.py createdb
```

8. Add entries in /etc/hosts
```shell
$ sudo sed -i -e "\$a \\\n# Last User hostname\\n127.0.0.1   lastuser.local" /etc/hosts
```
9. Run the lastuser app in localhost 
```shell
FLASK_ENV=development ./runserver.py
```