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


2. overlayfs driver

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

