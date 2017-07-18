docker相关笔记记录
============
Docker Image
-----------
> 资源主要来源 ：
> https://docs.docker.com/engine/userguide/storagedriver/overlayfs-driver/#configure-docker-with-the-overlay-or-overlay2-storage-driver   


> https://docs.docker.com/engine/userguide/storagedriver/aufs-driver/#example-image-and-container-on-disk-constructs   

* image的本地存储管理：
1. aufs driver   

    /var/lib/docker/aufs/ 中：   

    diff/ :每一层的内容，每一层都存储在不同的子目录中。   

2. overlayfs driver
 