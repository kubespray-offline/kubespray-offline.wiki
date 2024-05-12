## 修正するもの

Kubespray に合わせるもの

* KUBESPRAY_VERSION
  - config.sh, target-scripts/config.sh の２つ
* target-scripts/install-containerd.sh
  - runc, containerd, nerdctl, cni の各バージョンを修正 (Kubespray に合わせる)
  - [roles/kubespray-defaults/defaults/main/download.yml](https://github.com/kubernetes-sigs/kubespray/blob/master/roles/kubespray-defaults/defaults/main/download.yml) を参照
* install-nerdctl.sh
  - nerdctl のバージョンを修正
* requirements.txt
  - kubespray に合わせる
* ChangeLog.md

その他、必要に応じて変更するもの

* imagelists/images.txt
  - 変更する場合は target-scripts の　start-*.sh も変更必要
* pkglist/*


