# ARK JX MODS

> 方舟生存进化（ARK: Survival Evolved / ARK 1.0）JX 系列模组 —— 开源项目

**引擎版本 / Engine Version**

```
Unreal Engine 4  （uasset Header: LegacyFileVersion = -3, FileVersionUE4 = 404）
```

> ⚠️ 本仓库为 **ARK 1.0（Survival Evolved，UE4）** 的模组源文件，
> 不能直接用于 ARK 1.5（Survival Ascended，UE5）。

**作者 / Authors**

- 宇宙无敌超级北
- 古城
- 酒吞

**仓库 / Repository**

https://github.com/yzwdcjb/ARK_JX_MODS

---

## 下载 / 克隆

```bat
git clone --depth 1 https://github.com/yzwdcjb/ARK_JX_MODS.git
```

完整说明（含加速、分卷合并、校验）：[如何获取.md](如何获取.md)

---

## 项目说明

本仓库收录 JX 系列方舟模组的完整源文件（Unreal Engine .uasset / .umap），
包括模型、材质、贴图、动画、UI、地图与蓝图资源。

| 目录 | 内容 | 大小 |
|---|---|---|
| `JX_Bb01/` | 恐龙、地图、BGM、蓝图 | ~9.5 GB |
| `JX_GC_01/` | 角色、模型、材质 | ~1.7 GB |
| `JX_GC_UI/` | UI 贴图与界面资源 | ~46 MB |

---

## 许可 / License

本项目采用 **AGPL-3.0 + 附加条款**，详见 [LICENSE](LICENSE)。

### 你可以

- ✅ 免费下载、使用
- ✅ 修改、二次创作
- ✅ 转载、分享（必须保留原作者署名和本仓库地址）
- ✅ 用于私人服务器

### 你不可以

- ❌ **转售**（包括打包出售、付费下载、会员专属）
- ❌ 出租、用于任何商业盈利活动
- ❌ 删除或修改作者信息
- ❌ 闭源分发修改版

**违反上述条款即构成侵权。**

---

## 为什么这是"开源"而不是"免费资源"

如果你是从别处下载到这些文件（网盘、整合包、QQ 群），请注意：

1. **原始出处只有这一个仓库**
   https://github.com/yzwdcjb/ARK_JX_MODS

2. **文件里带有作者署名**
   所有 `.uasset` 资源的元数据中记录了作者信息

3. **Mod 内嵌版权说明**
   打包后的 Mod 在游戏内描述中显示作者与仓库地址

4. **任何删除署名的转发都是侵权**
   如果你看到的版本没有作者信息，说明它被二次篡改过

---

## 分卷文件说明

由于 GitHub 单文件 100 MB 限制，以下文件被切成两段：

```
JX_Bb01/JX_Bb01/maps/1.uasset        原始 102.3 MB
  ├─ 1.uasset.part1                  51.1 MB
  └─ 1.uasset.part2                  51.1 MB
```

**合并方法（Windows）：**

```bat
copy /b 1.uasset.part1 + 1.uasset.part2 1.uasset
```

**合并方法（Linux / macOS）：**

```bash
cat 1.uasset.part1 1.uasset.part2 > 1.uasset
```

**SHA256 校验值：**

```
2BA5818D5DC1BEA5BE60807C7D122F4F12BF9DEB8F0075ABBF31D0908031EAA4
```

合并后哈希必须与原始一致，否则文件损坏。

## 如何验证来源

```bash
# 克隆官方仓库
git clone https://github.com/yzwdcjb/ARK_JX_MODS.git

# 查看提交历史（确认作者）
git log --format="%an <%ae> %s"
```

对比文件哈希：

```bash
# Windows
certutil -hashfile JX_GC_UI\xxx.uasset SHA256
```

如果哈希和本仓库不一致，说明文件被修改过。

---

## 贡献

欢迎提交 Issue 和 Pull Request。

提交代码即表示你同意以相同许可（AGPL-3.0 + 附加条款）发布你的贡献。

---

## 免责声明

本项目按"现状"提供，不提供任何明示或暗示的担保。
使用本项目造成的任何后果由使用者自行承担。

方舟生存飞升（ARK: Survival Ascended）是 Studio Wildcard 的商标，
本项目与 Studio Wildcard 无隶属关系。

---

## 联系

- GitHub Issues: https://github.com/yzwdcjb/ARK_JX_MODS/issues
- 仓库维护者: yzwdcjb