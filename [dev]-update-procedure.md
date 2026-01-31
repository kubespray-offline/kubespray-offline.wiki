## 修正するもの

Kubespray に合わせるもの

* target-scripts/config.sh
  - KUBESPRAY_VERSION
  - runc, containerd, nerdctl, cni の各バージョンを修正 (Kubespray に合わせる)
    - [roles/kubespray_defaults/vars/main/checksums.yml](https://github.com/kubernetes-sigs/kubespray/blob/master/roles/kubespray_defaults/vars/main/checksums.yml) を参照
* requirements.txt
  - kubespray に合わせる
* ChangeLog.md

その他、必要に応じて変更するもの

* imagelists/images.txt
  - 変更する場合は target-scripts の config.sh (start-*.sh から読み込まれる) も変更必要
* pkglist/*


