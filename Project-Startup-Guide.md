This page is to help guide in the initial project setup of the kai web service.

1. Install python3

2. Install python3-pip

3. pip3 install virtualenv virtualenvwrapper

4. Edit ~/.bashrc

```
export WORKON_HOME=/home/ubuntu/.virtualenvs
export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3.5
source /home/ubuntu/.local/bin/virtualenvwrapper.sh
```

5. Source .bashrc file

```
source ~/.bashrc
```

6. Create project folder kai and enter the folder.

7. Create virtual environment

```
mkvirtualenv kai
workon kai
```

8. Synch from git repository

```
git clone https://github.com/Project-Kai/kai-ws.git
```

9. Install application requirements

```
pip3 install --upgrade -r requirements.txt
```

Back to [Home](https://github.com/Project-Kai/kai-ws/wiki).