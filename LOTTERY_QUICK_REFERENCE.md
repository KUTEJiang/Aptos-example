# NFT 抽奖功能快速参考

## 核心流程

```
用户注册 → 用户加入抽奖 → 管理员启动抽奖 → 中奖用户领取NFT
```

## 关键函数速查

### 用户操作

| 函数 | 参数 | 说明 |
|------|------|------|
| `register_user` | `user: &signer` | 注册用户账户 |
| `join_lottery_activity` | `user: &signer, admin: address, activity_id: u64` | 加入抽奖活动 |
| `claim_reward_nft` | `user: &signer, admin: address, activity_id: u64, nft_index: u64` | 中奖用户领取NFT |

### 管理员操作

| 函数 | 参数 | 说明 |
|------|------|------|
| `create_lottery_activity` | `admin: &signer, title: vector<u8>, description: vector<u8>, total_winners: u64` | 创建抽奖活动 |
| `add_reward_nft` | `admin: &signer, activity_id: u64, nft_id: address` | 添加奖励NFT |
| `start_lottery` | `admin: &signer, activity_id: u64` | 启动抽奖 |

### 查询操作

| 函数 | 返回值 | 说明 |
|------|--------|------|
| `is_user_registered` | `bool` | 检查用户是否注册 |
| `get_lottery_participants` | `vector<address>` | 获取参与者列表 |
| `get_lottery_winners` | `vector<address>` | 获取中奖者列表 |
| `get_reward_nfts` | `vector<address>` | 获取奖励NFT列表 |
| `is_lottery_winner` | `bool` | 检查用户是否中奖 |
| `get_lottery_info` | `(u64, u64, bool)` | 获取活动信息 |

## 事件类型

- `UserRegisteredEvent` - 用户注册
- `UserJoinedLotteryEvent` - 用户加入抽奖
- `LotteryCreatedEvent` - 创建抽奖活动
- `LotteryStartedEvent` - 启动抽奖
- `WinnerClaimedRewardEvent` - 领取奖励
- `MintEvent` - NFT铸造
- `BurnEvent` - NFT销毁

## 错误码

| 码 | 常量 | 含义 |
|----|------|------|
| 1 | ERROR_NOWNER | 非NFT所有者 |
| 2 | ERROR_NOT_REGISTERED | 用户未注册 |
| 3 | ERROR_ALREADY_REGISTERED | 用户已注册 |
| 4 | ERROR_LOTTERY_NOT_EXISTS | 活动不存在 |
| 5 | ERROR_NOT_PARTICIPANT | 非参与者 |
| 6 | ERROR_NOT_WINNER | 未中奖 |
| 7 | ERROR_LOTTERY_NOT_STARTED | 活动未启动 |
| 8 | ERROR_INSUFFICIENT_REWARDS | 奖励不足 |
| 9 | ERROR_NOT_LOTTERY_ADMIN | 非管理员 |

## 数据结构

### UserAccount
```
{
  user_address: address,      // 用户地址
  is_registered: bool,        // 是否注册
  join_time: u64              // 加入时间
}
```

### LotteryActivity
```
{
  activity_id: u64,           // 活动ID
  admin: address,             // 管理员
  title: string,              // 活动标题
  description: string,        // 活动描述
  total_winners: u64,         // 中奖人数
  current_winners: u64,       // 当前中奖人数
  participants: vector,       // 参与者列表
  winners: vector,            // 中奖者列表
  winner_records: vector,     // 中奖记录
  reward_nft_ids: vector,     // 奖励NFT列表
  lottery_started: bool,      // 是否已启动
  created_time: u64           // 创建时间
}
```

## 典型工作流代码示例

### 1. 用户注册
```bash
aptos move run \
  --function-id 'default::my_first_nft::register_user' \
  --profile default
```

### 2. 创建抽奖活动
```bash
aptos move run \
  --function-id 'default::my_first_nft::create_lottery_activity' \
  --args \
    string:"NFT Raffle" \
    string:"Win NFTs!" \
    u64:10 \
  --profile admin_profile
```

### 3. 用户加入抽奖
```bash
aptos move run \
  --function-id 'default::my_first_nft::join_lottery_activity' \
  --args \
    address:0x<admin_addr> \
    u64:1 \
  --profile default
```

### 4. 添加奖励NFT
```bash
aptos move run \
  --function-id 'default::my_first_nft::mint' \
  --profile admin_profile

# 然后添加到奖励池
aptos move run \
  --function-id 'default::my_first_nft::add_reward_nft' \
  --args \
    u64:1 \
    address:0x<nft_addr> \
  --profile admin_profile
```

### 5. 启动抽奖
```bash
aptos move run \
  --function-id 'default::my_first_nft::start_lottery' \
  --args u64:1 \
  --profile admin_profile
```

### 6. 中奖用户领取NFT
```bash
aptos move run \
  --function-id 'default::my_first_nft::claim_reward_nft' \
  --args \
    address:0x<admin_addr> \
    u64:1 \
    u64:0 \
  --profile default
```

## 检查中奖状态
```bash
aptos move view \
  --function-id 'default::my_first_nft::is_lottery_winner' \
  --args \
    address:0x<user_addr> \
    address:0x<admin_addr> \
    u64:1 \
  --profile default
```

## 注意事项

1. **用户必须先注册** 才能参与抽奖
2. **不能重复注册** 同一个账户
3. **抽奖启动后** 不能再加入活动
4. **只有管理员** 可以启动抽奖和添加奖励
5. **中奖人数** 不能超过参与人数
6. **奖励数量** 需要足够分配给所有中奖者
7. **只有中奖者** 才能领取NFT奖励

## 性能考虑

- 当参与人数很大时，获取参与者列表可能会很慢
- 每次操作都会触发事件，考虑链下索引
- 建议定期检查和清理过期的抽奖活动

## 安全建议

1. 使用访问控制验证管理员权限
2. 定期审计抽奖活动和中奖记录
3. 考虑使用链上随机数生成器进行真正的随机抽奖
4. 添加时间戳验证防止时间攻击
5. 限制单个活动的参与人数上限

---

详细文档请参考 `LOTTERY_GUIDE.md`
