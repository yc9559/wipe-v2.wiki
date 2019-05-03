支持骁龙660，835，820，821@2.0g，821@2.1g，821@2.3g，650/652/653，636，625  

更新日志：  
1. 如你所见，支持了更多的高通系SOC，三星猎户座尚未支持  
2. 全新的脚本，功能更强，同时向下兼容原有的powercfg接口  

脚本支持的参数：  
- `[powersave|balance|performance|fast]` 以前powercfg的4种模式切换
- `debug` 根据当前已应用的性能模式，自动检查参数设置
- `level [0-6]` 切换到内置的第0-6种性能配置，共7种
- `restore` 还原参数到开机后首次运行该脚本时备份的参数
- `perfd [disable|enable]` 永久禁用/恢复Perfd(Performance boost config以及温控请使用第三方工具处理)

脚本使用案例：
1. `sh /data/powercfg.sh` 执行默认操作，等效于`sh /data/powercfg.sh balance` 切换到均衡模式
2. `sh /data/powercfg.sh debug` 执行当前性能配置的参数自检，显示与应用失败的参数
3. `sh /data/powercfg.sh restore` 还原到powercfg在开机后首次执行时备份的参数，方便参数对比测试
4. `sh /data/powercfg.sh level 0` 切换到性能配置0，也就是低延迟模式
5. `sh /data/powercfg.sh level 6` 切换到性能配置6，其中续航最长的模式，可能卡顿情况比较严重
6. `sh /data/powercfg.sh perfd disable` 永久禁用Perfd，防止触摸时强制提升频率以及冲突导致满负载

性能配置与以前powercfg的4种模式的对应关系：  
- 0 -> fast 低延迟
- 1 -> performance 费电
- 3 -> balance 均衡
- 5 -> powersave 卡顿

相比Project WIPE v1：  
1. 支持WALT HMP参数模拟
2. 支持input boost参数模拟
3. 全频率档位支持及可变参数序列长度
4. 毫秒级的负载序列和渲染的性能需求，来自systrace
5. 改进的续航和性能评分函数
6. 启发式优化算法使用NSGA-III
7. 同样的任务量和硬件条件下，优化执行效率提升~450%

获取源码，执行`git clone https://github.com/yc9559/wipe-v2`  

下载见：https://github.com/yc9559/wipe-v2/releases/tag/0.1.190503-dev  