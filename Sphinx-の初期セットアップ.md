どの OS で どの Python を使うかをまず決めます。

# Windows10 + Python-3.10 編

Winodws の公式Pythonをインストールすると `System32` とかパスの通った場所に `py.exe` が入ります。

```
venv$ py -m pip install -r requirements.txt
```

`PYTHON_INSTALL\Scripts` に sphinx とかが入ります。

# Windows10 + Python-3.10 + venv 編

`powershell`

```
ps1$ py -m venv .venv
ps1$ .venv/Scripts/Activate.ps1 # Windows版は .venv/Scripts に実行ファイルが入ります。
venv$ pip install -r requirements.txt
```

# Unix系 + Python-3 + venv 編

`bash`

```
$ python -m venv .venv
$ source .venv/bin/activate # Windows以外は .venv/bin に実行ファイルが入ります。
venv$ pip install -r requirements.txt
```
