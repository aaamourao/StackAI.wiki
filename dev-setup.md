# Dev setup
## Before you clone it

First, check if you have the required software on your computer:
* **mysql**
* **virtualenv**
* **p7zip**

There are an installation guide for [Ubuntu](https://github.com/aaamourao/StackAI/wiki/ubuntu_guide) and for [Fedora 22+](https://github.com/aaamourao/StackAI/wiki/fedora_guide).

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
   pip install requirements.txt
```
> For some random reason, in some situations **pip** doesn't find
> the version that satisfies the requirements on *requirements.txt*. It's a known issue,
> and we're working to solve that. __The recommended workaround is to install item
> by item manually__

## Next steps

- [x] Create *MySQL* database
- [ ] Load data into the database
- [ ] Run development server
- [ ] Training
- [ ] Validation
