# package.boxのサイズをダイエット

以下のコマンドを実行。  

```bash
$ su -
$ umount /vagrant
$ yum clean all
$ dd if=/dev/zero of=/EMPTY bs=1M
$ rm -f /EMPTY
$ find /var/log -type -f | while read f; do echo -ne ‘’ > $f; done
$ rm ~/.bash_history
```

【参考】  
http://blogged.e2esound.com/2014/05/29/compress_vagrant_box/

