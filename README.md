# tds-cast

角色图片、声音与场景参考的版本库。当前目录为 [v001](cast/v001/)，[素材清单](cast/v001/manifest.yml) 只登记经过核验的文件。

## 第一次上传

先确认仓库可见性符合授权范围。公开仓库中的文件对所有人可见。请勿上传个人照片、未获授权的录音、密钥、临时访问链接或完整制作工程。

先准备两张主角透明 PNG。电脑上如已按目录整理，可在仓库根目录选择 **Add file → Upload files**，拖入整个 `cast` 文件夹。提交前检查路径中只有一层 `cast/v001/`。也可以点击下面的角色目录，分别上传对应文件。

| 角色 | 图片目录 | 首张文件名 | 样音目录 |
|---|---|---|---|
| 教授 | [PROF](cast/v001/characters/PROF/) | `front.png` | [PROF](cast/v001/voices/PROF/) |
| 学生 | [XH](cast/v001/characters/XH/) | `front.png` | [XH](cast/v001/voices/XH/) |
| 定位精灵 | [SZ](cast/v001/characters/SZ/) | `icon.png` | [SZ](cast/v001/voices/SZ/) |
| 遥感精灵 | [KK](cast/v001/characters/KK/) | `icon.png` | [KK](cast/v001/voices/KK/) |

两个主角的图片分别放在各自目录，文件同名不会冲突。其余姿势、精灵图标、[场景与画风](cast/v001/style/)按需补充。保留 PNG 的原始分辨率与透明通道。

## 定版与复用

1. 逐文件核对角色、用途、版本、授权和实际内容。用最终文件字节计算 SHA-256，在清单的 `files` 中登记，路径相对于清单所在目录。
2. 声音试听通过后再登记 [声线参数](cast/v001/voices/presets.yml)、[术语读音](cast/v001/voices/lexicon.tsv)和允许分发的短样。图片和声音可以分别验收。
3. 制作时按指定提交号读取需要的已核准文件，核对 SHA-256。目录、说明文档和未登记文件不能当作已验收素材。
4. 锁定后的版本保留。在用素材有变化时另建 `cast/v002/` 并更新清单，在制作品继续按原版本读取。
