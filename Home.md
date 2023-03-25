# Pyenv + venv で環境構築

## Pyenvインストール
管理者権限でPowerShell起動し以下を実行。
```
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
```

## PyenvでPythonインストール
バージョン一覧を取得
```
pyenv install --list
```

特定バージョンをインストール(e.g. 3.10.10)
```
pyenv install 3.10.10
```

## Pyenv環境切り替え
```
pyenv local 3.10.10
python -m venv .venv
.\.venv\Scripts\activate
```