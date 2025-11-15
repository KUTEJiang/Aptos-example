# NFT 抽奖功能实现总结

## 修复说明

已修复的问题：
- ✅ `get_collection_creator_address` - 添加 `#[view]` 注解，使其成为查询函数
- ✅ `get_collection_object` - 添加 `#[view]` 注解，使其成为查询函数  
- ✅ `init_module` - 移除了会导致 abort 的 TODO 代码
- ✅ `burn` 函数 - 实现了销毁事件的触发
- ✅ 导入 `vector` 模块用于动态数组操作
- ✅ 所有编译错误已解决

---

## 新增功能概述

### 1. 用户管理系统
用户需要先注册才能参与抽奖活动。

**相关函数：**
- `register_user(user: &signer)` - 注册新用户
- `is_user_registered(user_addr: address): bool` - 查询用户是否已注册

**数据结构：**
```move
struct UserAccount has key {
    user_address: address,
    is_registered: bool,
    join_time: u64
}
```

### 2. 抽奖活动管理
管理员可以创建和管理多个独立的抽奖活动。

**相关函数：**
- `create_lottery_activity(admin, title, description, total_winners)` - 创建活动
- `join_lottery_activity(user, admin, activity_id)` - 用户加入活动
- `add_reward_nft(admin, activity_id, nft_id)` - 添加奖励NFT
- `start_lottery(admin, activity_id)` - 启动抽奖

**数据结构：**
```move
struct LotteryActivity has key {
    activity_id: u64,
    admin: address,
    title: string::String,
    description: string::String,
    total_winners: u64,
    current_winners: u64,
    participants: vector<address>,
    winners: vector<address>,
    winner_records: vector<UserLotteryRecord>,
    reward_nft_ids: vector<address>,
    lottery_started: bool,
    created_time: u64
}
```

### 3. NFT 奖励系统
中奖用户可以领取创建好的NFT奖励。

**相关函数：**
- `claim_reward_nft(user, admin, activity_id, nft_index)` - 领取奖励NFT

**工作流程：**
1. 管理员创建并铸造NFT
2. 管理员添加NFT到奖励池
3. 启动抽奖，选出中奖者
4. 中奖者领取对应的NFT

---

## 新增事件

系统会在关键操作时触发以下事件，便于链下应用监听：

1. **UserRegisteredEvent** - 用户注册时触发
2. **UserJoinedLotteryEvent** - 用户加入抽奖时触发
3. **LotteryCreatedEvent** - 创建新抽奖活动时触发
4. **LotteryStartedEvent** - 启动抽奖时触发
5. **WinnerClaimedRewardEvent** - 中奖用户领取NFT时触发

---

## 新增错误码

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 2 | ERROR_NOT_REGISTERED | 用户未注册 |
| 3 | ERROR_ALREADY_REGISTERED | 用户已注册 |
| 4 | ERROR_LOTTERY_NOT_EXISTS | 抽奖活动不存在 |
| 5 | ERROR_NOT_PARTICIPANT | 用户不是参与者 |
| 6 | ERROR_NOT_WINNER | 用户未中奖 |
| 7 | ERROR_LOTTERY_NOT_STARTED | 抽奖活动未启动 |
| 8 | ERROR_INSUFFICIENT_REWARDS | 奖励NFT不足 |
| 9 | ERROR_NOT_LOTTERY_ADMIN | 非抽奖管理员 |

---

## 查询函数列表

所有查询函数都使用 `#[view]` 注解，通过 `aptos move view` 命令调用：

| 函数名 | 返回类型 | 说明 |
|-------|--------|------|
| `is_user_registered` | bool | 检查用户是否注册 |
| `get_collection_creator_address` | address | 获取集合创建者地址 |
| `get_collection_object` | Object<Collection> | 获取集合对象 |
| `get_lottery_participants` | vector<address> | 获取参与者列表 |
| `get_lottery_winners` | vector<address> | 获取中奖者列表 |
| `get_reward_nfts` | vector<address> | 获取奖励NFT列表 |
| `is_lottery_winner` | bool | 检查用户是否中奖 |
| `get_lottery_info` | (u64, u64, bool) | 获取活动信息 |

---

## 入口函数列表

所有入口函数都使用 `entry public fun` 签名，通过 `aptos move run` 命令调用：

| 函数名 | 参数 | 说明 |
|-------|------|------|
| `mint` | sender: &signer | 铸造NFT |
| `burn` | sender: &signer, object: Object<Token> | 销毁NFT |
| `register_user` | user: &signer | 注册用户 |
| `create_lottery_activity` | admin: &signer, title, description, total_winners | 创建抽奖活动 |
| `join_lottery_activity` | user: &signer, admin, activity_id | 加入抽奖活动 |
| `add_reward_nft` | admin: &signer, activity_id, nft_id | 添加奖励NFT |
| `start_lottery` | admin: &signer, activity_id | 启动抽奖 |
| `claim_reward_nft` | user: &signer, admin, activity_id, nft_index | 领取奖励 |

---

## 完整工作流示例

### 场景：举办春节NFT抽奖活动

```
第1步：用户注册
├─ 用户A: register_user()
├─ 用户B: register_user()
└─ 用户C: register_user()

第2步：管理员创建抽奖活动
└─ 管理员: create_lottery_activity("Spring NFT Raffle", "...", 2)
   └─ 返回 activity_id = 1

第3步：用户加入抽奖
├─ 用户A: join_lottery_activity(admin_addr, 1)
├─ 用户B: join_lottery_activity(admin_addr, 1)
└─ 用户C: join_lottery_activity(admin_addr, 1)

第4步：管理员准备奖励
├─ 管理员: mint() → nft_id_1
├─ 管理员: mint() → nft_id_2
├─ 管理员: add_reward_nft(1, nft_id_1)
└─ 管理员: add_reward_nft(1, nft_id_2)

第5步：启动抽奖
└─ 管理员: start_lottery(1)
   └─ 中奖者: [用户A, 用户B]

第6步：中奖者领取NFT
├─ 用户A: claim_reward_nft(admin_addr, 1, 0)
└─ 用户B: claim_reward_nft(admin_addr, 1, 1)

查询结果：
├─ get_lottery_winners() → [用户A_addr, 用户B_addr]
├─ is_lottery_winner(用户A_addr, admin_addr, 1) → true
└─ is_lottery_winner(用户C_addr, admin_addr, 1) → false
```

---

## 文件结构

```
Aptos-EVERMOVE-Workshop-HangZhou-2025-NFT/
├── sources/
│   ├── my_first_nft.move          // 主合约文件（已更新）
│   └── lottery_tests.move          // 测试文件（新增）
├── build/
│   └── my_first_nft/               // 编译产物
├── Move.toml                       // 项目配置
├── README.md                       // 项目说明
├── LOTTERY_GUIDE.md                // 详细使用指南（新增）
├── LOTTERY_QUICK_REFERENCE.md      // 快速参考（新增）
└── FUNCTION_CALL_GUIDE.md          // 函数调用指南（新增）
```

---

## 主要特性

### ✅ 已实现
- [x] 用户注册系统
- [x] 抽奖活动创建和管理
- [x] 用户加入抽奖活动
- [x] 抽奖执行（简单算法）
- [x] NFT奖励管理和分配
- [x] 中奖用户领取NFT
- [x] 完整的事件系统
- [x] 全面的查询函数
- [x] 详细的错误处理

### 🔄 可选扩展
- [ ] 使用链上随机数生成器进行真正的随机抽奖
- [ ] 添加时间限制功能（活动开始/结束时间）
- [ ] 支持多轮抽奖
- [ ] 添加用户白名单功能
- [ ] 支持不同权重的中奖概率
- [ ] 添加活动暂停/取消功能
- [ ] 实现重新抽奖机制

---

## 使用建议

### 安全性考虑
1. 验证所有管理员操作的权限
2. 确保奖励NFT的数量充足
3. 定期备份关键数据
4. 监控异常事件

### 性能优化
1. 限制单个活动的参与者数量上限
2. 使用事件索引进行链下查询
3. 考虑分页查询大量数据
4. 优化向量操作的复杂度

### 用户体验
1. 提供清晰的活动说明文档
2. 在链下创建活动管理面板
3. 实时显示参与者和中奖者信息
4. 提供事件监听和通知

---

## 常见问题解决

### Q: 如何修复 INVALID_MAIN_FUNCTION_SIGNATURE 错误？
A: 使用 `#[view]` 注解的查询函数需要用 `aptos move view` 命令调用，而不是 `aptos move run`。

### Q: 中奖算法如何工作？
A: 当前实现使用简单顺序选择（前N个参与者获胜）。生产环境建议使用Aptos的随机数生成器。

### Q: 一个用户可以参与多个抽奖活动吗？
A: 可以的。每个用户可以加入多个不同的 `LotteryActivity`。

### Q: 如何重新启动已启动的抽奖？
A: 当前实现不支持重新启动。如需此功能，需要修改合约逻辑。

---

## 编译和测试

### 编译合约
```bash
cd Aptos-EVERMOVE-Workshop-HangZhou-2025-NFT
aptos move build --dev
```

### 运行测试
```bash
aptos move test --dev
```

### 部署到测试网
```bash
aptos move publish --network testnet
```

---

## 参考文档

- [Aptos Move 官方文档](https://aptos.dev/move/move-on-aptos)
- [Aptos Token Objects](https://aptos.dev/standards/digital-asset)
- [Aptos CLI 参考](https://aptos.dev/tools/aptos-cli)

---

**最后更新日期：2025年11月15日**
