# 函数调用指南

## 函数类型说明

### 1. Entry Functions (入口函数)
这类函数可以直接通过 `aptos move run` 命令调用：
- 签名：`entry public fun ...`
- 调用方式：`aptos move run --function-id`
- 示例：`mint`, `burn`, `register_user`, `join_lottery_activity`

### 2. View Functions (查询函数)
这类函数只用于查询数据，不修改链上状态，通过 `aptos move view` 命令调用：
- 签名：`#[view] public fun ...`
- 调用方式：`aptos move view --function-id`
- 示例：`get_collection_creator_address`, `is_lottery_winner`, `get_lottery_winners`

### 3. Public Functions (公开函数)
这类函数只能被其他合约模块调用，不能直接通过CLI调用：
- 签名：`public fun ...`（没有 `entry` 也没有 `#[view]`）
- 调用方式：只能在其他Move代码中调用

---

## 常见错误排查

### 错误：INVALID_MAIN_FUNCTION_SIGNATURE

**原因**：调用了非 `entry` 函数或查询函数

**解决方案**：
- 如果是查询函数（有 `#[view]`），使用 `aptos move view` 命令
- 如果是普通 `public fun`，则不能直接调用，需要改成 `entry public fun` 或 `#[view] public fun`

---

## 正确的调用方式

### NFT 操作函数

#### 1. 铸造 NFT
```bash
aptos move run \
  --function-id 'default::my_first_nft::mint' \
  --profile default
```

#### 2. 销毁 NFT
```bash
aptos move run \
  --function-id 'default::my_first_nft::burn' \
  --args object:0x<nft_object_address> \
  --profile default
```

### 抽奖用户操作

#### 3. 注册用户
```bash
aptos move run \
  --function-id 'default::my_first_nft::register_user' \
  --profile default
```

#### 4. 查询用户是否已注册
```bash
aptos move view \
  --function-id 'default::my_first_nft::is_user_registered' \
  --args address:0x<user_address> \
  --profile default
```

#### 5. 加入抽奖活动
```bash
aptos move run \
  --function-id 'default::my_first_nft::join_lottery_activity' \
  --args \
    address:0x<admin_address> \
    u64:1 \
  --profile default
```

### 抽奖管理员操作

#### 6. 创建抽奖活动
```bash
aptos move run \
  --function-id 'default::my_first_nft::create_lottery_activity' \
  --args \
    string:"NFT Raffle" \
    string:"Win exclusive NFTs!" \
    u64:10 \
  --profile admin_profile
```

#### 7. 添加奖励 NFT
```bash
aptos move run \
  --function-id 'default::my_first_nft::add_reward_nft' \
  --args \
    u64:1 \
    address:0x<nft_address> \
  --profile admin_profile
```

#### 8. 启动抽奖
```bash
aptos move run \
  --function-id 'default::my_first_nft::start_lottery' \
  --args u64:1 \
  --profile admin_profile
```

### 查询函数

#### 9. 获取集合创建者地址
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_collection_creator_address' \
  --profile default
```

#### 10. 获取集合对象
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_collection_object' \
  --profile default
```

#### 11. 获取抽奖参与者列表
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_lottery_participants' \
  --args \
    address:0x<admin_address> \
    u64:1 \
  --profile default
```

#### 12. 获取中奖者列表
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_lottery_winners' \
  --args \
    address:0x<admin_address> \
    u64:1 \
  --profile default
```

#### 13. 获取奖励 NFT 列表
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_reward_nfts' \
  --args \
    address:0x<admin_address> \
    u64:1 \
  --profile default
```

#### 14. 检查用户是否中奖
```bash
aptos move view \
  --function-id 'default::my_first_nft::is_lottery_winner' \
  --args \
    address:0x<user_address> \
    address:0x<admin_address> \
    u64:1 \
  --profile default
```

#### 15. 获取抽奖活动信息
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_lottery_info' \
  --args \
    address:0x<admin_address> \
    u64:1 \
  --profile default
```

#### 16. 中奖用户领取 NFT
```bash
aptos move run \
  --function-id 'default::my_first_nft::claim_reward_nft' \
  --args \
    address:0x<admin_address> \
    u64:1 \
    u64:0 \
  --profile default
```

---

## 参数说明

| 参数类型 | 格式 | 示例 |
|--------|------|------|
| address | `address:0x...` | `address:0x1234567890abcdef` |
| u64 | `u64:...` | `u64:100` |
| string | `string:"..."` | `string:"Hello"` |
| object | `object:0x...` | `object:0x1234567890abcdef` |
| vector | 用逗号分隔 | `u64:1,u64:2,u64:3` |

---

## 完整示例工作流

### 步骤1：用户A注册
```bash
aptos move run \
  --function-id 'default::my_first_nft::register_user' \
  --profile user_a
```

### 步骤2：用户B和用户C也注册
```bash
aptos move run \
  --function-id 'default::my_first_nft::register_user' \
  --profile user_b

aptos move run \
  --function-id 'default::my_first_nft::register_user' \
  --profile user_c
```

### 步骤3：管理员创建抽奖活动
```bash
aptos move run \
  --function-id 'default::my_first_nft::create_lottery_activity' \
  --args \
    string:"Spring NFT Raffle" \
    string:"Win awesome NFTs in spring!" \
    u64:2 \
  --profile admin
```

### 步骤4：查询集合创建者地址（获取admin_address）
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_collection_creator_address' \
  --profile admin
# 输出示例: 0xabcd1234...
```

### 步骤5：用户A、B、C加入抽奖
```bash
# 用户A加入
aptos move run \
  --function-id 'default::my_first_nft::join_lottery_activity' \
  --args \
    address:0xabcd1234 \
    u64:1 \
  --profile user_a

# 用户B加入
aptos move run \
  --function-id 'default::my_first_nft::join_lottery_activity' \
  --args \
    address:0xabcd1234 \
    u64:1 \
  --profile user_b

# 用户C加入
aptos move run \
  --function-id 'default::my_first_nft::join_lottery_activity' \
  --args \
    address:0xabcd1234 \
    u64:1 \
  --profile user_c
```

### 步骤6：管理员铸造NFT奖励
```bash
# 铸造第一个NFT
aptos move run \
  --function-id 'default::my_first_nft::mint' \
  --profile admin
# 输出会包含 nft_id_1

# 铸造第二个NFT
aptos move run \
  --function-id 'default::my_first_nft::mint' \
  --profile admin
# 输出会包含 nft_id_2
```

### 步骤7：管理员添加NFT到奖励池
```bash
aptos move run \
  --function-id 'default::my_first_nft::add_reward_nft' \
  --args \
    u64:1 \
    address:0xnft_id_1 \
  --profile admin

aptos move run \
  --function-id 'default::my_first_nft::add_reward_nft' \
  --args \
    u64:1 \
    address:0xnft_id_2 \
  --profile admin
```

### 步骤8：查询参与者列表
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_lottery_participants' \
  --args \
    address:0xabcd1234 \
    u64:1 \
  --profile default
# 输出: [user_a_addr, user_b_addr, user_c_addr]
```

### 步骤9：管理员启动抽奖
```bash
aptos move run \
  --function-id 'default::my_first_nft::start_lottery' \
  --args u64:1 \
  --profile admin
```

### 步骤10：查询中奖者
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_lottery_winners' \
  --args \
    address:0xabcd1234 \
    u64:1 \
  --profile default
# 输出: [user_a_addr, user_b_addr]（前两个参与者）
```

### 步骤11：用户A领取NFT
```bash
aptos move run \
  --function-id 'default::my_first_nft::claim_reward_nft' \
  --args \
    address:0xabcd1234 \
    u64:1 \
    u64:0 \
  --profile user_a
```

### 步骤12：用户B领取NFT
```bash
aptos move run \
  --function-id 'default::my_first_nft::claim_reward_nft' \
  --args \
    address:0xabcd1234 \
    u64:1 \
    u64:1 \
  --profile user_b
```

### 步骤13：检查用户是否中奖
```bash
aptos move view \
  --function-id 'default::my_first_nft::is_lottery_winner' \
  --args \
    address:0x<user_a_address> \
    address:0xabcd1234 \
    u64:1 \
  --profile default
# 输出: true
```

---

## 调试技巧

### 1. 获取当前账户地址
```bash
aptos account list --profile default
```

### 2. 查看账户资源
```bash
aptos account resources --account 0x<your_address> --profile default
```

### 3. 查看账户事件
```bash
aptos account events --account 0x<your_address> --profile default
```

### 4. 编译合约
```bash
aptos move build --dev
```

### 5. 测试合约
```bash
aptos move test --dev
```

---

## 常见问题

**Q: 为什么调用查询函数时收到 INVALID_MAIN_FUNCTION_SIGNATURE 错误？**

A: 您使用了 `aptos move run` 命令，但应该使用 `aptos move view` 命令。查询函数用 `#[view]` 标记，只能读取数据。

**Q: 如何确定一个函数是 entry 函数还是 view 函数？**

A: 查看源代码中的函数定义：
- `entry public fun` → 使用 `aptos move run`
- `#[view] public fun` → 使用 `aptos move view`
- `public fun`（无前缀） → 不能直接调用

**Q: 参数格式错误会怎样？**

A: 通常会看到 `Failed to parse arguments` 错误，检查参数类型和格式是否正确。

**Q: 如何在命令中传递复杂参数？**

A: 对于向量等复杂类型，使用逗号分隔的值，例如：`u64:1,u64:2,u64:3`
