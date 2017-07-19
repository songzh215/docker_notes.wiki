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



2. overlayfs driver

 