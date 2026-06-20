# 科研项目数据中台 · Research Project Cockpit

在 GitHub 之上管理每个研究项目真实推进的看板。GitHub 管"代码",这个中台管"研究本身"——阶段、目标期刊、截止日期、优先级、下一步、私人备注,以及跨项目的"需要关注什么"。

纯前端单文件(`index.html`),所有 GitHub 数据在浏览器本地实时获取,科研管理字段存于浏览器 `localStorage`。**无后端、无数据库、不上传任何数据。**

## 功能

- 一行一个项目的可排序 / 可筛选列表(状态、阶段、进度、最近提交、30天提交、Issue/PR、优先级、下一步)
- 点击任意项目 → 侧边抽屉详情:可编辑科研管理字段 + GitHub 进展(提交、Issue/PR、里程碑、README 任务清单)
- "需要关注"面板:自动汇总 停滞 / 临近或逾期截止 / 缺少下一步 的项目
- 一键导出进度 CSV(组会 / 汇报用)
- 亮 / 暗模式

## 本地使用

直接用浏览器打开 `index.html`,填入 GitHub 用户名;私有库需在页面顶部填入一个 **fine-grained token**。令牌只存在你的浏览器,**不会进入代码,也不会上传到除 GitHub 之外的任何地方。**

令牌权限(Fine-grained PAT,仅用于读取仓库):

- Repository permissions:Metadata、Contents、Issues、Pull requests → **Read**

## 数据存储与同步(Supabase)

科研管理数据(阶段 / 优先级 / 目标期刊 / 截止 / 下一步 / 备注 / 项目选择)采用两层存储:

1. **本机 `localStorage`** — 即时、离线可用。
2. **Supabase(云端 Postgres)** — 在页面「云同步设置」里填入 Project URL + anon key 后,数据自动写入你的 Supabase 项目,在所有设备间同步。

GitHub 仓库代码(commit / issue / PR / 里程碑 / README)始终实时从 GitHub 拉取,不存入数据库。

### 一次性设置 Supabase

1. 到 https://supabase.com 注册(可用 GitHub 登录),**New project**,选区域、设个数据库密码,等约 2 分钟初始化完成。
2. 左侧 **SQL Editor** → New query,粘贴并 **Run**:

   ```sql
   create table if not exists cockpit (
     id text primary key,
     data jsonb,
     updated_at timestamptz default now()
   );
   alter table cockpit enable row level security;
   create policy "anon read"  on cockpit for select using (true);
   create policy "anon write" on cockpit for insert with check (true);
   create policy "anon update" on cockpit for update using (true) with check (true);
   ```

3. 左侧 **Project Settings → API**,复制 **Project URL** 和 **anon public** key。
4. 回到中台,展开「☁️ 云同步设置」,把这两个值填进去,点 **测试同步**,显示「连接正常」即成功。以后改任何字段都会自动同步。

> 说明:anon key 设计上可公开,访问由数据库 RLS 策略控制。上面的策略对匿名访客开放读写(适合个人低敏感数据)。若日后要严格私密或多人协作,可改为基于 Supabase Auth 的登录策略。

## 部署(CI/CD)

`.github/workflows/deploy.yml` 在每次推送到 `main` 时:

1. **CI** — 校验 `index.html` 存在、结构完整,并扫描确保没有令牌被误提交。
2. **CD** — 自动发布到 GitHub Pages。

启用步骤:推送后,在仓库 **Settings → Pages → Build and deployment → Source** 选 **GitHub Actions**。之后访问 `https://<用户名>.github.io/<仓库名>/`。

## ⚠️ 隐私提醒

`index.html` 里预置了一份你的科研仓库名(`DEFAULT_RESEARCH`),其中包含私有库的**名称**。如果推送到**公开**仓库 + 公开 Pages,这些私有库的名字会被公开。建议二选一:

- 推送到**私有**仓库(私有仓库的 Pages 需要 GitHub Pro/Team);或
- 把 `DEFAULT_RESEARCH` 清空,改为打开页面后手动勾选项目。

令牌永远不会出现在代码里,CI 也会拦截误提交的令牌。

## 技术

无依赖、无构建步骤,纯 HTML/CSS/JS。GitHub REST API v3。
