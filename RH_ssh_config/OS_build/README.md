Ansible Role: OS-RHEL9/RH_ssh_config/OS_build
=======================================================
# Description
本ロールは、RHEL9に関するsshクライアント接続設定についての情報の設定を行います。

# Supports
- 管理マシン(Ansibleサーバ)
  * Linux系OS（AlmaLinux8.10）
  * Ansible バージョン 2.18.0 以上 (動作確認バージョン [core 2.18.1])
  * Python バージョン 3.12以上  (動作確認バージョン 3.12.1)
- 管理対象マシン
  * RHEL9

# Requirements
- 管理マシン(Ansibleサーバ)
  * Ansibleサーバは管理対象マシンへssh接続できる必要があります。
- 管理対象マシン
  * RHEL9

# Dependencies

本ロールでは、他のロールは必要ありません。
ただし、本READMEに書かれている「エビデンスを取得する場合」の手順を行う場合は、
OS-RHEL9/RH_ssh_config/OS_gatheringロールを利用します。

# Role Variables

本ロールで指定できる変数値について説明します。

## Mandatory Variables

ロール利用時に以下の変数値を指定する必要があります。

| Name | Description | 
| ---- | ----------- | 
| `VAR_RH_ssh_config` | | 
| `- file` | コピー元ファイルssh_configの情報（ファイル名前またはパス付けファイル名前） | 
| &nbsp;&nbsp;&nbsp;&nbsp;`path` | ファイルパス /etc/ssh/ssh_config |
| &nbsp;&nbsp;&nbsp;&nbsp;`text` | ssh_configファイルの内容 | 

### Example
~~~
VAR_RH_ssh_config:
- file: ssh_config
  path: /etc/ssh/ssh_config
  text:
  - "#\t$OpenBSD: ssh_config,v 1.30 2016/02/20 23:06:23 sobrado Exp $"
  - ''
  - '# This is the ssh client system-wide configuration file.  See'
  - '# ssh_config(5) for more information.  This file provides defaults for'
  - '# users, and the values can be changed in per-user configuration files'
  ・・・
~~~

~~~
ssh_configファイルの内容：
#\t$OpenBSD: ssh_config,v 1.30 2016/02/20 23:06:23 sobrado Exp $

# This is the ssh client system-wide configuration file.  See
# ssh_config(5) for more information.  This file provides defaults for
# users, and the values can be changed in per-user configuration files
・・・
~~~


## Optional Variables

特にありません。

# Usage

1. 本ロールを用いたPlaybookを作成します。
2. 変数を必要に応じて設定します。
3. Playbookを実行します。

# Example Playbook

## ■エビデンスを取得しない場合の呼び出す方法

本ロールを"roles"ディレクトリに配置して、以下のようなPlaybookを作成してください。

- フォルダ構成

~~~
 - playbook/
    │── roles/
    │    └── OS-RHEL9
    │         └── RH_ssh_config/
    │              └── OS_build/
    │                   │── files/
    │                   │      ssh_config
    │                   │── tasks/
    │                   │      build_flat.yml
    │                   │      main.yml
    │                   │── templates/
    │                   │      flat_template
    │                   └─ README.md
    └─ master_playbook.yml
~~~

- マスターPlaybook サンプル[master_playbook.yml]

~~~
#master_playbook.yml
---
- hosts: all
  gather_facts: true
  roles:
    - role: OS-RHEL9/RH_ssh_config/OS_build
      VAR_RH_ssh_config:
      - file: ssh_config
        path: /etc/ssh/ssh_config
        text:
        - "#\t$OpenBSD: ssh_config,v 1.30 2016/02/20 23:06:23 sobrado Exp $"
        - ''
        - '# This is the ssh client system-wide configuration file.  See'
        - '# ssh_config(5) for more information.  This file provides defaults for'
        - '# users, and the values can be changed in per-user configuration files'
        ・・・
  strategy: free
~~~

- Running Playbook

~~~
> ansible-playbook master_playbook.yml
~~~

## ■エビデンスを取得する場合の呼び出す方法

エビデンスを収集する場合、以下のようなエビデンス収集用のPlaybookを作成してください。  

- マスターPlaybook サンプル[master_playbook.yml]

~~~
#master_playbook.yml
---
- hosts: all
  gather_facts: true
  roles:
    - role: OS-RHEL9/RH_ssh_config/OS_build
      VAR_RH_ssh_config:
      - file: ssh_config
        path: /etc/ssh/ssh_config
        text:
        - "#\t$OpenBSD: ssh_config,v 1.30 2016/02/20 23:06:23 sobrado Exp $"
        - ''
        - '# This is the ssh client system-wide configuration file.  See'
        - '# ssh_config(5) for more information.  This file provides defaults for'
        - '# users, and the values can be changed in per-user configuration files'
        ・・・
  strategy: free

- hosts: all
  gather_facts: true
  roles:
    - role: OS-RHEL9/RH_ssh_config/OS_gathering
  strategy: free
~~~

- エビデンス収集結果一覧

エビデンス収集結果は、以下のように格納されます。
エビデンス収集結果の詳細は、OS_gatheringロールを確認してください。

~~~
#エビデンス構成
 - playbook/
    │── _gathered_data/
    │    └── 管理対象マシンホスト名 or IPアドレス/
    │         └── OS/
    │              └── RH_ssh_config/
    │                   │── command/
    │                   │      ・・・
    │                   └── file/
    │                          ・・・
    └── _parameters/
            └── 管理対象マシンホスト名 or IPアドレス/
                 └── OS/
                        RH_ssh_config.yml
~~~

# Remarks
-------
パラメータfileが下記のいずれかを満たす場合、設定したtextの内容を書き換えます。
- 定義されていません
- 値に何も設定しません
- 設定値が""（空値)です。

上記以外の場合、パラメータfileに有効な値(※指定した内容の有効性はユーザーが保証する必要)であれば、下記の通りに処理します。
- fileに指定した内容がファイル名前または相対パス付けのファイル名前であるとき、filesの配下に対応するファイルを指定されるパスにコピーします。
- fileに指定した内容が絶対パス付けのファイル名前であるとき、指定したファイルを指定されるパスにコピーします。

# License
-------

# Copyright
---------
Copyright (c) 2025 NEC Corporation

# Author Information
------------------
NEC Corporation
