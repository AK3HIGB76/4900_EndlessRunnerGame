# 金币得分 / 通关 改动说明（2026-11-23）

本次改动只涉及「吃金币加分 → 分数显示 → 分数达标通关」这一条功能链，
**没有改动人物移动、扣血、障碍物、相机、关卡地图等其他成员的逻辑**。

## 本次提交包含的 4 个资产

| 资产（相对项目根目录） | 改动内容 |
|---|---|
| `Content/Runner/BP_Coin.uasset` | 新增吃到逻辑：`Event ActorBeginOverlap` → `Cast To BP_AnimeMale` → `AddCoin` → `Destroy Actor`。金币自转沿用原有 Tick 逻辑。 |
| `Content/Runner/Blueprints/BP_RunGameMode.uasset` | 角色前方按三条车道撒金币：`Tick` → `Branch(NextCoinX <= 玩家X + 2000)` → `Spawn Actor from Class (BP_Coin)` ×3（Y = -340 / 0 / 340，Z = 80，Collision Handling Override = Always Spawn）→ `SET NextCoinX = NextCoinX + 1200`。地板延伸沿用原逻辑。 |
| `Content/Runner/Blueprints/BP_AnimeMale.uasset` | `AddCoin` 扩展为：`Add(Score + 1)` → `SET Score` → `Cast To WBP_RunHUD` → `SET DisplayScore` → `Branch(Score >= ScoreGoal)` → True → `Cast To BP_RunGameMode` → `LevelCleared`。新增变量 `DisplayScore`（Integer）。`ScoreGoal` 默认值需设为 30。 |
| `Content/Runner/Blueprints/WBP_RunHUD.uasset` | 新增 `ScoreText` 文本块与 `DisplayScore` 变量，`Text` 属性用绑定函数输出 `Score : {0} / 30`。原有 Speed 显示未改动。 |

## 没有包含的改动（请勿覆盖）

- `Content/Runner/Maps/RunMap.umap` 有保存记录，但本次功能不依赖它，
  为避免覆盖其他成员对关卡摆放的修改，**未包含在本次提交里**。
- `Config/`、`Content/Runner/Materials`、`BP_Obstacle*`、`BP_Car1`、`BP_FloorTile` 均未改动。

## 合并方式（推荐）

```bash
git clone <组里的仓库地址> EndlessRunner_Main
cp -R 金币改动_20261123/Content/ EndlessRunner_Main/
cd EndlessRunner_Main
git add Content/Runner/BP_Coin.uasset \
        Content/Runner/Blueprints/BP_RunGameMode.uasset \
        Content/Runner/Blueprints/BP_AnimeMale.uasset \
        Content/Runner/Blueprints/WBP_RunHUD.uasset
git commit -m "feat: 金币得分显示与分数达标通关（BP_Coin / BP_RunGameMode / BP_AnimeMale / WBP_RunHUD）"
git push
```

> `.uasset` 是二进制资产，**无法自动合并**。如果其他成员也动过 `BP_AnimeMale`
> （例如扣血、移动手感），请先拉取他的最新版本，再把本次这 4 个文件覆盖上去，
> 并在编辑器中确认 `AddCoin` / `DisplayScore` 仍然存在，避免把他的改动冲掉。

## 验收步骤

1. 打开 `EndlessRunner_Main.uproject`（纯蓝图工程，无需编译 C++）。
2. Play：左上角应显示 `Score : 0 / 30`；吃一枚金币变 `1 / 30`。
3. 吃到 30 枚：画面冻结（`LevelCleared` 的 Time Dilation 0.0001 生效）即为通关。
