# Ansible Tips

## 冪等性を保つためによく使う方法
registerモジュールを使って、そのstdoutやrcをwhenで判断させるのが基本  
※以下は、registerでretという変数に値を入れた場合で記述

- ディレクトリやファイルの存在確認
    - statモジュール
        - ``ret.stat.exists == False``
- プロセスの起動確認
    - ps aux | grep [h]oge  ※[]で一文字目を囲うことで、grepのプロセス自体も出てきてしまうことを防げる
        - ``ret.rc != 0``
- パッケージのインストール確認
    - rpm -qa | grep [h]oge
        - ``ret.rc != 0``