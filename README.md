# 园区上联切换的过渡容量与真实转发

这里的设备、合作方及业务记录均为合成资料。两份记录分别从同一清册开始，可独立读取。记录包含申请、通知及实际观察，申请可能未获准。

## 资料字段

`records/inventory.json` 是初始清册。两份 `.jsonl` 文件均以每行一个 JSON 对象保存观察。`at` 是记录进入值班侧的演练秒，同一秒按原文件顺序。`kind` 标识记录类别。另有字段时，业务发生时间由记录自身给出。

links 按方向给出可用速率和故障域，routes 是出站及进站实际经过的线路序列。min_rate 是应用能够接受的最低速率，ordered 指同一业务不得越过已发而未排空的凭据。apply 表示各段实际开始或结束转发，send 只表示入口要求。delivery 由模拟接收端发出。

## 运行

在仓库根目录使用 Python 3.11 标准库。

```sh
python3 source_reader.py records/shift.jsonl
python3 source_reader.py records/comparison.jsonl
python3 -m unittest discover -s tests -v
```

读取工具按记录到达顺序显示原始资料，`--kind` 可按类别筛选。
