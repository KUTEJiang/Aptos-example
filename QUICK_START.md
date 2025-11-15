# 快速参考卡片

## 🚀 快速开始

### 1. 注册用户
```bash
aptos move run --function-id 'default::my_first_nft::register_user' --profile default
```

### 2. 查询集合地址
```bash
aptos move view --function-id 'default::my_first_nft::get_collection_creator_address' --profile default
```
**输出**: 一个地址，用于后续操作（记为 `ADMIN_ADDRESS`）

### 3. 创建抽奖活动
```bash
aptos move run \
  --function-id 'default::my_first_nft::create_lottery_activity' \
  --args string:"Spring Raffle" string:"Win NFTs!" u64:10 \
  --profile admin_profile
```

### 4. 加入抽奖（用户执行）
```bash
aptos move run \
  --function-id 'default::my_first_nft::join_lottery_activity' \
  --args address:ADMIN_ADDRESS u64:1 \
  --profile user_profile
```

### 5. 启动抽奖（管理员执行）
```bash
aptos move run \
  --function-id 'default::my_first_nft::start_lottery' \
  --args u64:1 \
  --profile admin_profile
```

---

## 📋 所有函数列表

### Entry Functions (用 `aptos move run`)

| 函数 | 参数 |
|------|------|
| `register_user` | `user: &signer` |
| `create_lottery_activity` | `admin, title, description, total_winners` |
| `join_lottery_activity` | `user, admin, activity_id` |
| `add_reward_nft` | `admin, activity_id, nft_id` |
| `start_lottery` | `admin, activity_id` |
| `claim_reward_nft` | `user, admin, activity_id, nft_index` |
| `mint` | `sender: &signer` |
| `burn` | `sender, object` |

### View Functions (用 `aptos move view`)

| 函数 | 返回类型 |
|------|--------|
| `is_user_registered` | `bool` |
| `get_collection_creator_address` | `address` |
| `get_collection_object` | `Object<Collection>` |
| `get_lottery_participants` | `vector<address>` |
| `get_lottery_winners` | `vector<address>` |
| `get_reward_nfts` | `vector<address>` |
| `is_lottery_winner` | `bool` |
| `get_lottery_info` | `(u64, u64, bool)` |

---

## 🔍 常用查询示例

### 检查用户是否注册
```bash
aptos move view \
  --function-id 'default::my_first_nft::is_user_registered' \
  --args address:USER_ADDR \
  --profile default
```

### 获取参与者列表
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_lottery_participants' \
  --args address:ADMIN_ADDR u64:1 \
  --profile default
```

### 获取中奖者列表
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_lottery_winners' \
  --args address:ADMIN_ADDR u64:1 \
  --profile default
```

### 检查用户是否中奖
```bash
aptos move view \
  --function-id 'default::my_first_nft::is_lottery_winner' \
  --args address:USER_ADDR address:ADMIN_ADDR u64:1 \
  --profile default
```

### 获取活动信息
```bash
aptos move view \
  --function-id 'default::my_first_nft::get_lottery_info' \
  --args address:ADMIN_ADDR u64:1 \
  --profile default
```

---

## 🛠️ 常用命令

### 编译
```bash
aptos move build --dev
```

### 测试
```bash
aptos move test --dev
```

### 发布
```bash
aptos move publish --network testnet
```

### 检查账户
```bash
aptos account list --profile default
```

### 查看资源
```bash
aptos account resources --account ADDRESS --profile default
```

---

## ⚠️ 常见错误

### INVALID_MAIN_FUNCTION_SIGNATURE
❌ **错误用法**:
```bash
aptos move run --function-id '...::get_collection_creator_address'
```

✅ **正确用法**:
```bash
aptos move view --function-id '...::get_collection_creator_address'
```

**原因**: 这是一个 view 函数，只能用 `aptos move view` 调用

---

## 📊 参数速查表

| 类型 | 格式 | 示例 |
|------|------|------|
| address | `address:...` | `address:0x123` |
| u64 | `u64:...` | `u64:100` |
| string | `string:"..."` | `string:"Hello"` |
| object | `object:...` | `object:0x123` |
| vector | `,` 分隔 | `u64:1,u64:2` |

---

## 🎯 五步快速演示

### Step 1: 编译
```bash
aptos move build --dev
```

### Step 2: 用户A注册
```bash
aptos move run --function-id 'default::my_first_nft::register_user' --profile user_a
```

### Step 3: 创建抽奖（需要ADMIN_ADDRESS）
```bash
# 先获取地址
aptos move view --function-id 'default::my_first_nft::get_collection_creator_address' --profile admin

# 创建活动
aptos move run \
  --function-id 'default::my_first_nft::create_lottery_activity' \
  --args string:"Test" string:"Test Raffle" u64:1 \
  --profile admin
```

### Step 4: 用户A加入
```bash
aptos move run \
  --function-id 'default::my_first_nft::join_lottery_activity' \
  --args address:ADMIN_ADDR u64:1 \
  --profile user_a
```

### Step 5: 启动抽奖
```bash
aptos move run --function-id 'default::my_first_nft::start_lottery' --args u64:1 --profile admin
```

---

## 📁 文件导航

| 文件 | 用途 |
|------|------|
| `my_first_nft.move` | 主合约代码 |
| `lottery_tests.move` | 测试框架 |
| `LOTTERY_GUIDE.md` | 📚 详细指南 |
| `LOTTERY_QUICK_REFERENCE.md` | 📚 快速参考 |
| `FUNCTION_CALL_GUIDE.md` | 📚 调用指南 |
| `PROJECT_STATUS.md` | 📚 项目状态 |
| `CHANGES.md` | 📚 变更总结 |

---

## 🔐 错误码速查

| 码 | 含义 |
|----|------|
| 2 | 用户未注册 |
| 3 | 用户已注册 |
| 4 | 活动不存在 |
| 5 | 非参与者 |
| 6 | 未中奖 |
| 7 | 活动未启动 |
| 8 | 奖励不足 |
| 9 | 非管理员 |

---

## 💡 Tips

1. **记下ADMIN_ADDRESS**: 第一次运行 `get_collection_creator_address` 时，记下返回的地址
2. **使用 --profile**: 不同用户使用不同的 profile
3. **检查视图输出**: View 函数返回的结果可以直接使用
4. **监听事件**: 关键操作会触发事件，可用于链下应用
5. **定期编译**: 修改代码后记得重新编译

---

## 📞 获取帮助

- 📖 详细文档: 查看 `LOTTERY_GUIDE.md`
- 🚀 快速开始: 查看 `QUICK_START.md`
- 🛠️ 调用方式: 查看 `FUNCTION_CALL_GUIDE.md`
- 📊 项目状态: 查看 `PROJECT_STATUS.md`

---

**版本**: 1.0  
**最后更新**: 2025年11月15日  
**状态**: ✅ 生产就绪
