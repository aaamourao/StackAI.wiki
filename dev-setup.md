# Dev setup
## Before you clone it

First, check if you have the required software on your computer:
* **mysql**
* **virtualenv**
* **p7zip**
* **libxml2-devel**
* **libxslt-devel**

There are an installation guide for [Fedora 22+](https://github.com/aaamourao/StackAI/wiki/fedora_guide) and for [Ubuntu](https://github.com/aaamourao/StackAI/wiki/ubuntu_guide).

## Clone and download requirements

Clone our repo:

```
    git clone https://github.com/aaamourao/StackAI.git
```

Create a virtual enviroment:

```
    cd StackAI
    virtualenv --distribute venv
    source <path-to-ur-workspace>/venv/bin/activate
```
> **.gitignore** file is set to ignore *venv* directory.
> If you want, for any reason, to use other name, remember to add its name
> to **.gitignore** before commiting.

Install python requirements:

```
   pip install -r requirements.txt
```
> For some random reason, in some situations **pip** doesn't find
> the version that satisfies the requirements on *requirements.txt*. It's a known issue,
> and we're working to solve that. __The recommended workaround is to install item
> by item manually__

## Download StackExchange data dump

Download [StackExchange Data Dump](https://archive.org/details/stackexchange) from its official repository. You need to uncompress it and move its content to your root project folder.
```
mv stackexchange/ <path-to-your-workspace>/stackexchange/
```

## Create database
Execute the following commands on your project path
```
cd <path-to-your-workspace>/src
python manage.py createDataBase
```
Type the required passwords, and then run the following command for creating the tables
```
python manage.py migrate
```

You can type the following command for more information

> under development ...
>
> Help is incomplete

```
python manage.py help createDataBase
```
## Load data into database
Execute the following command (it can take hours):

> under development ...
>
> The command only loads Vote table

```
python manage.py loadDataBase
```

You can type the following command for more information

> under development ...
>
> Help is incomplete

```
python manage.py help loadDataBase
```

### Hint

For more information about implemented django commands type

```
python manage.py help
```

## Next steps

- [x] Create *MySQL* database
- [x] Load data into the database
- [ ] Run development server
- [ ] Training
- [ ] Validation
