# 八贤王·绘本 Codex 动画宠物

以八贤王为原型的国风工笔绘本风 Codex 桌面宠物。角色保留黑帽红珠、整齐胡须、深蓝金纹马甲、象牙白长袍与黑靴等标志性元素，并提供完整的 v2 动画精灵表。

![八贤王动作联系表](contact-sheet-extended.png)

## 动作预览

| 待机 | 挥手 | 行走 |
| --- | --- | --- |
| ![待机](previews/idle.gif) | ![挥手](previews/waving.gif) | ![行走](previews/running.gif) |

项目包含九种标准动画状态：`idle`、`running-right`、`running-left`、`waving`、`jumping`、`failed`、`waiting`、`running` 和 `review`。

## 文件说明

```text
.
├─ pet.json                    # Codex 宠物配置
├─ spritesheet.webp            # v2 动画精灵表
├─ previews/                   # 九种动作 GIF 预览
├─ character-master.png        # 角色主视觉
├─ contact-sheet-extended.png  # 动作联系表
└─ look-directions.png         # 方向观察图
```

## 安装到 Codex

1. 下载或克隆本仓库。
2. 在 Codex 宠物目录中创建 `baxianwang-painterly` 文件夹。
3. 将 `pet.json` 和 `spritesheet.webp` 复制到该文件夹。
4. 重新启动或刷新 Codex，然后选择“八贤王·绘本”。

Windows 默认安装位置：

```text
%USERPROFILE%\.codex\pets\baxianwang-painterly\
```

项目地址：[github.com/liurijin123/baxianwang-painterly](https://github.com/liurijin123/baxianwang-painterly)

## 许可

本项目采用 [MIT License](LICENSE)。
