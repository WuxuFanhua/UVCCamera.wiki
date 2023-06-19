Welcome to the UVCCamera wiki!


解决UVCCamera项目报错:could not open camera:err=-1

解决方案
方案1. 修改NDK版本
将项目根目录的local.properties文件中的ndk.dir 路径改为14c, ndk下载路径为: [https://developer.android.com/ndk/downloads/older_releases.html](https://links.jianshu.com/go?to=https%3A%2F%2Fdeveloper.android.com%2Fndk%2Fdownloads%2Folder_releases.html)

方案2. 将编译器改为GCC
取消libuvccamera / src / main / jni / Application.mk 文件中的注解NDK_TOOLCHAIN_VERSION := 4.9