docker相关笔记记录
============
Docker Image
-----------
> 资源主要来源 ：
> https://docs.docker.com/engine/userguide/storagedriver/overlayfs-driver/#configure-docker-with-the-overlay-or-overlay2-storage-driver   


> https://docs.docker.com/engine/userguide/storagedriver/aufs-driver/#example-image-and-container-on-disk-constructs   

* image的本地存储管理：
1. aufs driver   

    **/var/lib/docker/aufs/ 中：**

    diff/ :每一层的内容，每一层都存储在不同的子目录中。  
    layers/: 存储了可写的容器层的父层的metadata。  
    mnt/: 联合文件系统的挂载点。  

    **容器是如何通过aufs读的？ 三种情况**  
    读容器层不存在的文件。存储驱动从lower layers中查找（从读写层的下一层开始查找），从找到的那层读取文件。  
    读只存在于容器层中的文件，则直接从该层读取。  
    读存在于容器层也存在于镜像层的文件，文件会从容器层读取，容器层的文件将会隐藏镜像层文件。  
    
    **容器是如何通过aufs写的？ 三种情况** 
    如果第一次写时，文件不存在在容器中（upper layer），aufs驱动会将文件从镜像层拷贝到容器读写层，后续的写都会写入容器层。  
    aufs工作在文件层而非块层，因此拷贝时需要拷贝完整的文件，仅仅修改一个文件的一小部分仍需拷贝整个文件到容器层，但拷贝仅仅发生在第一次写文件时。  

    **删除文件**  
    删除文件时，会在容器层写一个whiteout文件，使得镜像层的文件不可用。目录也是一样。  
    
    **重命名一个目录**   
    目录的重命名rename(2)并不完整支持，会返回EXDEV错误。cross-device link not supported。（空目录可以 待确认）


2. overlayfs2 driver

 > If you use OverlayFS, use the overlay2 driver rather than the overlay driver, because it is more efficient in terms of inode utilization.  

    overlayfs，底层 lowerdir，上层upperdir，通过merged提供统一视图。  
    overlayfs只能使用单层，因此如果镜像由多层构成，就需要通过硬链来将多层合成一层。  
    >  the overlay2 driver natively supports up to 128 lower OverlayFS layers.  


    **镜像与容器在磁盘上是怎样存储的呢？**  

```
root@zac-PC:/var/lib# docker  pull ubuntu:latest
latest: Pulling from library/ubuntu
75c416ea735c: Pull complete
c6ff40b6d658: Pull complete
a7050fc1f338: Pull complete
f0ffb5cf6ba9: Pull complete
be232718519c: Pull complete
```  

下载了包含五层的镜像。

```
root@zac-PC:/# ls /var/lib/docker/overlay2/
167b4f157a3d07a098b895ec685cb360a9ed8051cd4620c452333c382071302c
54200e7b265139d084ae9bdfa28f1e6547277e3644e2cd433c0e933635f17edf
7d276fcfc3bf3a1d2abc05bf0cbc028c630b7040701cec49e897aa2b4b42898d
9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89
9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89-init
bf5c73cd6e95981c85ec5d97445c4ccd23a5453d1fbc6a425bd6a5a70049c89c
ca4f3c759956ab991b34ac4e70dcaa8212e5402ef4c8ef81576b2848507c0228
l
```  
其中l中包含简写的层标识符，为软链：
```
root@zac-PC:/# ll /var/lib/docker/overlay2/l/
总用量 36
drwx------  2 root root 4096  7月  2 22:18 ./
drwx------ 10 root root 4096  7月  2 22:18 ../
lrwxrwxrwx  1 root root   72  7月  2 22:18 2AKS3HGUDGEC53C2LCR4IHDBMJ -> ../9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89/diff/
lrwxrwxrwx  1 root root   77  7月  2 22:18 A7MWJS6OFCUZDTQMUPTEQWL3KU -> ../9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89-init/diff/
lrwxrwxrwx  1 root root   72  7月  2 22:15 EVDXQDQPE5TPYUU3P3IMC2DMOM -> ../54200e7b265139d084ae9bdfa28f1e6547277e3644e2cd433c0e933635f17edf/diff/
lrwxrwxrwx  1 root root   72  7月  2 22:15 FR6FEZ3TL3CZIAPCUFPYGUTE2L -> ../167b4f157a3d07a098b895ec685cb360a9ed8051cd4620c452333c382071302c/diff/
lrwxrwxrwx  1 root root   72  7月  2 22:15 OLN7UVXXC2FHWBAZWMRIV6CPBL -> ../7d276fcfc3bf3a1d2abc05bf0cbc028c630b7040701cec49e897aa2b4b42898d/diff/
lrwxrwxrwx  1 root root   72  7月  2 22:15 PYROPCL4673WVBJ3U3UQHPDONZ -> ../bf5c73cd6e95981c85ec5d97445c4ccd23a5453d1fbc6a425bd6a5a70049c89c/diff/
lrwxrwxrwx  1 root root   72  7月  2 22:15 WF5ALYZH2AXFZNU4EGHKJ3ODQ2 -> ../ca4f3c759956ab991b34ac4e70dcaa8212e5402ef4c8ef81576b2848507c0228/diff/
```  
lowest层包含了一个link，里边包含了简写的层标识符（如l目录下的标识符），以及包含层内容的diff目录：  

```
root@zac-PC:/# ll /var/lib/docker/overlay2/ca4f3c759956ab991b34ac4e70dcaa8212e5402ef4c8ef81576b2848507c0228/
总用量 16
drwx------  3 root root 4096  7月  2 22:15 ./
drwx------ 10 root root 4096  7月  2 22:18 ../
drwxr-xr-x 21 root root 4096  7月  2 22:15 diff/
-rw-r--r--  1 root root   26  7月  2 22:15 link
```  

```
root@zac-PC:/# cat /var/lib/docker/overlay2/ca4f3c759956ab991b34ac4e70dcaa8212e5402ef4c8ef81576b2848507c0228/link
WF5ALYZH2AXFZNU4EGHKJ3ODQ2
```  
```
WF5ALYZH2AXFZNU4EGHKJ3ODQ2root@zac-PC:/# ll /var/lib/docker/overlay2/ca4f3c759956ab991b34ac4e70dcaa8212e5402ef4c8ef总用量 848507c0228/diff//
drwxr-xr-x 21 root root 4096  7月  2 22:15 ./
drwx------  3 root root 4096  7月  2 22:15 ../
drwxr-xr-x  2 root root 4096  6月 20 04:24 bin/
drwxr-xr-x  2 root root 4096  4月 13  2016 boot/
drwxr-xr-x  4 root root 4096  6月 20 04:23 dev/
drwxr-xr-x 42 root root 4096  6月 20 04:24 etc/
drwxr-xr-x  2 root root 4096  4月 13  2016 home/
drwxr-xr-x  8 root root 4096  9月 13  2015 lib/
drwxr-xr-x  2 root root 4096  6月 20 04:23 lib64/
drwxr-xr-x  2 root root 4096  6月 20 04:23 media/
drwxr-xr-x  2 root root 4096  6月 20 04:23 mnt/
drwxr-xr-x  2 root root 4096  6月 20 04:23 opt/
drwxr-xr-x  2 root root 4096  4月 13  2016 proc/
drwx------  2 root root 4096  6月 20 04:24 root/
drwxr-xr-x  5 root root 4096  6月 20 04:23 run/
drwxr-xr-x  2 root root 4096  6月 20 04:24 sbin/
drwxr-xr-x  2 root root 4096  6月 20 04:23 srv/
drwxr-xr-x  2 root root 4096  2月  5  2016 sys/
drwxrwxrwt  2 root root 4096  6月 20 04:24 tmp/
drwxr-xr-x 10 root root 4096  6月 20 04:23 usr/
drwxr-xr-x 11 root root 4096  6月 20 04:24 var/   
```  
倒数第二层以及其上层，均包含一个Lower文件，包含的内容为指向下层的文件标识符。  
```
root@zac-PC:/# cat /var/lib/docker/overlay2/bf5c73cd6e95981c85ec5d97445c4ccd23a5453d1fbc6a425bd6a5a70049c89c/lower  
l/WF5ALYZH2AXFZNU4EGHKJ3ODQ2
```  
bf5c73cd6e95981层（倒数第二层）的下层是l/WF5ALYZH2AXFZNU4EGHKJ3ODQ2， 对照/var/lib/docker/overlay2/l/下的软链，为ca4f3c759956ab991b34ac4e70dcaa8212e5402ef4c8ef81576b2848507c0228层。  
注意：每一层的lower文件都包含下面几层的层标识符的所有内容：  
如，9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89为最上层，其lower文件中依次包含了下面层所有的层标识符：  
```
root@zac-PC:/# cat /var/lib/docker/overlay2/9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89/lower l/A7MWJS6OFCUZDTQMUPTEQWL3KU:l/OLN7UVXXC2FHWBAZWMRIV6CPBL:l/FR6FEZ3TL3CZIAPCUFPYGUTE2L:l/EVDXQDQPE5TPYUU3P3IMC2DMOM:l/PYROPCL4673WVBJ3U3UQHPDONZ:l/WF5ALYZH2AXFZNU4EGHKJ3ODQ2
```

倒数第二层以及其上层，与最底层一样，有个diff目录，其中存储了该层的内容。merged目录为挂载点的最上层（需要确认下）？？？work目录被overlayfs目录内部使用。  
```
overlay /var/lib/docker/overlay2/9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89/merged overlay rw,relatime,lowerdir=l/A7MWJS6OFCUZDTQMUPTEQWL3KU:l/OLN7UVXXC2FHWBAZWMRIV6CPBL:l/FR6FEZ3TL3CZIAPCUFPYGUTE2L:l/EVDXQDQPE5TPYUU3P3IMC2DMOM:l/PYROPCL4673WVBJ3U3UQHPDONZ:l/WF5ALYZH2AXFZNU4EGHKJ3ODQ2,upperdir=9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89/diff,workdir=9fd716163300ed5a17c8471c8b2bcccd8ca95dae92605654d4199691c860ae89/work 0 0
```   

**overlay驱动是如何工作的？**  
overlay文件系统将机器上的两个目录组合成单个目录。  
![docker镜像层次](https://docs.docker.com/engine/userguide/storagedriver/images/overlay_constructs.jpg)  
overlayfs只支持两层，因此镜像的上层通过硬链来指向共享的低层。创建container，overlay驱动结合镜像的顶层与一个新的目录作为容器的层。

matrix 支持docker image 我们使用的是overlay来存储镜像层的。