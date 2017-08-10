### download repository from git:
`git clone https://github.com/cornell-medium/django-backend>`

### Update the static submodule:
` git submodule update --init --recursive`

### set up virtual environment
install virtualenv:  

* `pip install virtualenv`  

create virtualenv in medium repository:  

* `cd path/to/medium/backend`
* `virtualenv venv`  

activate virtual environment:  

* `source venv/bin/activate`  

install dependencies into your virtual environment 
 
* `pip install -r requirements.txt`  

### run web app in debug mode:
`./manage.py runserver`  

you can now visit your local medium site by typing localhost:8000 into your browser