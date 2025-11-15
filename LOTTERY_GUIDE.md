# NFT 抽奖功能使用指南

本指南详细说明如何使用新增的 NFT 抽奖功能。

## 功能概述

该模块增加了以下抽奖相关功能：
1. **用户账号注册** - 用户注册以参与抽奖
2. **抽奖活动管理** - 创建和管理抽奖活动
3. **抽奖执行** - 从参与者中选出中奖者
4. **NFT 奖励分配** - 中奖用户领取 NFT 奖励

---

## 详细使用步骤

### 第一步：用户账号注册

在参与抽奖之前，用户需要先注册账户。

**函数签名：**
```move
entry public fun register_user(user: &signer)
```

**使用示例（Aptos CLI）：**
```bash
aptos move run \
  --function-id 'default::my_first_nft::register_user' \
  --profile default
```

**事件触发：**
- `UserRegisteredEvent`: 记录用户地址和注册时间

**错误处理：**
- `ERROR_ALREADY_REGISTERED`: 用户已注册，不能重复注册

---

### 第二步：创建抽奖活动

只有 NFT 管理员可以创建抽奖活动。

**函数签名：**
```move
entry public fun create_lottery_activity(
    admin: &signer,
    title: vector<u8>,
    description: vector<u8>,
    total_winners: u64
)
```

**参数说明：**
- `admin`: 活动管理员
- `title`: 活动标题（例如："Spring NFT Giveaway"）
- `description`: 活动描述
- `total_winners`: 中奖人数

**使用示例：**
```bash
aptos move run \
  --function-id 'default::my_first_nft::create_lottery_activity' \
  --args \
    string:"Spring NFT Giveaway" \
    string:"Win exclusive NFTs!" \
    u64:100 \
  --profile default
```

**事件触发：**
- `LotteryCreatedEvent`: 记录活动 ID、管理员和中奖人数

---

### 第三步：用户加入抽奖活动

已注册的用户可以加入抽奖活动。

**函数签名：**
```move
entry public fun join_lottery_activity(
    user: &signer,
    admin: address,
    activity_id: u64
)
```

**参数说明：**
- `user`: 参与的用户
- `admin`: 活动管理员地址
- `activity_id`: 要加入的活动 ID

**使用示例：**
```bash
aptos move run \
  --function-id 'default::my_first_nft::join_lottery_activity' \
  --args \
    address:0x<admin_address> \
    u64:1 \
  --profile default
```

**事件触发：**
- `UserJoinedLotteryEvent`: 记录用户地址和活动 ID

**错误处理：**
- `ERROR_NOT_REGISTERED`: 用户未注册
- `ERROR_LOTTERY_NOT_EXISTS`: 抽奖活动不存在
- `ERROR_LOTTERY_NOT_STARTED`: 抽奖活动已开始（不能再加入）

---

### 第四步：添加奖励 NFT

管理员可以将已创建的 NFT 添加到奖励池。

**函数签名：**
```move
entry public fun add_reward_nft(
    admin: &signer,
    activity_id: u64,
    nft_id: address
)
```

**参数说明：**
- `admin`: 活动管理员
- `activity_id`: 活动 ID
- `nft_id`: 要添加的 NFT 对象地址

**使用示例：**
```bash
# 首先使用 mint 函数创建 NFT
aptos move run \
  --function-id 'default::my_first_nft::mint' \
  --profile default

# 然后添加到奖励池
aptos move run \
  --function-id 'default::my_first_nft::add_reward_nft' \
  --args \
    u64:1 \
    address:0x<nft_address> \
  --profile default
```

**错误处理：**
- `ERROR_LOTTERY_NOT_EXISTS`: 抽奖活动不存在
- `ERROR_NOT_LOTTERY_ADMIN`: 调用者不是活动管理员

---

### 第五步：启动抽奖

管理员执行抽奖，从参与者中选出中奖者。

**函数签名：**
```move
entry public fun start_lottery(admin: &signer, activity_id: u64)
```

**参数说明：**
- `admin`: 活动管理员
- `activity_id`: 要启动的活动 ID

**使用示例：**
```bash
aptos move run \
  --function-id 'default::my_first_nft::start_lottery' \
  --args u64:1 \
  --profile default
```

**事件触发：**
- `LotteryStartedEvent`: 记录活动 ID 和中奖者列表

**错误处理：**
- `ERROR_LOTTERY_NOT_EXISTS`: 抽奖活动不存在
- `ERROR_LOTTERY_NOT_STARTED`: 抽奖已经启动
- `ERROR_NOT_LOTTERY_ADMIN`: 调用者不是活动管理员
- `ERROR_INSUFFICIENT_REWARDS`: 中奖人数超过参与者数

**抽奖算法：**
- 当前实现：从参与者列表中按顺序选择前 N 个作为中奖者
- 生产环境建议：使用链上随机数生成器进行真正的随机选择

---

### 第六步：中奖用户领取 NFT

中奖用户可以从奖励池中领取 NFT。

**函数签名：**
```move
entry public fun claim_reward_nft(
    user: &signer,
    admin: address,
    activity_id: u64,
    nft_index: u64
)
```

**参数说明：**
- `user`: 中奖用户
- `admin`: 活动管理员地址
- `activity_id`: 抽奖活动 ID
- `nft_index`: 要领取的 NFT 在奖励池中的索引（从 0 开始）

**使用示例：**
```bash
aptos move run \
  --function-id 'default::my_first_nft::claim_reward_nft' \
  --args \
    address:0x<admin_address> \
    u64:1 \
    u64:0 \
  --profile default
```

**事件触发：**
- `WinnerClaimedRewardEvent`: 记录用户、活动 ID 和领取的 NFT ID

**错误处理：**
- `ERROR_NOT_WINNER`: 用户未中奖
- `ERROR_LOTTERY_NOT_STARTED`: 抽奖未启动
- `ERROR_INSUFFICIENT_REWARDS`: 没有足够的 NFT 奖励

---

## 查询函数

### 获取抽奖参与者列表
```move
#[view]
public fun get_lottery_participants(admin: address, activity_id: u64): vector<address>
```

### 获取中奖者列表
```move
#[view]
public fun get_lottery_winners(admin: address, activity_id: u64): vector<address>
```

### 获取奖励 NFT 列表
```move
#[view]
public fun get_reward_nfts(admin: address, activity_id: u64): vector<address>
```

### 检查用户是否中奖
```move
#[view]
public fun is_lottery_winner(user: address, admin: address, activity_id: u64): bool
```

### 获取抽奖活动信息
```move
#[view]
public fun get_lottery_info(admin: address, activity_id: u64): (u64, u64, bool)
// 返回: (总中奖人数, 当前中奖人数, 是否已启动)
```

---

## 完整工作流示例

```
1. 用户A注册账户
   register_user(user_A)

2. 用户B、C注册账户
   register_user(user_B)
   register_user(user_C)

3. 管理员创建抽奖活动
   create_lottery_activity(admin, "NFT Raffle", "Win NFTs!", 2)
   // 返回 activity_id = 1

4. 用户A、B、C加入活动
   join_lottery_activity(user_A, admin, 1)
   join_lottery_activity(user_B, admin, 1)
   join_lottery_activity(user_C, admin, 1)

5. 管理员创建NFT并添加到奖励池
   mint(admin)  // 创建第一个NFT，获得 nft_id_1
   add_reward_nft(admin, 1, nft_id_1)
   
   mint(admin)  // 创建第二个NFT，获得 nft_id_2
   add_reward_nft(admin, 1, nft_id_2)

6. 管理员启动抽奖
   start_lottery(admin, 1)
   // 中奖者为 user_A 和 user_B

7. 中奖用户领取NFT
   claim_reward_nft(user_A, admin, 1, 0)  // user_A 领取第一个NFT
   claim_reward_nft(user_B, admin, 1, 1)  // user_B 领取第二个NFT
```

---

## 数据结构说明

### UserAccount
存储用户注册信息：
- `user_address`: 用户地址
- `is_registered`: 是否已注册
- `join_time`: 加入时间戳

### LotteryActivity
存储抽奖活动信息：
- `activity_id`: 活动唯一ID
- `admin`: 管理员地址
- `title`: 活动标题
- `description`: 活动描述
- `total_winners`: 设定的中奖人数
- `current_winners`: 实际中奖人数
- `participants`: 参与者地址列表
- `winners`: 中奖者地址列表
- `winner_records`: 中奖者详细记录
- `reward_nft_ids`: 奖励NFT地址列表
- `lottery_started`: 是否已启动抽奖
- `created_time`: 创建时间戳

### LotteryManager
全局管理器：
- `next_activity_id`: 下一个活动的ID
- `activities`: 所有活动ID列表
- `user_activities`: 用户参与的活动列表

---

## 错误码参考

| 错误码 | 常量名 | 说明 |
|-------|--------|------|
| 1 | ERROR_NOWNER | 调用者不是NFT所有者 |
| 2 | ERROR_NOT_REGISTERED | 用户未注册 |
| 3 | ERROR_ALREADY_REGISTERED | 用户已注册 |
| 4 | ERROR_LOTTERY_NOT_EXISTS | 抽奖活动不存在 |
| 5 | ERROR_NOT_PARTICIPANT | 用户不是抽奖参与者 |
| 6 | ERROR_NOT_WINNER | 用户未中奖 |
| 7 | ERROR_LOTTERY_NOT_STARTED | 抽奖活动还未开始 |
| 8 | ERROR_INSUFFICIENT_REWARDS | 没有足够的NFT奖励 |
| 9 | ERROR_NOT_LOTTERY_ADMIN | 非抽奖活动管理员 |

---

## 最佳实践

1. **安全性**
   - 确保只有授权的管理员可以创建抽奖活动
   - 验证所有用户操作的权限

2. **UX优化**
   - 在启动抽奖前，确保已添加足够的NFT奖励
   - 为用户提供查询函数以检查他们是否中奖

3. **扩展建议**
   - 使用Aptos的随机数模块实现真正的随机抽奖
   - 添加时间限制功能（抽奖开始/结束时间）
   - 支持多轮抽奖

4. **监控**
   - 监听事件以跟踪抽奖进度
   - 定期备份关键数据

---

## 相关事件

系统会在关键操作时触发以下事件：

- `UserRegisteredEvent`: 用户注册
- `UserJoinedLotteryEvent`: 用户加入抽奖
- `LotteryCreatedEvent`: 创建抽奖活动
- `LotteryStartedEvent`: 启动抽奖
- `WinnerClaimedRewardEvent`: 中奖用户领取NFT
- `MintEvent`: NFT铸造
- `BurnEvent`: NFT销毁

这些事件可以通过链下监听获取实时信息。
