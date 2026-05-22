
In this document we describe something that begginers need to know (`all the following cammnad run on windows 11`)

1) How can I create virtual environment?
```
python -m venv .venv
```
- `.venv` is your env's name. it's can be anything that you want.

2) How can I activate environment?
```
.venv\Scripts\activate
```

3) How can I install packeges?
```
pip install any_package_that_you_want
```
- For example:
```
pip install numpy scipy pyside6 pyqtgraph ...
```

4) How can I `save dependencies` for recreating my environment on another system?
```
pip freeze > requirements.txt
```
- This commands save all dependencies that your project needs, in `requirements.txt` file.

- On another system, after you creating an environment, you can using the following command and `requirements.txt` file, for recreating your project's dependencies:
```
pip install -r requirements.txt
```

5) How can I `Initialize Git` for tracking my project?

after going to your project directory, run the following command (before it you must installed `git`):
```
git init
```

6) How can I `ignore` some files or folders? 
- Create `.gitignore` : in your project directory that has `git`, you must create `.gitignore` file. for example you can write in .gitignore file the following content or whatever you want:
```
# Virtual environment
.venv/

# Python cache
__pycache__/
*.pyc

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db

# Build
dist/
build/

# Logs
*.log
```

- Why NOT Commit .venv?
    1. huge size
    2. machine-specific
    3. OS-specific
    4. binary incompatibilities
    5. git becomes slow and corrupted

    Professional teams NEVER commit venv folders.

7) If you are using `pydub` module, you must first install `ffmpeg-release-essentials.zip` from [This Site](https://www.gyan.dev/ffmpeg/builds/?utm_source=chatgpt.com). then you must extract it to `C:\ffmpeg` folder. after that you must add `FFmpeg` to `user path` in system.