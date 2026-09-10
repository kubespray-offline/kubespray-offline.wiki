# Python versions

[Ansible support matrix](https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html#ansible-core-support-matrix)

Kubespray 2.27.0 -> ansible 9.13.0 -> ansible-core 2.16.14 -> Python 3.10 - 3.12

方針: 現時点では、Ubuntu 24.04 のみ Python 3.12 を使い、その他はすべて Python 3.11 を使う

* 全部 3.12 にあげてもいいのだが、Ubuntu 22.04 だけ ppa 追加が必要になるので、3.11 サポートが切られるまではまだいいかな。。。
  - ansible-core 2.18 は python 3.11-3.13 までサポートされている。EOL は 2026/5
  - ansible-core 2.19 も python 3.11-3.13 、 EOL は 2026/11
  - ansible-core 2.20 から python 3.12-3.14 となり、 **Python 3.11 が切られる**
* Kubespray は比較的古い(EOL にならないぎりぎり)の Ansible を使っている。ので、最新 Ansible まで追従しなくてもよい。

## RHEL / AlmaLinux / RockyLinux

Python 3 はいくつかバージョンがある

* 8.x
  - python3 => 3.6
  - 存在する Python パッケージ (EPELなし)
    - python36
    - python38
    - python39
    - python3.11 => これを使う
    - python3.12
* 9.x
  - python3 => 3.9
  - 存在する Python パッケージ (EPELなし)
    - python3.11 => これを使う
    - python3.12
* 10.x
  - python3 => 3.12
  - 存在する Python パッケージ
    - python3.9
    - python3.11
    - python3.12
    - python3.13

## Ubuntu

* 20.04 => EOL になったので捨てていい
  - python3 => 3.8
  - 存在する Python バージョン
    - 3.8
    - 3.9
  - [ppa:deadsnakes/ppa](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa)使用時
    - 3.5～3.7
    - 3.10
    - 3.11 => これを使う
    - 3.12
    - 3.13
  - 注: Ubuntu 20.04 自体、EOL が 2025/4/2 なのでそろそろ切るか？ 
* 22.04
  - python3 => 3.10
  - 存在する Python バージョン
    - 3.10
    - 3.11 => これを使う
  - [ppa:deadsnakes/ppa](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa)使用時
    - 3.7～3.9
    - 3.11
    - 3.12
    - 3.13
* 24.04
  - python3 => 3.12
  - 存在する Python バージョン
    - 3.12 => これを使う
    - 3.13
  - [ppa:deadsnakes/ppa](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa)使用時
    - 3.7～3.11
    - 3.13
* 26.04
  - python3 => 3.14

## Python バージョンを上げる場合

以下の箇所の修正が必要

* target-scripts/pyver.sh
  - Python バージョンの選択ロジック
* pkglist/*
  - オフラインインストール用の python パッケージ

以下は必要に応じて

* prepare-pkgs.sh
  - preprare node への python インストール
  - Ubuntu ppa 追加などの処理がある
* target-scripts/setup-py.sh
  - target node への python オフラインインストール
  - このファイルは普通変更は不要なはずだが、念の為



