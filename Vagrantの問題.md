## 以下の環境にてVagrantが正常起動しない場合の対策

※現在(2020年9月)では、Vagrantはv2系、Virtualboxはv6系に進化しています。当ページの情報はすでに古くなっていますが、問題が解決しているかどうか確認がとれてないので、念のため残しておきます。

vagrant 1.8.5  
virtualbox 5.0.26  
vagrant-omnibus (1.5.0)  
vagrant-share (1.1.5, system)  
vagrant-vbguest (0.13.0)

    vagrant plugin install vagrant-vbguest
    vagrant up
    vagrant ssh
    sudo yum -y update kernel
    exit
    vagrant reload