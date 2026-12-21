---
tags: obsidian 插件开发 TypeScript
author: zhanglei
date: 2023-12-19
---

## 开始
### 项目简介
> 由于Markdown语法的便捷性, 我们从繁重的排版布局工作中解脱出来, 越来越多的人开始接受这种写作方式, 该插件可以将你的md笔记, 方便的同步到博客园中, 即使你是使用的本地图片, 也无须担心, 他都能轻松应对, 并且不会对你的本地文档造成任何影响

### 快速上手
> 既然是Obsidian插件, 必然默认以及安装好了Obsidian这款编辑器

#### 下载依赖插件
>关闭安全模式，如果已经关闭可跳过此步骤
>路径:  `设置` -> `选项` -> `第三方插件` 

![](docs/README.assets/image-20241129133029434.png)


> 打开社区插件市场，这可能需要你会一点点的魔法
> 路径:  `设置` -> `选项` -> `第三方插件` 

![](docs/README.assets/2395785-20240106094129505-2051838675.png)

> 社区插件市场内搜索 `Custom Attachment Location`

![](docs/README.assets/2395785-20240106094129424-1509849443.png)


> 点击搜索出的插件，点击安装

![](docs/README.assets/2395785-20240106094129511-1570061381.png)


> 点击启用该插件

![](docs/README.assets/2395785-20240106094129556-1782909472.png)



> 下载obsidian-sync-cnblog

操作步骤如上

#### 配置Obsidian

> 我们需要进入到 `设置` -> `选项` -> `文件与链接` 选项卡，将下图中红框内的设置项调整成与图片一致


![img](docs/README.assets/2395785-20240106094129598-143622687.png)


> 进入 `Custom Attachment Location` 选项卡，按照下图配置项依次配置即可
> 路径: `设置` -> `第三方插件` -> `Custom Attachment Location`

![](docs/README.assets/2395785-20240106094129575-618944768.png)

> 进入 `obsidian-sync-cnblog`选项卡，该选项卡中的除去 `locationPosts`以外的所有参数均要参考自己的博客园账号，按照实际需求配置

![image-20241129133338145](docs/README.assets/image-20241129133338145.png)

> 访问如下链接 [博客后台 - 博客园 (cnblogs.com)](https://i.cnblogs.com/settings)，未登录用户会跳转登录页面,
> 输入自己的账号密码登录即可,登录成功后。会跳转博客园后台, 滑到页面底部即可看到如下页面

![](docs/README.assets/2395785-20240106094129545-831763769.png)

- 勾选允许 MetaWeblog 博客客户端访问
- 参考上图配置如下参数  `blogUrl`，`username`，`password`
- `locationPosts` 文章的同步目录，默认为仓库的根目录



#### 验证插件是否可用

> 点击设置里的测试连接按钮，可以验证当前插件是否可用

![image-20241129134250109](docs/README.assets/image-20241129134250109.png)

#### 上传文章
> 启用插件后, 右键.md结尾的文件会出现 `同步到博客园` 的按钮, 点击该按钮, 文章会自动发布到博客园

![](docs/README.assets/2395785-20240106094129598-1480273079.png)

#### 修改文章
> 如果已经上传的文章, 再次点击 `同步到博客园` 的按钮, 会对博客园已发布文章进行更新

#### 重命名
> 当前插件会自动检查重命名操作, 如果该文章已经上传博客园, 并且进行了重命名, 博客园文章的名称也会自动进行重命名的操作

---

## 扩展功能（基于 PAT 的 OpenAPI / write API）

> ⚠️ **仓库中提交的 `main.js` 是打包产物，由 `src/` 里的 TypeScript 源码经 esbuild 编译生成。**
> 仓库里的 `src/**`、`main.ts` 目前还是旧版源码（MetaWeblog，分类写死为 `[Markdown]`，没有本次扩展的功能）。
> 本次扩展（PAT、type、categories、tags、is_aigc、collections）是直接改在打包后的 `main.js` 上的；
> 如果之后用 `npm run build` 重新构建，会用旧源码覆盖 `main.js`，这些功能会丢失。
> 要长期维护，需把同样的改动补回 `src/` 源码后再构建（待办）。

### 配置

- 在博客园账号中心 [Access Tokens](https://account.cnblogs.com/settings/tokens) 创建 Personal Access Token（PAT），
  填入 Obsidian 设置 → Sync Cnblog → `openApiToken`（与 MetaWeblog 访问令牌不是同一个）。
- 填了 PAT 后：
  - **新笔记** → 走 OpenAPI `POST https://i.cnblogs.com/openapi/v1/posts` 新建（可由 `type: 文章` 指定文章、带分类、标签、`is_aigc`）。
    日记 OpenAPI 不支持，走 write API 日记模板。
  - **已同步过的笔记** → 通过 `write.cnblogs.com/api` 按标题找到原博文，整篇回读修改后 `POST /posts` 更新（文章、随笔、日记都支持），不会再新建一篇。
  - 没填 PAT 时仍沿用原来的 MetaWeblog 通道。

> 说明：`write.cnblogs.com/api` 是博客园官方 VS Code 客户端（vscode-cnb）使用的后台接口，不在公开文档里，可能随官方客户端更新而变化。
> 实测（2026-12）可用：
> - 读取：随笔 `GET /posts/{id}`、文章 `GET /articles/{id}`、日记 `GET /diaries/{id}`
> - 列表：`GET /posts/list?t=3`（随笔+文章）、`t=128`（日记）
> - 更新/新建：`POST /posts`（整篇 blogPost 对象，带 id 即更新，`changePostType: true` 可改类型）
> - 分类：`GET /v2/blog-category-types/{1随笔分类|2文章分类}/categories`、`POST /category/blog/{1|2}` 新建、`PUT /category/blog/{id}` 设可见
> - 合集：`GET /collections`、`POST /collections`、`DELETE /collections/{id}`，给博文设合集用 blogPost 的 `collectionIds`

### 笔记 frontmatter 字段

```yaml
---
type: 文章          # 随笔 / 文章 / 日记；不写默认随笔（兼容旧写法 cnblog_type）
categories:
  - 高数            # 分类：文章→文章分类，随笔→随笔分类；博客园没有会自动新建
collections:
  - 考研数学        # 合集：博客园没有会自动新建，写入博文 collectionIds
is_aigc: true       # 是否标注 AI 生成（博客园官方 AIGC 标识）
---
```

补充说明：

- 上传前会自动去掉 YAML frontmatter；正文中的 `[[笔记]]` wiki 链接会转成纯文本。
- 日记不支持分类和合集，插件会用 write API 日记模板新建；已有博文改类型时通过 `changePostType` 转换。
- 分类/合集按名称查找并自动创建；博客园上已有的分类名务必一致，否则会新建同名分类。
- 旧文章（文章）在 MetaWeblog 下无法 `editPost`（会报“随笔不存在”），所以更新统一走 write API。
