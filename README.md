# zhihu-api

一个极简的 Python 包，读取知乎公开数据。v0.3 起默认使用 `curl-cffi`，通过浏览器 TLS/JA3 指纹直连知乎公开接口，不再依赖已失效的 Jina Reader。

支持：

- 用户 `url_token` 与用户 `id` 互相查询
- 通过专栏文章 ID（或文章链接）获取文章标题、专栏标题、作者、专栏作者、发布时间

> 本项目只读取公开数据，不绕过登录或验证码。请遵守知乎服务条款并控制请求频率。

## 安装

```bash
pip install git+https://github.com/putianyi889/zhihu-api.git@v0.3.0
```

要求 Python 3.10+。唯一运行时依赖是 `curl-cffi`。

## 工作原理

默认 `source="curl_cffi"`：

- 用户标识：直连 `/api/v4/members/{id_or_url_token}?include=id,url_token,name`
- 文章元数据：直连 `/api/v4/articles/{id}?include=created,updated,title,author,url,column`
- 若文章接口返回 403，会回退请求 `zhuanlan.zhihu.com/p/{id}` 页面并解析内嵌 `js-initialData` JSON
- 使用 `chrome` 浏览器指纹；可通过 `impersonate` 更换，例如 `chrome124`、`safari17_0`
- 网络请求默认每 3 秒一次；可用 `reader_min_interval` 调整，设为 `0` 可关闭

仍保留旧数据源：

- `source="reader"`：Jina Reader，兼容性保留，不再默认
- `source="direct"`：Python 标准库 HTTP 客户端，不再默认

如果知乎要求登录态，传入浏览器 Cookie：

```python
client = ZhihuClient(cookie="z_c0=你的_token; ...")
```

注意：`curl-cffi` 依赖出口 IP 与浏览器指纹。若网络环境仍被知乎拦截，请更换出口或使用有效 Cookie。

## Python 用法

```python
from zhihu_api import ZhihuClient

client = ZhihuClient()

# url_token -> id
print(client.get_user_id("excited-vczh"))

# id -> url_token
print(client.get_url_token("0970f947b898ecc0ec035f9126dd4e08"))

# 同时拿到两个标识
user = client.get_user("excited-vczh")
print(user.id, user.url_token, user.name)

# 专栏文章元数据
article = client.get_article("140036646")
print(article.title)          # 文章标题
print(article.column_title)   # 专栏标题
print(article.author_name)    # 文章作者昵称
print(article.column_author)  # 专栏作者
print(article.time_text)      # 可读时间文本
print(article.published_at)   # UTC datetime
print(article.updated_at)     # UTC datetime
print(article.as_dict())
```

自定义指纹和 Cookie：

```python
client = ZhihuClient(
    impersonate="chrome124",
    cookie="z_c0=你的_token; ...",
    reader_min_interval=3.0,
)
```

也支持传入链接：

```python
client.get_user_id("https://www.zhihu.com/people/excited-vczh")
client.get_article("https://zhuanlan.zhihu.com/p/140036646")
```

模块级便捷函数：

```python
from zhihu_api import get_article, get_url_token, get_user_id

get_user_id("excited-vczh")
get_url_token("0970f947b898ecc0ec035f9126dd4e08")
get_article("140036646")
```

## 命令行

```bash
zhihu-api user-id excited-vczh
zhihu-api url-token 0970f947b898ecc0ec035f9126dd4e08
zhihu-api article 140036646

# 指定指纹
zhihu-api --impersonate chrome124 article 140036646

# 使用旧数据源
zhihu-api --source reader article 140036646
```

`article` 命令输出 JSON，包含 `title`、`column_title`、`author`、`time_text`、`published_at`、`updated_at` 等字段。全局选项支持 `--source`、`--impersonate`、`--cookie`、`--reader-api-key`、`--reader-min-interval`、`--timeout`。

## 时间字段说明

- 接口或页面内嵌 JSON 中的 `created` / `updated` 会转换为 UTC `datetime`，分别写入 `published_at` 和 `updated_at`。
- `time_text` 是按北京时间格式化的可读文本，`time_kind` 为“发布于”或“编辑于”。
- 若只能解析到页面文本中的“编辑于”，`published_at` 为 `None`，修改时间写入 `updated_at`，原始文本保留在 `time_text`。

## 开发

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
```

## License

[MIT](LICENSE)
