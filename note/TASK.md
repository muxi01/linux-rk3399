
# 任务：
- 在linux驱动中适配一下RK3399搜狗翻译宝的相机驱动

# 交叉编译环境描述：
- 交叉编译工具链路径： /home/xialixin/workspace/toolchain/arm64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu
- 交叉编译工具链前缀： aarch64-none-linux-gnu-
- 拉起环境的方法：   source  arm64-env.sh  

# 原生安卓系统中camera配置信息
- 原生安卓系统中camera配置： note/camera-info

# 当前系统中的设备树
- 设备树路径：arch/arm64/boot/dts/rockchip/rk3399-firefly-sogou.dts
- 重点提示，当前设备树中相机的驱动配置是错误的




