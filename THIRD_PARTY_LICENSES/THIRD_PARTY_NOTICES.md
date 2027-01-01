# 第三方声明（Third-Party Notices）

本文件列出 StablEdge Team 镜像里的第三方组件及其许可。许可原文在 [`THIRD_PARTY_LICENSES/`](THIRD_PARTY_LICENSES/)，或在镜像里的下列位置：

- Python 库：各库的 `*.dist-info` 目录
- Debian 系统包：`/usr/share/doc/<包名>/copyright`

本清单对应 0.4.6.3 版的镜像。构建提交：UB `7efd30b2`、DAB `26edf31f`、MH `4a9ef429`、网页 `a6af9c7d`。网关、DAB、MH 镜像里附的副本写的是较早的提交（UB `cbd1db2f`、网页 `104d155e`），第三方组件相同。

| 镜像 | 里面有什么 |
|---|---|
| 网关 | Caddy、Alpine 系统包 |
| 网页 | Caddy、Alpine 系统包、npm 包 |
| UB | Python、FFmpeg、Python 库、Debian 系统包 |
| DAB、MH | Python、Python 库、Debian 系统包 |
| updater | Python、Docker CLI、Docker Compose、osslsigncode、Python 库、Debian 系统包 |
| PostgreSQL | PostgreSQL、pgvector、gosu、Debian 系统包 |
| Redis | Redis、Alpine 系统包 |

以下组件都没有修改上游源码，网页图标除外（见「网页里的图标」）。

## 独立组件

### Caddy

- 版本：2.8.4（官方镜像 `caddy:2.8.4-alpine`）
- 用途：网关，以及网页的静态文件服务
- 许可：Apache-2.0
- 来源：<https://github.com/caddyserver/caddy>
- 许可原文：`THIRD_PARTY_LICENSES/components/caddy.txt`；编进去的 Go 模块见 `THIRD_PARTY_LICENSES/go-caddy.txt`

### Redis

- 版本：7.2.17（官方镜像 `redis:7.2.17-alpine`）
- 用途：缓存和任务队列
- 许可：BSD-3-Clause
- 来源：<https://github.com/redis/redis/tree/7.2.17>
- 许可原文：`THIRD_PARTY_LICENSES/components/redis-7.2.17.txt`；自带的 jemalloc、Lua、hiredis、hdr_histogram、fpconv、linenoise 见 `THIRD_PARTY_LICENSES/components/redis-bundled.txt`

### PostgreSQL

- 版本：16.16（镜像 `pgvector/pgvector:pg16`）
- 用途：数据库
- 许可：PostgreSQL License
- 来源：<https://www.postgresql.org/>
- 许可原文：`THIRD_PARTY_LICENSES/components/postgresql-16.txt`

### pgvector

- 版本：1.0.0
- 用途：PostgreSQL 的向量检索扩展
- 许可：PostgreSQL License
- 来源：<https://github.com/pgvector/pgvector>
- 许可原文：`THIRD_PARTY_LICENSES/components/pgvector.txt`

### gosu

- 版本：1.20
- 用途：PostgreSQL 镜像启动时切换用户
- 许可：Apache-2.0
- 来源：<https://github.com/tianon/gosu>
- 许可原文：`THIRD_PARTY_LICENSES/components/gosu.txt`

### FFmpeg

- 版本：7.1.1
- 用途：UB 检查上传的品牌背景视频，作为单独的程序调用
- 许可：LGPL-2.1-or-later；编译时没有开启 GPL、nonfree 和 version3 的部分
- 来源：<https://ffmpeg.org/releases/ffmpeg-7.1.1.tar.xz>
- 许可原文：UB 镜像 `/app/THIRD_PARTY/ffmpeg/`，里面还有编译参数和源码包的 SHA-256

### Docker CLI

- 版本：27.3.1（官方静态程序）
- 用途：updater 用它管理容器
- 许可：Apache-2.0
- 来源：<https://github.com/docker/cli/tree/v27.3.1>
- 许可原文：`THIRD_PARTY_LICENSES/components/docker-cli.txt`、`THIRD_PARTY_LICENSES/components/docker-cli-NOTICE.txt`；Go 模块见 `THIRD_PARTY_LICENSES/go-docker-cli.txt`

### Docker Compose

- 版本：2.40.3（官方程序）
- 用途：updater 用它管理容器
- 许可：Apache-2.0
- 来源：<https://github.com/docker/compose/tree/v2.40.3>
- 许可原文：`THIRD_PARTY_LICENSES/components/docker-compose.txt`、`THIRD_PARTY_LICENSES/components/docker-compose-NOTICE.txt`；Go 模块见 `THIRD_PARTY_LICENSES/go-docker-compose.txt`

### osslsigncode

- 版本：2.16（官方静态程序）
- 用途：updater 检查 Windows 安装包的代码签名，作为单独的程序调用
- 许可：GPL-3.0-or-later，附 OpenSSL 链接例外
- 来源：<https://github.com/mtrojnar/osslsigncode/tree/2.16>
- 许可原文：`THIRD_PARTY_LICENSES/components/osslsigncode.txt`、`THIRD_PARTY_LICENSES/components/osslsigncode-COPYING.txt`；updater 镜像 `/usr/share/doc/osslsigncode/` 里也有

### Python

- 版本：3.12（官方镜像 `python:3.12-slim-bookworm`）
- 用途：UB、DAB、MH、updater 的运行环境
- 许可：PSF-2.0
- 来源：<https://www.python.org/>
- 许可原文：镜像里的 `/usr/local/lib/python3.12/LICENSE.txt`

## Python 库

### UB（65 个）

| 名称 | 版本 | 许可 | 来源 |
|---|---|---|---|
| APScheduler | 3.11.3 | MIT | https://apscheduler.readthedocs.io/en/3.x/versionhistory.html |
| PyJWT | 2.13.0 | MIT | https://github.com/jpadilla/pyjwt |
| PyYAML | 6.0.3 | MIT | https://pyyaml.org/ |
| aiofiles | 24.1.0 | Apache-2.0 | https://github.com/Tinche/aiofiles |
| aiohappyeyeballs | 2.7.1 | PSF-2.0 | https://github.com/aio-libs/aiohappyeyeballs |
| aiohttp | 3.14.3 | Apache-2.0 AND MIT | https://github.com/aio-libs/aiohttp |
| aiosignal | 1.4.0 | Apache-2.0 | https://github.com/aio-libs/aiosignal |
| alibabacloud-credentials | 1.0.10 | Apache-2.0 | https://github.com/aliyun/credentials-python |
| alibabacloud-credentials-api | 1.0.1 | Apache-2.0 | https://github.com/aliyun/alibabacloud-gateway |
| alibabacloud-dysmsapi20170525 | 4.5.1 | Apache-2.0 | https://github.com/aliyun/alibabacloud-python-sdk |
| alibabacloud-gateway-spi | 0.0.4 | Apache-2.0 | https://github.com/aliyun/alibabacloud-gateway |
| alibabacloud-tea | 0.4.3 | Apache-2.0 | https://github.com/aliyun/tea-python |
| alibabacloud-tea-openapi | 0.4.5 | Apache-2.0 | https://github.com/aliyun/darabonba-openapi |
| alibabacloud-tea-util | 0.3.15 | Apache-2.0 | https://github.com/aliyun/tea-util/tree/master/python |
| aliyun-python-sdk-core | 2.16.0 | Apache-2.0 | https://github.com/aliyun/aliyun-openapi-python-sdk |
| aliyun-python-sdk-kms | 2.16.5 | Apache-2.0 | http://develop.aliyun.com/sdk/python |
| annotated-doc | 0.0.4 | MIT | https://github.com/fastapi/annotated-doc |
| annotated-types | 0.8.0 | MIT | https://github.com/annotated-types/annotated-types |
| anyio | 4.14.2 | MIT | https://anyio.readthedocs.io/en/stable/versionhistory.html |
| attrs | 26.1.0 | MIT | https://www.attrs.org/en/stable/changelog.html |
| certifi | 2026.7.22 | MPL-2.0 | https://github.com/certifi/python-certifi |
| cffi | 2.1.0 | MIT-0 | https://cffi.readthedocs.io/en/latest/whatsnew.html |
| charset-normalizer | 3.4.9 | MIT | https://github.com/jawah/charset_normalizer/blob/master/CHANGELOG.md |
| click | 8.4.2 | BSD-3-Clause | https://github.com/pallets/click/ |
| crcmod | 1.7 | MIT | http://crcmod.sourceforge.net/ |
| cryptography | 46.0.7 | Apache-2.0 OR BSD-3-Clause | https://github.com/pyca/cryptography |
| darabonba-core | 1.0.8 | Apache-2.0 | https://github.com/aliyun/tea-python |
| et_xmlfile | 2.0.0 | MIT | https://foss.heptapod.net/openpyxl/et_xmlfile |
| fastapi | 0.138.0 | MIT | https://github.com/fastapi/fastapi |
| frozenlist | 1.8.0 | Apache-2.0 | https://github.com/aio-libs/frozenlist |
| h11 | 0.16.0 | MIT | https://github.com/python-hyper/h11 |
| httpcore | 1.0.9 | BSD-3-Clause | https://www.encode.io/httpcore/ |
| httpx | 0.28.1 | BSD-3-Clause | https://github.com/encode/httpx |
| idna | 3.18 | BSD-3-Clause | https://github.com/kjd/idna |
| jieba | 0.42.1 | MIT | https://github.com/fxsjy/jieba |
| jmespath | 0.10.0 | MIT | https://github.com/jmespath/jmespath.py |
| lxml | 6.2.1 | BSD-3-Clause | https://lxml.de/ |
| multidict | 6.7.1 | Apache-2.0 | https://github.com/aio-libs/multidict |
| openpyxl | 3.1.5 | MIT | https://openpyxl.readthedocs.io |
| oss2 | 2.19.1 | MIT | http://oss.aliyun.com |
| pillow | 13.0.0 | MIT-CMU | https://python-pillow.org |
| pip | 25.0.1 | MIT | https://pip.pypa.io/ |
| propcache | 0.5.2 | Apache-2.0 | https://github.com/aio-libs/propcache |
| psycopg | 3.3.4 | LGPL-3.0-only | https://psycopg.org/ |
| psycopg-binary | 3.3.4 | LGPL-3.0-only | https://psycopg.org/ |
| psycopg-pool | 3.3.1 | LGPL-3.0-only | https://psycopg.org/ |
| pycparser | 3.0 | BSD-3-Clause | https://github.com/eliben/pycparser |
| pycryptodome | 3.23.0 | BSD-2-Clause AND Public-Domain | https://www.pycryptodome.org |
| pydantic | 2.13.4 | MIT | https://github.com/pydantic/pydantic |
| pydantic_core | 2.46.4 | MIT | https://github.com/pydantic |
| pypdf | 6.19.0 | BSD-3-Clause | https://github.com/py-pdf/pypdf |
| python-docx | 1.2.0 | MIT | https://github.com/python-openxml/python-docx |
| python-multipart | 0.0.32 | Apache-2.0 | https://github.com/Kludex/python-multipart |
| redis | 5.2.1 | MIT | https://github.com/redis/redis-py |
| requests | 2.34.2 | Apache-2.0 | https://github.com/psf/requests |
| rfc8785 | 0.1.4 | Apache-2.0 | https://pypi.org/project/rfc8785 |
| six | 1.17.0 | MIT | https://github.com/benjaminp/six |
| starlette | 1.3.1 | BSD-3-Clause | https://github.com/Kludex/starlette |
| typing-inspection | 0.4.2 | MIT | https://github.com/pydantic/typing-inspection |
| typing_extensions | 4.16.0 | PSF-2.0 | https://github.com/python/typing_extensions |
| tzlocal | 5.4.4 | MIT | https://github.com/regebro/tzlocal/blob/master/CHANGES.txt |
| urllib3 | 2.7.0 | MIT | https://github.com/urllib3/urllib3/blob/main/CHANGES.rst |
| uvicorn | 0.49.0 | BSD-3-Clause | https://uvicorn.dev/ |
| websocket-client | 1.9.0 | Apache-2.0 | https://github.com/websocket-client/websocket-client.git |
| yarl | 1.24.5 | Apache-2.0 | https://github.com/aio-libs/yarl |

### DAB（56 个）

| 名称 | 版本 | 许可 | 来源 |
|---|---|---|---|
| PyJWT | 2.12.1 | MIT | https://github.com/jpadilla/pyjwt |
| PyYAML | 6.0.3 | MIT | https://pyyaml.org/ |
| aliyun-python-sdk-core | 2.16.0 | Apache-2.0 | https://github.com/aliyun/aliyun-openapi-python-sdk |
| aliyun-python-sdk-kms | 2.16.5 | Apache-2.0 | http://develop.aliyun.com/sdk/python |
| annotated-doc | 0.0.4 | MIT | https://github.com/fastapi/annotated-doc |
| annotated-types | 0.7.0 | MIT | https://github.com/annotated-types/annotated-types |
| anyio | 4.13.0 | MIT | https://anyio.readthedocs.io/en/stable/versionhistory.html |
| certifi | 2026.4.22 | MPL-2.0 | https://github.com/certifi/python-certifi |
| cffi | 2.1.0 | MIT-0 | https://cffi.readthedocs.io/en/latest/whatsnew.html |
| charset-normalizer | 3.4.7 | MIT | https://github.com/jawah/charset_normalizer/blob/master/CHANGELOG.md |
| click | 8.3.3 | BSD-3-Clause | https://github.com/pallets/click/ |
| crcmod | 1.7 | MIT | http://crcmod.sourceforge.net/ |
| cryptography | 49.0.0 | Apache-2.0 OR BSD-3-Clause | https://github.com/pyca/cryptography |
| fastapi | 0.136.1 | MIT | https://github.com/fastapi/fastapi |
| gunicorn | 26.0.0 | MIT | https://gunicorn.org |
| h11 | 0.16.0 | MIT | https://github.com/python-hyper/h11 |
| httpcore | 1.0.9 | BSD-3-Clause | https://www.encode.io/httpcore/ |
| httptools | 0.7.1 | MIT | https://github.com/MagicStack/httptools |
| httpx | 0.28.1 | BSD-3-Clause | https://github.com/encode/httpx |
| idna | 3.13 | BSD-3-Clause | https://github.com/kjd/idna |
| jmespath | 0.10.0 | MIT | https://github.com/jmespath/jmespath.py |
| jsonpatch | 1.33 | BSD-3-Clause | https://github.com/stefankoegl/python-json-patch |
| jsonpointer | 3.1.1 | BSD-3-Clause | https://github.com/stefankoegl/python-json-pointer |
| langchain-core | 1.3.3 | MIT | https://docs.langchain.com/ |
| langchain-protocol | 0.0.15 | MIT | https://github.com/langchain-ai/agent-protocol/tree/main/streaming |
| langsmith | 0.8.3 | MIT | https://smith.langchain.com/ |
| orjson | 3.11.9 | MPL-2.0 AND (Apache-2.0 OR MIT) | https://github.com/ijl/orjson |
| oss2 | 2.19.1 | MIT | http://oss.aliyun.com |
| packaging | 26.2 | Apache-2.0 OR BSD-2-Clause | https://github.com/pypa/packaging |
| pillow | 12.2.0 | MIT-CMU | https://python-pillow.github.io |
| psycopg | 3.3.4 | LGPL-3.0-only | https://psycopg.org/ |
| psycopg-binary | 3.3.4 | LGPL-3.0-only | https://psycopg.org/ |
| psycopg-pool | 3.3.1 | LGPL-3.0-only | https://psycopg.org/ |
| pycparser | 3.0 | BSD-3-Clause | https://github.com/eliben/pycparser |
| pycryptodome | 3.23.0 | BSD-2-Clause AND Public-Domain | https://www.pycryptodome.org |
| pydantic | 2.13.4 | MIT | https://github.com/pydantic/pydantic |
| pydantic_core | 2.46.4 | MIT | https://github.com/pydantic |
| python-dotenv | 1.2.2 | BSD-3-Clause | https://github.com/theskumar/python-dotenv |
| requests | 2.33.1 | Apache-2.0 | https://github.com/psf/requests |
| requests-toolbelt | 1.0.0 | Apache-2.0 | https://toolbelt.readthedocs.io/ |
| rfc8785 | 0.1.4 | Apache-2.0 | https://pypi.org/project/rfc8785 |
| six | 1.17.0 | MIT | https://github.com/benjaminp/six |
| sse-starlette | 3.4.2 | BSD-3-Clause | https://github.com/sysid/sse-starlette |
| starlette | 1.0.0 | BSD-3-Clause | https://github.com/Kludex/starlette |
| tenacity | 9.1.4 | Apache-2.0 | https://github.com/jd/tenacity |
| typing-inspection | 0.4.2 | MIT | https://github.com/pydantic/typing-inspection |
| typing_extensions | 4.15.0 | PSF-2.0 | https://github.com/python/typing_extensions |
| urllib3 | 2.7.0 | MIT | https://github.com/urllib3/urllib3/blob/main/CHANGES.rst |
| uuid_utils | 0.14.1 | BSD-3-Clause | https://github.com/aminalaee/uuid-utils |
| uvicorn | 0.46.0 | BSD-3-Clause | https://uvicorn.dev/ |
| uvicorn-worker | 0.4.0 | BSD-3-Clause | https://github.com/Kludex/uvicorn-worker |
| uvloop | 0.22.1 | Apache-2.0 | https://pypi.org/project/uvloop/ |
| watchfiles | 1.1.1 | MIT | https://github.com/samuelcolvin/watchfiles |
| websockets | 16.0 | BSD-3-Clause | https://github.com/python-websockets/websockets |
| xxhash | 3.7.0 | BSD-2-Clause | https://github.com/ifduyue/python-xxhash |
| zstandard | 0.25.0 | BSD-3-Clause | https://github.com/indygreg/python-zstandard |

### MH（78 个）

| 名称 | 版本 | 许可 | 来源 |
|---|---|---|---|
| Mako | 1.3.11 | MIT | https://www.makotemplates.org/ |
| MarkupSafe | 3.0.3 | BSD-3-Clause | https://github.com/pallets/markupsafe/ |
| PyJWT | 2.13.0 | MIT | https://github.com/jpadilla/pyjwt |
| PyYAML | 6.0.3 | MIT | https://pyyaml.org/ |
| SQLAlchemy | 2.0.49 | MIT | https://www.sqlalchemy.org |
| alembic | 1.18.4 | MIT | https://alembic.sqlalchemy.org |
| aliyun-python-sdk-core | 2.16.0 | Apache-2.0 | https://github.com/aliyun/aliyun-openapi-python-sdk |
| aliyun-python-sdk-kms | 2.16.5 | Apache-2.0 | http://develop.aliyun.com/sdk/python |
| annotated-doc | 0.0.4 | MIT | https://github.com/fastapi/annotated-doc |
| annotated-types | 0.7.0 | MIT | https://github.com/annotated-types/annotated-types |
| anthropic | 0.96.0 | MIT | https://github.com/anthropics/anthropic-sdk-python |
| anyio | 4.13.0 | MIT | https://anyio.readthedocs.io/en/stable/versionhistory.html |
| asyncpg | 0.31.0 | Apache-2.0 | https://pypi.org/project/asyncpg/ |
| attrs | 26.1.0 | MIT | https://www.attrs.org/en/stable/changelog.html |
| certifi | 2026.2.25 | MPL-2.0 | https://github.com/certifi/python-certifi |
| cffi | 2.0.0 | MIT | https://cffi.readthedocs.io/en/latest/whatsnew.html |
| charset-normalizer | 3.4.7 | MIT | https://github.com/jawah/charset_normalizer/blob/master/CHANGELOG.md |
| click | 8.3.2 | BSD-3-Clause | https://github.com/pallets/click/ |
| crcmod | 1.7 | MIT | http://crcmod.sourceforge.net/ |
| cryptography | 47.0.0 | Apache-2.0 OR BSD-3-Clause | https://github.com/pyca/cryptography |
| distro | 1.9.0 | Apache-2.0 | https://github.com/python-distro/distro |
| docstring_parser | 0.18.0 | MIT | https://github.com/rr-/docstring_parser |
| fastapi | 0.136.0 | MIT | https://github.com/fastapi/fastapi |
| google-api-core | 2.36.0 | Apache-2.0 | https://github.com/googleapis/google-cloud-python/tree/main/packages/google-api-core |
| google-auth | 2.50.0 | Apache-2.0 | https://github.com/googleapis/google-auth-library-python |
| google-cloud-core | 2.7.0 | Apache-2.0 | https://github.com/googleapis/google-cloud-python/tree/main/packages/google-cloud-core |
| google-cloud-storage | 3.13.1 | Apache-2.0 | https://github.com/googleapis/google-cloud-python/tree/main/packages/google-cloud-storage |
| google-crc32c | 1.8.0 | Apache-2.0 | https://github.com/googleapis/python-crc32c |
| google-genai | 1.75.0 | Apache-2.0 | https://github.com/googleapis/python-genai |
| google-resumable-media | 2.10.2 | Apache-2.0 | https://github.com/googleapis/google-cloud-python/tree/main/packages/google-resumable-media |
| googleapis-common-protos | 1.75.3 | Apache-2.0 | https://github.com/googleapis/google-cloud-python/tree/main/packages/googleapis-common-protos |
| greenlet | 3.4.0 | MIT AND PSF-2.0 | https://greenlet.readthedocs.io |
| h11 | 0.16.0 | MIT | https://github.com/python-hyper/h11 |
| httpcore | 1.0.9 | BSD-3-Clause | https://www.encode.io/httpcore/ |
| httptools | 0.7.1 | MIT | https://github.com/MagicStack/httptools |
| httpx | 0.28.1 | BSD-3-Clause | https://github.com/encode/httpx |
| httpx-sse | 0.4.3 | MIT | https://github.com/florimondmanca/httpx-sse |
| idna | 3.11 | BSD-3-Clause | https://github.com/kjd/idna |
| jiter | 0.14.0 | MIT | https://github.com/pydantic/jiter/ |
| jmespath | 0.10.0 | MIT | https://github.com/jmespath/jmespath.py |
| jsonschema | 4.26.0 | MIT | https://github.com/python-jsonschema/jsonschema |
| jsonschema-specifications | 2025.9.1 | MIT | https://github.com/python-jsonschema/jsonschema-specifications |
| mcp | 1.28.1 | MIT | https://modelcontextprotocol.io |
| openai | 2.32.0 | Apache-2.0 | https://github.com/openai/openai-python |
| opentelemetry-api | 1.44.0 | Apache-2.0 | https://github.com/open-telemetry/opentelemetry-python/tree/main/opentelemetry-api |
| oss2 | 2.19.1 | MIT | http://oss.aliyun.com |
| pillow | 12.2.0 | MIT-CMU | https://python-pillow.github.io |
| proto-plus | 1.28.4 | Apache-2.0 | https://github.com/googleapis/google-cloud-python/tree/main/packages/proto-plus |
| protobuf | 7.36.1 | BSD-3-Clause | https://developers.google.com/protocol-buffers/ |
| pyasn1 | 0.6.3 | BSD-2-Clause | https://github.com/pyasn1/pyasn1 |
| pyasn1_modules | 0.4.2 | BSD-2-Clause | https://github.com/pyasn1/pyasn1-modules |
| pycparser | 3.0 | BSD-3-Clause | https://github.com/eliben/pycparser |
| pycryptodome | 3.23.0 | BSD-2-Clause AND Public-Domain | https://www.pycryptodome.org |
| pydantic | 2.13.1 | MIT | https://github.com/pydantic/pydantic |
| pydantic-settings | 2.14.0 | MIT | https://github.com/pydantic/pydantic-settings |
| pydantic_core | 2.46.1 | MIT | https://github.com/pydantic |
| python-dateutil | 2.9.0post0 | Apache-2.0 AND BSD-3-Clause | https://github.com/dateutil/dateutil |
| python-dotenv | 1.2.2 | BSD-3-Clause | https://github.com/theskumar/python-dotenv |
| python-multipart | 0.0.26 | Apache-2.0 | https://github.com/Kludex/python-multipart |
| redis | 7.4.0 | MIT | https://github.com/redis/redis-py |
| referencing | 0.37.0 | MIT | https://github.com/python-jsonschema/referencing |
| requests | 2.33.1 | Apache-2.0 | https://github.com/psf/requests |
| rpds-py | 2026.6.3 | MIT | https://github.com/crate-py/rpds |
| six | 1.17.0 | MIT | https://github.com/benjaminp/six |
| sniffio | 1.3.1 | MIT OR Apache-2.0 | https://github.com/python-trio/sniffio |
| sse-starlette | 3.4.5 | BSD-3-Clause | https://github.com/sysid/sse-starlette |
| starlette | 1.0.0 | BSD-3-Clause | https://github.com/Kludex/starlette |
| tenacity | 9.1.4 | Apache-2.0 | https://github.com/jd/tenacity |
| tinytag | 2.3.2 | MIT | https://github.com/tinytag/tinytag |
| tqdm | 4.67.3 | MPL-2.0 AND MIT | https://tqdm.github.io |
| typing-inspection | 0.4.2 | MIT | https://github.com/pydantic/typing-inspection |
| typing_extensions | 4.15.0 | PSF-2.0 | https://github.com/python/typing_extensions |
| urllib3 | 2.6.3 | MIT | https://github.com/urllib3/urllib3/blob/main/CHANGES.rst |
| uvicorn | 0.44.0 | BSD-3-Clause | https://uvicorn.dev/ |
| uvloop | 0.22.1 | Apache-2.0 | https://pypi.org/project/uvloop/ |
| volcengine-python-sdk | 5.0.27 | Apache-2.0 | https://github.com/volcengine/volcengine-python-sdk |
| watchfiles | 1.1.1 | MIT | https://github.com/samuelcolvin/watchfiles |
| websockets | 16.0 | BSD-3-Clause | https://github.com/python-websockets/websockets |

### updater（4 个）

| 名称 | 版本 | 许可 | 来源 |
|---|---|---|---|
| cffi | 2.1.1 | MIT-0 | https://pypi.org/project/cffi/ |
| cryptography | 51.0.1 | Apache-2.0 OR BSD-3-Clause | https://pypi.org/project/cryptography/ |
| pycparser | 3.12 | BSD-3-Clause | https://pypi.org/project/pycparser/ |
| pip | 25.0.1 | MIT | https://pypi.org/project/pip/ |

### Python 库里夹带的组件

UB、DAB 的 `psycopg-binary` 和 UB 的 `lxml` 是上游编好的安装包，里面带了下面这些库，没有修改。许可原文见 `THIRD_PARTY_LICENSES/python-bundled.txt`。`pillow` 带的图像库，许可在它自己的 `*.dist-info` 目录里。

| 名称 | 版本 | 许可 | 在哪个包里 |
|---|---|---|---|
| libiconv | 1.18 | LGPL-2.1-or-later | lxml |
| libxml2、libxslt、zlib | 2.14.6、1.1.43、1.4 | MIT、MIT、Zlib | lxml |
| keyutils（libkeyutils） | 1.5.8 | LGPL-2.0-or-later | psycopg-binary |
| libxcrypt | 4.5.2 | LGPL-2.1-or-later | psycopg-binary |
| PostgreSQL libpq | 18.0 | PostgreSQL | psycopg-binary |
| OpenSSL | 3.5.4 | Apache-2.0 | psycopg-binary |
| MIT Kerberos、libcom_err | 1.21.3、1.42.9 | MIT | psycopg-binary |
| OpenLDAP | 2.6.9 | OLDAP-2.8 | psycopg-binary |
| Cyrus SASL | 2.1.26 | BSD-4-Clause（卡内基梅隆大学版本） | psycopg-binary |
| PCRE | 8.32 | BSD-3-Clause | psycopg-binary |
| libselinux | 2.5 | 公有领域 | psycopg-binary |

## 网页的 npm 包（106 个）

按网页源码直接引用的包和它们的依赖列出；构建时会去掉用不到的代码，实际进入网页的可能更少。DOMPurify 有两种许可可选，本软件选用 Apache-2.0。原文见 `THIRD_PARTY_LICENSES/npm-web.txt`。

| 名称 | 版本 | 许可 | 来源 |
|---|---|---|---|
| @ant-design/cssinjs | 2.0.3 | MIT | https://www.npmjs.com/package/@ant-design/cssinjs |
| @ant-design/cssinjs-utils | 2.0.2 | MIT | https://www.npmjs.com/package/@ant-design/cssinjs-utils |
| @emotion/hash | 0.8.0 | MIT | https://www.npmjs.com/package/@emotion/hash |
| @emotion/unitless | 0.7.5 | MIT | https://www.npmjs.com/package/@emotion/unitless |
| @ant-design/fast-color | 3.0.0 | MIT | https://www.npmjs.com/package/@ant-design/fast-color |
| @ant-design/icons | 6.1.0 | MIT | https://www.npmjs.com/package/@ant-design/icons |
| @ant-design/icons-svg | 4.4.2 | MIT | https://www.npmjs.com/package/@ant-design/icons-svg |
| @ant-design/colors | 8.0.1 | MIT | https://www.npmjs.com/package/@ant-design/colors |
| @ant-design/react-slick | 2.0.0 | MIT | https://www.npmjs.com/package/@ant-design/react-slick |
| @babel/runtime | 7.28.6 | MIT | https://www.npmjs.com/package/@babel/runtime |
| @noble/hashes | 2.2.0 | MIT | https://www.npmjs.com/package/@noble/hashes |
| @rc-component/async-validator | 5.1.0 | MIT | https://www.npmjs.com/package/@rc-component/async-validator |
| @rc-component/cascader | 1.11.0 | MIT | https://www.npmjs.com/package/@rc-component/cascader |
| @rc-component/checkbox | 1.0.1 | MIT | https://www.npmjs.com/package/@rc-component/checkbox |
| @rc-component/collapse | 1.2.0 | MIT | https://www.npmjs.com/package/@rc-component/collapse |
| @rc-component/color-picker | 3.0.3 | MIT | https://www.npmjs.com/package/@rc-component/color-picker |
| @rc-component/context | 2.0.1 | MIT | https://www.npmjs.com/package/@rc-component/context |
| @rc-component/dialog | 1.8.0 | MIT | https://www.npmjs.com/package/@rc-component/dialog |
| @rc-component/drawer | 1.4.0 | MIT | https://www.npmjs.com/package/@rc-component/drawer |
| @rc-component/dropdown | 1.0.2 | MIT | https://www.npmjs.com/package/@rc-component/dropdown |
| @rc-component/form | 1.6.2 | MIT | https://www.npmjs.com/package/@rc-component/form |
| @rc-component/image | 1.6.0 | MIT | https://www.npmjs.com/package/@rc-component/image |
| @rc-component/input | 1.1.2 | MIT | https://www.npmjs.com/package/@rc-component/input |
| @rc-component/input-number | 1.6.2 | MIT | https://www.npmjs.com/package/@rc-component/input-number |
| @rc-component/mentions | 1.6.0 | MIT | https://www.npmjs.com/package/@rc-component/mentions |
| @rc-component/menu | 1.2.0 | MIT | https://www.npmjs.com/package/@rc-component/menu |
| @rc-component/mini-decimal | 1.1.0 | MIT | https://www.npmjs.com/package/@rc-component/mini-decimal |
| @rc-component/motion | 1.2.0 | MIT | https://www.npmjs.com/package/@rc-component/motion |
| @rc-component/mutate-observer | 2.0.1 | MIT | https://www.npmjs.com/package/@rc-component/mutate-observer |
| @rc-component/notification | 1.2.0 | MIT | https://www.npmjs.com/package/@rc-component/notification |
| @rc-component/overflow | 1.0.0 | MIT | https://www.npmjs.com/package/@rc-component/overflow |
| @rc-component/pagination | 1.2.0 | MIT | https://www.npmjs.com/package/@rc-component/pagination |
| @rc-component/picker | 1.9.0 | MIT | https://www.npmjs.com/package/@rc-component/picker |
| @rc-component/portal | 2.2.0 | MIT | https://www.npmjs.com/package/@rc-component/portal |
| @rc-component/progress | 1.0.2 | MIT | https://www.npmjs.com/package/@rc-component/progress |
| @rc-component/qrcode | 1.1.1 | MIT | https://www.npmjs.com/package/@rc-component/qrcode |
| @rc-component/rate | 1.0.1 | MIT | https://www.npmjs.com/package/@rc-component/rate |
| @rc-component/resize-observer | 1.1.1 | MIT | https://www.npmjs.com/package/@rc-component/resize-observer |
| @rc-component/segmented | 1.3.0 | MIT | https://www.npmjs.com/package/@rc-component/segmented |
| @rc-component/select | 1.5.1 | MIT | https://www.npmjs.com/package/@rc-component/select |
| @rc-component/slider | 1.0.1 | MIT | https://www.npmjs.com/package/@rc-component/slider |
| @rc-component/steps | 1.2.2 | MIT | https://www.npmjs.com/package/@rc-component/steps |
| @rc-component/switch | 1.0.3 | MIT | https://www.npmjs.com/package/@rc-component/switch |
| @rc-component/table | 1.9.1 | MIT | https://www.npmjs.com/package/@rc-component/table |
| @rc-component/tabs | 1.7.0 | MIT | https://www.npmjs.com/package/@rc-component/tabs |
| @rc-component/textarea | 1.1.2 | MIT | https://www.npmjs.com/package/@rc-component/textarea |
| @rc-component/tooltip | 1.4.0 | MIT | https://www.npmjs.com/package/@rc-component/tooltip |
| @rc-component/tour | 2.3.0 | MIT | https://www.npmjs.com/package/@rc-component/tour |
| @rc-component/tree | 1.1.0 | MIT | https://www.npmjs.com/package/@rc-component/tree |
| @rc-component/tree-select | 1.6.0 | MIT | https://www.npmjs.com/package/@rc-component/tree-select |
| @rc-component/trigger | 3.9.0 | MIT | https://www.npmjs.com/package/@rc-component/trigger |
| @rc-component/upload | 1.1.0 | MIT | https://www.npmjs.com/package/@rc-component/upload |
| @rc-component/util | 1.7.0 | MIT | https://www.npmjs.com/package/@rc-component/util |
| @rc-component/virtual-list | 1.0.2 | MIT | https://www.npmjs.com/package/@rc-component/virtual-list |
| @remix-run/router | 1.23.4 | MIT | https://www.npmjs.com/package/@remix-run/router |
| agent-base | 6.0.2 | MIT | https://www.npmjs.com/package/agent-base |
| antd | 6.2.1 | MIT | https://www.npmjs.com/package/antd |
| @ant-design/colors | 8.0.1 | MIT | https://www.npmjs.com/package/@ant-design/colors |
| @rc-component/motion | 1.1.6 | MIT | https://www.npmjs.com/package/@rc-component/motion |
| compute-scroll-into-view | 3.1.1 | MIT | https://www.npmjs.com/package/compute-scroll-into-view |
| scroll-into-view-if-needed | 3.1.0 | MIT | https://www.npmjs.com/package/scroll-into-view-if-needed |
| asynckit | 0.4.0 | MIT | https://www.npmjs.com/package/asynckit |
| axios | 1.19.0 | MIT | https://www.npmjs.com/package/axios |
| call-bind-apply-helpers | 1.0.2 | MIT | https://www.npmjs.com/package/call-bind-apply-helpers |
| clsx | 2.1.1 | MIT | https://www.npmjs.com/package/clsx |
| combined-stream | 1.0.8 | MIT | https://www.npmjs.com/package/combined-stream |
| csstype | 3.2.3 | MIT | https://www.npmjs.com/package/csstype |
| dayjs | 1.11.23 | MIT | https://www.npmjs.com/package/dayjs |
| debug | 4.4.3 | MIT | https://www.npmjs.com/package/debug |
| delayed-stream | 1.0.0 | MIT | https://www.npmjs.com/package/delayed-stream |
| dompurify | 3.4.14 | (MPL-2.0 OR Apache-2.0) | https://www.npmjs.com/package/dompurify |
| dunder-proto | 1.0.1 | MIT | https://www.npmjs.com/package/dunder-proto |
| es-define-property | 1.0.1 | MIT | https://www.npmjs.com/package/es-define-property |
| es-errors | 1.3.0 | MIT | https://www.npmjs.com/package/es-errors |
| es-object-atoms | 1.1.2 | MIT | https://www.npmjs.com/package/es-object-atoms |
| es-set-tostringtag | 2.1.0 | MIT | https://www.npmjs.com/package/es-set-tostringtag |
| follow-redirects | 1.16.0 | MIT | https://www.npmjs.com/package/follow-redirects |
| form-data | 4.0.6 | MIT | https://www.npmjs.com/package/form-data |
| function-bind | 1.1.2 | MIT | https://www.npmjs.com/package/function-bind |
| get-intrinsic | 1.3.0 | MIT | https://www.npmjs.com/package/get-intrinsic |
| get-proto | 1.0.1 | MIT | https://www.npmjs.com/package/get-proto |
| gopd | 1.2.0 | MIT | https://www.npmjs.com/package/gopd |
| has-symbols | 1.1.0 | MIT | https://www.npmjs.com/package/has-symbols |
| has-tostringtag | 1.0.2 | MIT | https://www.npmjs.com/package/has-tostringtag |
| hasown | 2.0.4 | MIT | https://www.npmjs.com/package/hasown |
| https-proxy-agent | 5.0.1 | MIT | https://www.npmjs.com/package/https-proxy-agent |
| is-mobile | 5.0.0 | MIT | https://www.npmjs.com/package/is-mobile |
| js-tokens | 4.0.0 | MIT | https://www.npmjs.com/package/js-tokens |
| json2mq | 0.2.0 | MIT | https://www.npmjs.com/package/json2mq |
| loose-envify | 1.4.0 | MIT | https://www.npmjs.com/package/loose-envify |
| marked | 15.0.12 | MIT | https://www.npmjs.com/package/marked |
| math-intrinsics | 1.1.0 | MIT | https://www.npmjs.com/package/math-intrinsics |
| mime-db | 1.52.0 | MIT | https://www.npmjs.com/package/mime-db |
| mime-types | 2.1.35 | MIT | https://www.npmjs.com/package/mime-types |
| ms | 2.1.3 | MIT | https://www.npmjs.com/package/ms |
| proxy-from-env | 2.1.0 | MIT | https://www.npmjs.com/package/proxy-from-env |
| react | 18.3.1 | MIT | https://www.npmjs.com/package/react |
| react-dom | 18.3.1 | MIT | https://www.npmjs.com/package/react-dom |
| react-is | 18.3.1 | MIT | https://www.npmjs.com/package/react-is |
| react-router | 6.30.6 | MIT | https://www.npmjs.com/package/react-router |
| react-router-dom | 6.30.6 | MIT | https://www.npmjs.com/package/react-router-dom |
| scheduler | 0.23.2 | MIT | https://www.npmjs.com/package/scheduler |
| string-convert | 0.2.1 | MIT | https://www.npmjs.com/package/string-convert |
| stylis | 4.3.6 | MIT | https://www.npmjs.com/package/stylis |
| throttle-debounce | 5.0.2 | MIT | https://www.npmjs.com/package/throttle-debounce |
| zustand | 5.0.10 | MIT | https://www.npmjs.com/package/zustand |

## 网页里的图标

- 模型和部署工具的图标：来自 lobe-icons、llama.cpp、LocalAI、LiteLLM（MIT）和 simple-icons（CC0-1.0），转成了单色位图。原文见 `THIRD_PARTY_LICENSES/web-icons.txt`。
- 通讯录平台的标志（飞书、钉钉、企业微信、Slack 等）：商标属于各自的公司，只用来标明对应的平台。

## Go 模块

### Caddy（123 个）

| 模块 | 版本 | 许可 |
|---|---|---|
| filippo.io/edwards25519 | v1.1.0 | BSD-3-Clause |
| github.com/BurntSushi/toml | v1.3.2 | MIT |
| github.com/Masterminds/goutils | v1.1.1 | Apache-2.0 |
| github.com/Masterminds/semver/v3 | v3.2.0 | MIT |
| github.com/Masterminds/sprig/v3 | v3.2.3 | MIT |
| github.com/alecthomas/chroma/v2 | v2.13.0 | MIT |
| github.com/antlr4-go/antlr/v4 | v4.13.0 | BSD-3-Clause |
| github.com/aryann/difflib | v0.0.0-20210328193216-ff5ff6dc229b | MIT |
| github.com/beorn7/perks | v1.0.1 | MIT |
| github.com/caddyserver/caddy/v2 | v2.8.4 | Apache-2.0 |
| github.com/caddyserver/certmagic | v0.21.3 | Apache-2.0 |
| github.com/caddyserver/zerossl | v0.1.3 | MIT |
| github.com/cenkalti/backoff/v4 | v4.2.1 | MIT |
| github.com/cespare/xxhash/v2 | v2.2.0 | MIT |
| github.com/chzyer/readline | v1.5.1 | MIT |
| github.com/cpuguy83/go-md2man/v2 | v2.0.3 | MIT |
| github.com/dlclark/regexp2 | v1.11.0 | MIT |
| github.com/dustin/go-humanize | v1.0.1 | MIT |
| github.com/felixge/httpsnoop | v1.0.4 | MIT |
| github.com/fxamacker/cbor/v2 | v2.6.0 | MIT |
| github.com/go-chi/chi/v5 | v5.0.12 | MIT |
| github.com/go-jose/go-jose/v3 | v3.0.3 | Apache-2.0 / BSD-3-Clause |
| github.com/go-kit/kit | v0.13.0 | MIT |
| github.com/go-kit/log | v0.2.1 | MIT |
| github.com/go-logfmt/logfmt | v0.6.0 | MIT |
| github.com/go-logr/logr | v1.4.1 | Apache-2.0 |
| github.com/go-logr/stdr | v1.2.2 | Apache-2.0 |
| github.com/go-sql-driver/mysql | v1.7.1 | MPL-2.0 |
| github.com/google/cel-go | v0.20.1 | Apache-2.0 / BSD-3-Clause |
| github.com/google/certificate-transparency-go | v1.1.8-0.20240110162603-74a5dd331745 | Apache-2.0 |
| github.com/google/go-tpm | v0.9.0 | Apache-2.0 |
| github.com/google/go-tspi | v0.3.0 | Apache-2.0 |
| github.com/google/uuid | v1.6.0 | BSD-3-Clause |
| github.com/grpc-ecosystem/grpc-gateway/v2 | v2.18.0 | BSD-3-Clause |
| github.com/huandu/xstrings | v1.3.3 | MIT |
| github.com/imdario/mergo | v0.3.12 | BSD-3-Clause |
| github.com/jackc/chunkreader/v2 | v2.0.1 | MIT |
| github.com/jackc/pgconn | v1.14.3 | MIT |
| github.com/jackc/pgio | v1.0.0 | MIT |
| github.com/jackc/pgpassfile | v1.0.0 | MIT |
| github.com/jackc/pgproto3/v2 | v2.3.3 | MIT |
| github.com/jackc/pgservicefile | v0.0.0-20221227161230-091c0ba34f0a | MIT |
| github.com/jackc/pgtype | v1.14.0 | MIT |
| github.com/jackc/pgx/v4 | v4.18.3 | MIT |
| github.com/klauspost/compress | v1.17.8 | Apache-2.0 / BSD-3-Clause / MIT |
| github.com/klauspost/cpuid/v2 | v2.2.7 | MIT |
| github.com/libdns/libdns | v0.2.2 | MIT |
| github.com/manifoldco/promptui | v0.9.0 | BSD-3-Clause |
| github.com/mattn/go-colorable | v0.1.13 | MIT |
| github.com/mattn/go-isatty | v0.0.20 | MIT |
| github.com/mgutz/ansi | v0.0.0-20200706080929-d51e80ef957d | MIT |
| github.com/mholt/acmez/v2 | v2.0.1 | Apache-2.0 |
| github.com/miekg/dns | v1.1.59 | BSD-3-Clause |
| github.com/mitchellh/copystructure | v1.2.0 | MIT |
| github.com/mitchellh/go-ps | v1.0.0 | MIT |
| github.com/mitchellh/reflectwalk | v1.0.2 | MIT |
| github.com/pires/go-proxyproto | v0.7.0 | Apache-2.0 |
| github.com/pkg/errors | v0.9.1 | BSD-2-Clause |
| github.com/prometheus/client_golang | v1.19.1 | Apache-2.0 |
| github.com/prometheus/client_model | v0.5.0 | Apache-2.0 |
| github.com/prometheus/common | v0.48.0 | Apache-2.0 |
| github.com/prometheus/procfs | v0.12.0 | Apache-2.0 |
| github.com/quic-go/qpack | v0.4.0 | MIT |
| github.com/quic-go/quic-go | v0.44.0 | MIT |
| github.com/rs/xid | v1.5.0 | MIT |
| github.com/russross/blackfriday/v2 | v2.1.0 | BSD-2-Clause |
| github.com/shopspring/decimal | v1.2.0 | MIT |
| github.com/shurcooL/sanitized_anchor_name | v1.0.0 | MIT |
| github.com/sirupsen/logrus | v1.9.3 | MIT |
| github.com/slackhq/nebula | v1.6.1 | MIT |
| github.com/smallstep/certificates | v0.26.1 | Apache-2.0 |
| github.com/smallstep/go-attestation | v0.4.4-0.20240109183208-413678f90935 | Apache-2.0 |
| github.com/smallstep/nosql | v0.6.1 | Apache-2.0 |
| github.com/smallstep/pkcs7 | v0.0.0-20231024181729-3b98ecc1ca81 | MIT |
| github.com/smallstep/scep | v0.0.0-20231024192529-aee96d7ad34d | MIT |
| github.com/smallstep/truststore | v0.13.0 | Apache-2.0 |
| github.com/spf13/cast | v1.4.1 | MIT |
| github.com/spf13/cobra | v1.8.0 | Apache-2.0 |
| github.com/spf13/pflag | v1.0.5 | BSD-3-Clause |
| github.com/stoewer/go-strcase | v1.2.0 | MIT |
| github.com/tailscale/tscert | v0.0.0-20240517230440-bbccfbf48933 | BSD-3-Clause |
| github.com/urfave/cli | v1.22.14 | MIT |
| github.com/x448/float16 | v0.8.4 | MIT |
| github.com/yuin/goldmark | v1.7.1 | MIT |
| github.com/yuin/goldmark-highlighting/v2 | v2.0.0-20230729083705-37449abec8cc | MIT |
| github.com/zeebo/blake3 | v0.2.3 | CC0-1.0 |
| go.etcd.io/bbolt | v1.3.9 | MIT |
| go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp | v0.49.0 | Apache-2.0 |
| go.opentelemetry.io/contrib/propagators/autoprop | v0.42.0 | Apache-2.0 |
| go.opentelemetry.io/contrib/propagators/aws | v1.17.0 | Apache-2.0 |
| go.opentelemetry.io/contrib/propagators/b3 | v1.17.0 | Apache-2.0 |
| go.opentelemetry.io/contrib/propagators/jaeger | v1.17.0 | Apache-2.0 |
| go.opentelemetry.io/contrib/propagators/ot | v1.17.0 | Apache-2.0 |
| go.opentelemetry.io/otel | v1.24.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlptrace | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/metric | v1.24.0 | Apache-2.0 |
| go.opentelemetry.io/otel/sdk | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/trace | v1.24.0 | Apache-2.0 |
| go.opentelemetry.io/proto/otlp | v1.0.0 | Apache-2.0 |
| go.step.sm/cli-utils | v0.9.0 | Apache-2.0 / BSD-2-Clause |
| go.step.sm/crypto | v0.45.0 | Apache-2.0 / BSD-2-Clause |
| go.step.sm/linkedca | v0.20.1 | Apache-2.0 |
| go.uber.org/automaxprocs | v1.5.3 | MIT |
| go.uber.org/multierr | v1.11.0 | MIT |
| go.uber.org/zap | v1.27.0 | MIT |
| go.uber.org/zap/exp | v0.2.0 | MIT（同一仓库的 zap） |
| golang.org/x/crypto | v0.23.0 | BSD-3-Clause |
| golang.org/x/crypto/x509roots/fallback | v0.0.0-20240507223354-67b13616a595 | BSD-3-Clause |
| golang.org/x/exp | v0.0.0-20240506185415-9bf2ced13842 | BSD-3-Clause |
| golang.org/x/net | v0.25.0 | BSD-3-Clause |
| golang.org/x/sync | v0.7.0 | BSD-3-Clause |
| golang.org/x/sys | v0.20.0 | BSD-3-Clause |
| golang.org/x/term | v0.20.0 | BSD-3-Clause |
| golang.org/x/text | v0.15.0 | BSD-3-Clause |
| golang.org/x/time | v0.5.0 | BSD-3-Clause |
| google.golang.org/genproto/googleapis/api | v0.0.0-20240506185236-b8a5c65736ae | Apache-2.0 |
| google.golang.org/genproto/googleapis/rpc | v0.0.0-20240429193739-8cf5692501f6 | Apache-2.0 |
| google.golang.org/grpc | v1.63.2 | Apache-2.0 |
| google.golang.org/protobuf | v1.34.1 | BSD-3-Clause |
| gopkg.in/natefinch/lumberjack.v2 | v2.2.1 | MIT |
| gopkg.in/yaml.v3 | v3.0.1 | Apache-2.0 / MIT |
| stdlib | go1.22.3 | BSD-3-Clause |

### Docker CLI（按上游源码自带的依赖列出，实际编进去的可能更少）（91 个）

| 模块 | 版本 | 许可 |
|---|---|---|
| dario.cat/mergo | v1.0.1 | BSD-3-Clause |
| github.com/AdaLogics/go-fuzz-headers | v0.0.0-20230811130428-ced1acdcaa24 | Apache-2.0 |
| github.com/Azure/go-ansiterm | v0.0.0-20210617225240-d185dfc1b5a1 | MIT |
| github.com/Microsoft/go-winio | v0.6.2 | MIT |
| github.com/beorn7/perks | v1.0.1 | MIT |
| github.com/cenkalti/backoff/v4 | v4.2.1 | MIT |
| github.com/cespare/xxhash/v2 | v2.2.0 | MIT |
| github.com/containerd/log | v0.1.0 | Apache-2.0 |
| github.com/containerd/platforms | v0.2.1 | Apache-2.0 |
| github.com/creack/pty | v1.1.21 | MIT |
| github.com/distribution/reference | v0.6.0 | Apache-2.0 |
| github.com/docker/cli-docs-tool | v0.8.0 | Apache-2.0 |
| github.com/docker/distribution | v2.8.3+incompatible | Apache-2.0 |
| github.com/docker/docker | v27.3.0+incompatible | Apache-2.0 / MIT |
| github.com/docker/docker-credential-helpers | v0.8.2 | MIT |
| github.com/docker/go | v1.5.1-1.0.20160303222718-d30aec9fd63c | BSD-3-Clause |
| github.com/docker/go-connections | v0.5.0 | Apache-2.0 |
| github.com/docker/go-events | v0.0.0-20190806004212-e31b211e4f1c | Apache-2.0 |
| github.com/docker/go-metrics | v0.0.1 | Apache-2.0 / CC-BY-SA-4.0 |
| github.com/docker/go-units | v0.5.0 | Apache-2.0 |
| github.com/felixge/httpsnoop | v1.0.4 | MIT |
| github.com/fvbommel/sortorder | v1.1.0 | MIT |
| github.com/go-jose/go-jose/v3 | v3.0.3 | Apache-2.0 / BSD-3-Clause |
| github.com/go-logr/logr | v1.4.1 | Apache-2.0 |
| github.com/go-logr/stdr | v1.2.2 | Apache-2.0 |
| github.com/go-viper/mapstructure/v2 | v2.0.0 | MIT |
| github.com/gogo/protobuf | v1.3.2 | BSD-3-Clause |
| github.com/golang/protobuf | v1.5.4 | BSD-3-Clause |
| github.com/google/go-cmp | v0.6.0 | BSD-3-Clause |
| github.com/google/shlex | v0.0.0-20191202100458-e7afc7fbc510 | Apache-2.0 |
| github.com/gorilla/mux | v1.8.1 | BSD-3-Clause |
| github.com/grpc-ecosystem/grpc-gateway/v2 | v2.16.0 | BSD-3-Clause |
| github.com/inconshreveable/mousetrap | v1.1.0 | Apache-2.0 |
| github.com/klauspost/compress | v1.17.9 | Apache-2.0 / BSD-3-Clause / MIT |
| github.com/mattn/go-runewidth | v0.0.15 | MIT |
| github.com/matttproud/golang_protobuf_extensions | v1.0.4 | Apache-2.0 |
| github.com/miekg/pkcs11 | v1.1.1 | BSD-3-Clause |
| github.com/moby/docker-image-spec | v1.3.1 | Apache-2.0 |
| github.com/moby/patternmatcher | v0.6.0 | Apache-2.0 |
| github.com/moby/swarmkit/v2 | v2.0.0-20240611172349-ea1a7cec35cb | Apache-2.0 |
| github.com/moby/sys/sequential | v0.6.0 | Apache-2.0 |
| github.com/moby/sys/signal | v0.7.1 | Apache-2.0 |
| github.com/moby/sys/symlink | v0.3.0 | Apache-2.0 / BSD-3-Clause |
| github.com/moby/sys/user | v0.3.0 | Apache-2.0 |
| github.com/moby/sys/userns | v0.1.0 | Apache-2.0 |
| github.com/moby/term | v0.5.0 | Apache-2.0 |
| github.com/morikuni/aec | v1.0.0 | MIT |
| github.com/opencontainers/go-digest | v1.0.0 | Apache-2.0 / CC-BY-SA-4.0 |
| github.com/opencontainers/image-spec | v1.1.0 | Apache-2.0 |
| github.com/pkg/browser | v0.0.0-20240102092130-5ac0b6a4141c | BSD-2-Clause |
| github.com/pkg/errors | v0.9.1 | BSD-2-Clause |
| github.com/prometheus/client_golang | v1.17.0 | Apache-2.0 |
| github.com/prometheus/client_model | v0.5.0 | Apache-2.0 |
| github.com/prometheus/common | v0.44.0 | Apache-2.0 |
| github.com/prometheus/procfs | v0.15.1 | Apache-2.0 |
| github.com/rivo/uniseg | v0.2.0 | MIT |
| github.com/sirupsen/logrus | v1.9.3 | MIT |
| github.com/spf13/cobra | v1.8.1 | Apache-2.0 |
| github.com/spf13/pflag | v1.0.5 | BSD-3-Clause |
| github.com/stretchr/testify | v1.9.0 | MIT |
| github.com/theupdateframework/notary | v0.7.1-0.20210315103452-bf96a202a09a | Apache-2.0 / BSD-3-Clause |
| github.com/tonistiigi/go-rosetta | v0.0.0-20200727161949-f79598599c5d | MIT |
| github.com/xeipuuv/gojsonpointer | v0.0.0-20190905194746-02993c407bfb | Apache-2.0 |
| github.com/xeipuuv/gojsonreference | v0.0.0-20180127040603-bd5ef7bd5415 | Apache-2.0 |
| github.com/xeipuuv/gojsonschema | v1.2.0 | Apache-2.0 |
| go.etcd.io/etcd/raft/v3 | v3.5.6 | Apache-2.0 |
| go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp | v0.46.1 | Apache-2.0 |
| go.opentelemetry.io/otel | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc | v0.44.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlptrace | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/metric | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/sdk | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/sdk/metric | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/otel/trace | v1.21.0 | Apache-2.0 |
| go.opentelemetry.io/proto/otlp | v1.0.0 | Apache-2.0 |
| golang.org/x/crypto | v0.26.0 | BSD-3-Clause |
| golang.org/x/net | v0.28.0 | BSD-3-Clause |
| golang.org/x/sync | v0.8.0 | BSD-3-Clause |
| golang.org/x/sys | v0.24.0 | BSD-3-Clause |
| golang.org/x/term | v0.23.0 | BSD-3-Clause |
| golang.org/x/text | v0.17.0 | BSD-3-Clause |
| golang.org/x/time | v0.6.0 | BSD-3-Clause |
| google.golang.org/genproto/googleapis/api | v0.0.0-20240123012728-ef4313101c80 | Apache-2.0 |
| google.golang.org/genproto/googleapis/rpc | v0.0.0-20240123012728-ef4313101c80 | Apache-2.0 |
| google.golang.org/grpc | v1.62.0 | Apache-2.0 |
| google.golang.org/protobuf | v1.33.0 | BSD-3-Clause |
| gopkg.in/yaml.v2 | v2.4.0 | Apache-2.0 / MIT |
| gotest.tools/v3 | v3.5.1 | Apache-2.0 / BSD-3-Clause |
| tags.cncf.io/container-device-interface | v0.8.0 | Apache-2.0 |

### Docker Compose（180 个）

| 模块 | 版本 | 许可 |
|---|---|---|
| github.com/AlecAivazis/survey/v2 | v2.3.7 | MIT |
| github.com/DefangLabs/secret-detector | v0.0.0-20250403165618-22662109213e | Apache-2.0 |
| github.com/Masterminds/semver/v3 | v3.4.0 | MIT |
| github.com/acarl005/stripansi | v0.0.0-20180116102854-5a71ef0e047d | MIT |
| github.com/apparentlymart/go-textseg/v15 | v15.0.0 | Apache-2.0 / MIT / Unicode-DFS-2016 |
| github.com/aws/aws-sdk-go-v2 | v1.30.3 | Apache-2.0 / BSD-3-Clause |
| github.com/aws/aws-sdk-go-v2/config | v1.27.27 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/credentials | v1.17.27 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/feature/ec2/imds | v1.16.11 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/internal/configsources | v1.3.15 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/internal/endpoints/v2 | v2.6.15 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/internal/ini | v1.8.0 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding | v1.11.3 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/service/internal/presigned-url | v1.11.17 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/service/sso | v1.22.4 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/service/ssooidc | v1.26.4 | Apache-2.0 |
| github.com/aws/aws-sdk-go-v2/service/sts | v1.30.3 | Apache-2.0 |
| github.com/aws/smithy-go | v1.20.3 | Apache-2.0 / BSD-3-Clause |
| github.com/beorn7/perks | v1.0.1 | MIT |
| github.com/buger/goterm | v1.0.4 | MIT |
| github.com/cenkalti/backoff/v4 | v4.3.0 | MIT |
| github.com/cespare/xxhash/v2 | v2.3.0 | MIT |
| github.com/compose-spec/compose-go/v2 | v2.9.1 | Apache-2.0 / MIT |
| github.com/containerd/console | v1.0.5 | Apache-2.0 |
| github.com/containerd/containerd/api | v1.9.0 | Apache-2.0 |
| github.com/containerd/containerd/v2 | v2.1.4 | Apache-2.0 |
| github.com/containerd/continuity | v0.4.5 | Apache-2.0 |
| github.com/containerd/errdefs | v1.0.0 | Apache-2.0 |
| github.com/containerd/errdefs/pkg | v0.3.0 | Apache-2.0 |
| github.com/containerd/log | v0.1.0 | Apache-2.0 |
| github.com/containerd/platforms | v1.0.0-rc.1 | Apache-2.0 |
| github.com/containerd/ttrpc | v1.2.7 | Apache-2.0 |
| github.com/containerd/typeurl/v2 | v2.2.3 | Apache-2.0 |
| github.com/davecgh/go-spew | v1.1.1 | ISC |
| github.com/distribution/reference | v0.6.0 | Apache-2.0 |
| github.com/docker/buildx | v0.29.1 | Apache-2.0 / MPL-2.0 |
| github.com/docker/cli | v28.5.1+incompatible | Apache-2.0 / BSD-3-Clause |
| github.com/docker/cli-docs-tool | v0.10.0 | Apache-2.0 |
| github.com/docker/distribution | v2.8.3+incompatible | Apache-2.0 |
| github.com/docker/docker | v28.5.1+incompatible | Apache-2.0 / MIT |
| github.com/docker/docker-credential-helpers | v0.9.3 | MIT |
| github.com/docker/go | v1.5.1-1.0.20160303222718-d30aec9fd63c | BSD-3-Clause |
| github.com/docker/go-connections | v0.6.0 | Apache-2.0 |
| github.com/docker/go-metrics | v0.0.1 | Apache-2.0 / CC-BY-SA-4.0 |
| github.com/docker/go-units | v0.5.0 | Apache-2.0 |
| github.com/eiannone/keyboard | v0.0.0-20220611211555-0d226195f203 | MIT |
| github.com/emicklei/go-restful/v3 | v3.11.0 | MIT |
| github.com/felixge/httpsnoop | v1.0.4 | MIT |
| github.com/fvbommel/sortorder | v1.1.0 | MIT |
| github.com/fxamacker/cbor/v2 | v2.7.0 | MIT |
| github.com/go-logr/logr | v1.4.3 | Apache-2.0 |
| github.com/go-logr/stdr | v1.2.2 | Apache-2.0 |
| github.com/go-openapi/jsonpointer | v0.21.0 | Apache-2.0 |
| github.com/go-openapi/jsonreference | v0.20.2 | Apache-2.0 |
| github.com/go-openapi/swag | v0.23.0 | Apache-2.0 |
| github.com/go-viper/mapstructure/v2 | v2.4.0 | MIT |
| github.com/gofrs/flock | v0.12.1 | BSD-3-Clause |
| github.com/gogo/protobuf | v1.3.2 | BSD-3-Clause |
| github.com/golang-jwt/jwt/v5 | v5.2.2 | MIT |
| github.com/golang/protobuf | v1.5.4 | BSD-3-Clause |
| github.com/google/gnostic-models | v0.6.8 | Apache-2.0 |
| github.com/google/go-cmp | v0.7.0 | BSD-3-Clause |
| github.com/google/gofuzz | v1.2.0 | Apache-2.0 |
| github.com/google/shlex | v0.0.0-20191202100458-e7afc7fbc510 | Apache-2.0 |
| github.com/google/uuid | v1.6.0 | BSD-3-Clause |
| github.com/gorilla/mux | v1.8.1 | BSD-3-Clause |
| github.com/gorilla/websocket | v1.5.0 | BSD-2-Clause |
| github.com/grpc-ecosystem/grpc-gateway/v2 | v2.26.1 | BSD-3-Clause |
| github.com/hashicorp/errwrap | v1.1.0 | MPL-2.0 |
| github.com/hashicorp/go-cleanhttp | v0.5.2 | MPL-2.0 |
| github.com/hashicorp/go-multierror | v1.1.1 | MPL-2.0 |
| github.com/hashicorp/go-version | v1.7.0 | MPL-2.0 |
| github.com/in-toto/in-toto-golang | v0.9.0 | Apache-2.0 |
| github.com/inhies/go-bytesize | v0.0.0-20220417184213-4913239db9cf | BSD-3-Clause |
| github.com/jonboulle/clockwork | v0.5.0 | Apache-2.0 |
| github.com/josharian/intern | v1.0.0 | MIT |
| github.com/json-iterator/go | v1.1.12 | MIT |
| github.com/kballard/go-shellquote | v0.0.0-20180428030007-95032a82bc51 | MIT |
| github.com/klauspost/compress | v1.18.0 | Apache-2.0 / BSD-3-Clause / MIT |
| github.com/mailru/easyjson | v0.7.7 | MIT |
| github.com/mattn/go-colorable | v0.1.13 | MIT |
| github.com/mattn/go-isatty | v0.0.20 | MIT |
| github.com/mattn/go-runewidth | v0.0.16 | MIT |
| github.com/mattn/go-shellwords | v1.0.12 | MIT |
| github.com/mgutz/ansi | v0.0.0-20170206155736-9520e82c474b | MIT |
| github.com/mitchellh/hashstructure/v2 | v2.0.2 | MIT |
| github.com/moby/buildkit | v0.25.1 | Apache-2.0 |
| github.com/moby/docker-image-spec | v1.3.1 | Apache-2.0 |
| github.com/moby/go-archive | v0.1.0 | Apache-2.0 |
| github.com/moby/locker | v1.0.1 | Apache-2.0 |
| github.com/moby/patternmatcher | v0.6.0 | Apache-2.0 |
| github.com/moby/spdystream | v0.5.0 | Apache-2.0 |
| github.com/moby/sys/atomicwriter | v0.1.0 | Apache-2.0 |
| github.com/moby/sys/capability | v0.4.0 | BSD-2-Clause |
| github.com/moby/sys/mountinfo | v0.7.2 | Apache-2.0 |
| github.com/moby/sys/sequential | v0.6.0 | Apache-2.0 |
| github.com/moby/sys/signal | v0.7.1 | Apache-2.0 |
| github.com/moby/sys/symlink | v0.3.0 | Apache-2.0 / BSD-3-Clause |
| github.com/moby/sys/user | v0.4.0 | Apache-2.0 |
| github.com/moby/sys/userns | v0.1.0 | Apache-2.0 |
| github.com/moby/term | v0.5.2 | Apache-2.0 |
| github.com/modern-go/concurrent | v0.0.0-20180306012644-bacd9c7ef1dd | Apache-2.0 |
| github.com/modern-go/reflect2 | v1.0.2 | Apache-2.0 |
| github.com/morikuni/aec | v1.0.0 | MIT |
| github.com/munnerz/goautoneg | v0.0.0-20191010083416-a7dc8b61c822 | BSD-3-Clause |
| github.com/mxk/go-flowrate | v0.0.0-20140419014527-cca7078d478f | BSD-3-Clause |
| github.com/opencontainers/go-digest | v1.0.0 | Apache-2.0 / CC-BY-SA-4.0 |
| github.com/opencontainers/image-spec | v1.1.1 | Apache-2.0 |
| github.com/pelletier/go-toml | v1.9.5 | Apache-2.0 / MIT |
| github.com/pkg/errors | v0.9.1 | BSD-2-Clause |
| github.com/planetscale/vtprotobuf | v0.6.1-0.20240319094008-0393e58bdf10 | BSD-3-Clause / MIT |
| github.com/pmezard/go-difflib | v1.0.0 | BSD-3-Clause |
| github.com/prometheus/client_golang | v1.22.0 | Apache-2.0 / BSD-3-Clause |
| github.com/prometheus/client_model | v0.6.1 | Apache-2.0 |
| github.com/prometheus/common | v0.62.0 | Apache-2.0 |
| github.com/prometheus/procfs | v0.15.1 | Apache-2.0 |
| github.com/rivo/uniseg | v0.2.0 | MIT |
| github.com/santhosh-tekuri/jsonschema/v6 | v6.0.1 | Apache-2.0 |
| github.com/secure-systems-lab/go-securesystemslib | v0.6.0 | MIT |
| github.com/serialx/hashring | v0.0.0-20200727003509-22c0c7ab6b1b | MIT |
| github.com/shibumi/go-pathspec | v1.3.0 | Apache-2.0 |
| github.com/sirupsen/logrus | v1.9.3 | MIT |
| github.com/skratchdot/open-golang | v0.0.0-20200116055534-eef842397966 | MIT |
| github.com/spf13/cobra | v1.10.1 | Apache-2.0 |
| github.com/spf13/pflag | v1.0.10 | BSD-3-Clause |
| github.com/stretchr/testify | v1.11.1 | MIT |
| github.com/theupdateframework/notary | v0.7.0 | Apache-2.0 / BSD-3-Clause |
| github.com/tilt-dev/fsnotify | v1.4.8-0.20220602155310-fff9c274a375 | BSD-3-Clause |
| github.com/tonistiigi/dchapes-mode | v0.0.0-20250318174251-73d941a28323 | BSD-2-Clause |
| github.com/tonistiigi/fsutil | v0.0.0-20250605211040-586307ad452f | MIT |
| github.com/tonistiigi/go-csvvalue | v0.0.0-20240814133006-030d3b2625d0 | MIT |
| github.com/tonistiigi/units | v0.0.0-20180711220420-6950e57a87ea | MIT |
| github.com/tonistiigi/vt100 | v0.0.0-20240514184818-90bafcd6abab | MIT |
| github.com/x448/float16 | v0.8.4 | MIT |
| github.com/xhit/go-str2duration/v2 | v2.1.0 | BSD-3-Clause |
| github.com/zclconf/go-cty | v1.17.0 | MIT |
| go.opentelemetry.io/auto/sdk | v1.1.0 | Apache-2.0 |
| go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc | v0.60.0 | Apache-2.0 |
| go.opentelemetry.io/contrib/instrumentation/net/http/httptrace/otelhttptrace | v0.60.0 | Apache-2.0 |
| go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp | v0.60.0 | Apache-2.0 |
| go.opentelemetry.io/otel | v1.36.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc | v1.35.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp | v1.35.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlptrace | v1.35.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc | v1.35.0 | Apache-2.0 |
| go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp | v1.35.0 | Apache-2.0 |
| go.opentelemetry.io/otel/metric | v1.36.0 | Apache-2.0 |
| go.opentelemetry.io/otel/sdk | v1.36.0 | Apache-2.0 |
| go.opentelemetry.io/otel/sdk/metric | v1.36.0 | Apache-2.0 |
| go.opentelemetry.io/otel/trace | v1.36.0 | Apache-2.0 |
| go.opentelemetry.io/proto/otlp | v1.5.0 | Apache-2.0 |
| go.uber.org/mock | v0.6.0 | Apache-2.0 |
| go.yaml.in/yaml/v3 | v3.0.4 | Apache-2.0 / MIT |
| golang.org/x/crypto | v0.38.0 | BSD-3-Clause |
| golang.org/x/net | v0.40.0 | BSD-3-Clause |
| golang.org/x/oauth2 | v0.30.0 | BSD-3-Clause |
| golang.org/x/sync | v0.17.0 | BSD-3-Clause |
| golang.org/x/sys | v0.37.0 | BSD-3-Clause |
| golang.org/x/term | v0.32.0 | BSD-3-Clause |
| golang.org/x/text | v0.25.0 | BSD-3-Clause |
| golang.org/x/time | v0.11.0 | BSD-3-Clause |
| google.golang.org/genproto/googleapis/api | v0.0.0-20250528174236-200df99c418a | Apache-2.0 |
| google.golang.org/genproto/googleapis/rpc | v0.0.0-20250528174236-200df99c418a | Apache-2.0 |
| google.golang.org/grpc | v1.74.2 | Apache-2.0 |
| google.golang.org/protobuf | v1.36.9 | BSD-3-Clause |
| gopkg.in/evanphx/json-patch.v4 | v4.12.0 | BSD-3-Clause |
| gopkg.in/inf.v0 | v0.9.1 | BSD-3-Clause |
| gopkg.in/ini.v1 | v1.67.0 | Apache-2.0 |
| gopkg.in/yaml.v3 | v3.0.1 | Apache-2.0 / MIT |
| k8s.io/api | v0.32.3 | Apache-2.0 |
| k8s.io/apimachinery | v0.32.3 | Apache-2.0 / BSD-3-Clause |
| k8s.io/client-go | v0.32.3 | Apache-2.0 / BSD-3-Clause |
| k8s.io/klog/v2 | v2.130.1 | Apache-2.0 |
| k8s.io/kube-openapi | v0.0.0-20241105132330-32ad38e42d3f | Apache-2.0 / BSD-3-Clause |
| k8s.io/utils | v0.0.0-20241104100929-3ea5e8cea738 | Apache-2.0 / BSD-3-Clause |
| sigs.k8s.io/json | v0.0.0-20241010143419-9aa6b5e7a4b3 | Apache-2.0 / BSD-3-Clause |
| sigs.k8s.io/structured-merge-diff/v4 | v4.4.2 | Apache-2.0 |
| sigs.k8s.io/yaml | v1.4.0 | Apache-2.0 / BSD-3-Clause / MIT |
| stdlib | go1.24.9 | BSD-3-Clause |
| tags.cncf.io/container-device-interface | v1.0.1 | Apache-2.0 |

## 系统包

Alpine 包的许可原文在 `THIRD_PARTY_LICENSES/alpine-packages.txt` 和 `THIRD_PARTY_LICENSES/standard/`。

### 网关镜像（Alpine，33 个）

| 名称 | 版本 | 许可 | 来源 |
|---|---|---|---|
| alpine-baselayout | 3.6.5-r0 | GPL-2.0-only | https://git.alpinelinux.org/cgit/aports/tree/main/alpine-baselayout |
| alpine-baselayout-data | 3.6.5-r0 | GPL-2.0-only | https://git.alpinelinux.org/cgit/aports/tree/main/alpine-baselayout |
| alpine-keys | 2.4-r1 | MIT | https://alpinelinux.org |
| apk-tools | 2.14.4-r1 | GPL-2.0-only | https://gitlab.alpinelinux.org/alpine/apk-tools |
| brotli-libs | 1.1.0-r2 | MIT | https://github.com/google/brotli |
| busybox | 1.36.1-r29 | GPL-2.0-only | https://busybox.net/ |
| busybox-binsh | 1.36.1-r29 | GPL-2.0-only | https://busybox.net/ |
| c-ares | 1.33.1-r0 | MIT | https://c-ares.org/ |
| ca-certificates | 20241121-r0 | MPL-2.0 AND MIT | https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/ |
| ca-certificates-bundle | 20241121-r0 | MPL-2.0 AND MIT | https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/ |
| curl | 8.14.1-r2 | curl | https://curl.se/ |
| flock | 2.40.1-r1 | MIT | https://git.kernel.org/cgit/utils/util-linux/util-linux.git |
| jq | 1.7.1-r0 | MIT | https://jqlang.github.io/jq/ |
| libcap | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcap-getcap | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcap-setcap | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcap-utils | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcap2 | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcrypto3 | 3.3.2-r1 | Apache-2.0 | https://www.openssl.org/ |
| libcurl | 8.14.1-r2 | curl | https://curl.se/ |
| libidn2 | 2.3.7-r0 | GPL-2.0-or-later OR LGPL-3.0-or-later | https://www.gnu.org/software/libidn#libidn2 |
| libpsl | 0.21.5-r1 | MIT | https://rockdaboot.github.io/libpsl |
| libssl3 | 3.3.2-r1 | Apache-2.0 | https://www.openssl.org/ |
| libunistring | 1.2-r0 | GPL-2.0-or-later OR LGPL-3.0-or-later | https://www.gnu.org/software/libunistring/ |
| mailcap | 2.1.54-r0 | Public Domain | https://pagure.io/mailcap |
| musl | 1.2.5-r0 | MIT | https://musl.libc.org/ |
| musl-utils | 1.2.5-r0 | MIT AND BSD-2-Clause AND GPL-2.0-or-later | https://musl.libc.org/ |
| nghttp2-libs | 1.62.1-r0 | MIT | https://nghttp2.org |
| oniguruma | 6.9.9-r0 | BSD-2-Clause | https://github.com/kkos/oniguruma |
| scanelf | 1.3.7-r2 | GPL-2.0-only | https://wiki.gentoo.org/wiki/Hardened/PaX_Utilities |
| ssl_client | 1.36.1-r29 | GPL-2.0-only | https://busybox.net/ |
| zlib | 1.3.1-r1 | Zlib | https://zlib.net/ |
| zstd-libs | 1.5.6-r0 | BSD-3-Clause OR GPL-2.0-or-later | https://www.zstd.net/ |

### 网页镜像（Alpine，21 个）

| 名称 | 版本 | 许可 | 来源 |
|---|---|---|---|
| alpine-baselayout | 3.6.5-r0 | GPL-2.0-only | https://git.alpinelinux.org/cgit/aports/tree/main/alpine-baselayout |
| alpine-baselayout-data | 3.6.5-r0 | GPL-2.0-only | https://git.alpinelinux.org/cgit/aports/tree/main/alpine-baselayout |
| alpine-keys | 2.4-r1 | MIT | https://alpinelinux.org |
| apk-tools | 2.14.4-r1 | GPL-2.0-only | https://gitlab.alpinelinux.org/alpine/apk-tools |
| busybox | 1.36.1-r29 | GPL-2.0-only | https://busybox.net/ |
| busybox-binsh | 1.36.1-r29 | GPL-2.0-only | https://busybox.net/ |
| ca-certificates | 20241121-r0 | MPL-2.0 AND MIT | https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/ |
| ca-certificates-bundle | 20241121-r0 | MPL-2.0 AND MIT | https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/ |
| libcap | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcap-getcap | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcap-setcap | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcap-utils | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcap2 | 2.70-r0 | BSD-3-Clause OR GPL-2.0-only | https://sites.google.com/site/fullycapable/ |
| libcrypto3 | 3.3.2-r1 | Apache-2.0 | https://www.openssl.org/ |
| libssl3 | 3.3.2-r1 | Apache-2.0 | https://www.openssl.org/ |
| mailcap | 2.1.54-r0 | Public Domain | https://pagure.io/mailcap |
| musl | 1.2.5-r0 | MIT | https://musl.libc.org/ |
| musl-utils | 1.2.5-r0 | MIT AND BSD-2-Clause AND GPL-2.0-or-later | https://musl.libc.org/ |
| scanelf | 1.3.7-r2 | GPL-2.0-only | https://wiki.gentoo.org/wiki/Hardened/PaX_Utilities |
| ssl_client | 1.36.1-r29 | GPL-2.0-only | https://busybox.net/ |
| zlib | 1.3.1-r1 | Zlib | https://zlib.net/ |

### Redis镜像（Alpine，19 个）

| 名称 | 版本 | 许可 | 来源 |
|---|---|---|---|
| alpine-baselayout | 3.7.0-r0 | GPL-2.0-only | https://git.alpinelinux.org/cgit/aports/tree/main/alpine-baselayout |
| alpine-baselayout-data | 3.7.0-r0 | GPL-2.0-only | https://git.alpinelinux.org/cgit/aports/tree/main/alpine-baselayout |
| alpine-keys | 2.5-r0 | MIT | https://alpinelinux.org |
| alpine-release | 3.22.8-r0 | MIT | https://alpinelinux.org |
| apk-tools | 2.14.13-r0 | GPL-2.0-only | https://gitlab.alpinelinux.org/alpine/apk-tools |
| busybox | 1.37.0-r20 | GPL-2.0-only | https://busybox.net/ |
| busybox-binsh | 1.37.0-r20 | GPL-2.0-only | https://busybox.net/ |
| ca-certificates-bundle | 20261020-r0 | MPL-2.0 AND MIT | https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/ |
| libapk2 | 2.14.13-r0 | GPL-2.0-only | https://gitlab.alpinelinux.org/alpine/apk-tools |
| libcap-ng | 0.8.5-r0 | GPL-2.0-or-later AND LGPL-2.1-or-later | https://people.redhat.com/sgrubb/libcap-ng/index.html |
| libcrypto3 | 3.5.9-r0 | Apache-2.0 | https://www.openssl.org/ |
| libssl3 | 3.5.9-r0 | Apache-2.0 | https://www.openssl.org/ |
| musl | 1.2.5-r13 | MIT | https://musl.libc.org/ |
| musl-utils | 1.2.5-r13 | MIT AND BSD-2-Clause AND GPL-2.0-or-later | https://musl.libc.org/ |
| scanelf | 1.3.8-r1 | GPL-2.0-only | https://wiki.gentoo.org/wiki/Hardened/PaX_Utilities |
| setpriv | 2.41.6-r1 | GPL-2.0-or-later | https://git.kernel.org/cgit/utils/util-linux/util-linux.git |
| ssl_client | 1.37.0-r20 | GPL-2.0-only | https://busybox.net/ |
| tzdata | 2026f-r0 | Public-Domain | https://www.iana.org/time-zones |
| zlib | 1.3.2-r1 | Zlib | https://zlib.net/ |

### UB、DAB、MH、updater（Debian 12），73 个源码包

各包的许可见镜像里的 `/usr/share/doc/<包名>/copyright`。

| 源码包 | 版本 | 装了哪些包 |
|---|---|---|
| acl | 2.3.1-3 | libacl1 |
| adduser | 3.134 | adduser |
| apt | 2.6.2 | apt, libapt-pkg6.0 |
| attr | 1:2.5.1-4 | libattr1 |
| audit | 1:3.0.9-1 | libaudit-common, libaudit1 |
| base-files | 12.4+deb12u15 | base-files |
| base-passwd | 3.6.1 | base-passwd |
| bash | 5.2.15-2+b13 | bash |
| bzip2 | 1.0.8-5+b1 | libbz2-1.0 |
| ca-certificates | 20250419~deb12u2 | ca-certificates |
| cdebconf | 0.270 | libdebconfclient0 |
| coreutils | 9.1-1 | coreutils |
| dash | 0.5.12-2 | dash |
| db5.3 | 5.3.28+dfsg2-1 | libdb5.3 |
| debconf | 1.5.82 | debconf |
| debian-archive-keyring | 2023.3+deb12u2 | debian-archive-keyring |
| debianutils | 5.7-0.5~deb12u1 | debianutils |
| diffutils | 1:3.8-4 | diffutils |
| dpkg | 1.21.23 | dpkg |
| e2fsprogs | 1.47.0-2+b2 | e2fsprogs, libcom-err2, libext2fs2, libss2, logsave |
| findutils | 4.9.0-4 | findutils |
| gcc-12 | 12.2.0-14+deb12u1 | gcc-12-base, libgcc-s1, libstdc++6 |
| gdbm | 1.23-3 | libgdbm6 |
| glibc | 2.36-9+deb12u15 | libc-bin, libc6 |
| gmp | 2:6.2.1+dfsg1-1.1 | libgmp10 |
| gnupg2 | 2.2.40-1.1+deb12u2 | gpgv |
| gnutls28 | 3.7.9-2+deb12u7 | libgnutls30 |
| grep | 3.8-5 | grep |
| gzip | 1.12-1 | gzip |
| hostname | 3.23+nmu1 | hostname |
| init-system-helpers | 1.65.2+deb12u1 | init-system-helpers |
| keyutils | 1.6.3-2 | libkeyutils1 |
| krb5 | 1.20.1-2+deb12u5 | libgssapi-krb5-2, libk5crypto3, libkrb5-3, libkrb5support0 |
| libcap-ng | 0.8.3-1+b3 | libcap-ng0 |
| libcap2 | 1:2.66-4+deb12u3+b1 | libcap2 |
| libffi | 3.4.4-1 | libffi8 |
| libgcrypt20 | 1.10.1-3+deb12u1 | libgcrypt20 |
| libgpg-error | 1.46-1 | libgpg-error0 |
| libidn2 | 2.3.3-1+b1 | libidn2-0 |
| libmd | 1.0.4-2 | libmd0 |
| libnsl | 1.3.0-2 | libnsl2 |
| libseccomp | 2.5.4-1+deb12u1 | libseccomp2 |
| libselinux | 3.4-1+b6 | libselinux1 |
| libsemanage | 3.4-1, 3.4-1+b5 | libsemanage-common, libsemanage2 |
| libsepol | 3.4-2.1 | libsepol2 |
| libtasn1-6 | 4.19.0-2+deb12u1 | libtasn1-6 |
| libtirpc | 1.3.3+ds-1 | libtirpc-common, libtirpc3 |
| libunistring | 1.0-2 | libunistring2 |
| libxcrypt | 1:4.4.33-2 | libcrypt1 |
| libzstd | 1.5.4+dfsg2-5+deb12u1 | libzstd1 |
| lz4 | 1.9.4-1 | liblz4-1 |
| mawk | 1.3.4.20200120-3.1 | mawk |
| ncurses | 6.4-4 | libncursesw6, libtinfo6, ncurses-base, ncurses-bin |
| netbase | 6.4 | netbase |
| nettle | 3.8.1-2 | libhogweed6, libnettle8 |
| openssl | 3.0.22-1~deb12u2 | libssl3, openssl |
| p11-kit | 0.24.1-2 | libp11-kit0 |
| pam | 1.5.2-6+deb12u3 | libpam-modules, libpam-modules-bin, libpam-runtime, libpam0g |
| pcre2 | 10.42-1+deb12u2 | libpcre2-8-0 |
| perl | 5.36.0-7+deb12u4 | perl-base |
| readline | 8.2-1.3 | libreadline8, readline-common |
| sed | 4.9-1+deb12u1 | sed |
| shadow | 1:4.13.1+dfsg1-0+deb12u1 | login, passwd |
| sqlite3 | 3.40.1-2+deb12u2 | libsqlite3-0 |
| systemd | 252.39-1~deb12u2 | libsystemd0, libudev1 |
| sysvinit | 3.06-4 | sysvinit-utils |
| tar | 1.34+dfsg-1.2+deb12u1 | tar |
| tzdata | 2026f-0+deb12u1 | tzdata |
| usrmerge | 37~deb12u1 | usr-is-merged |
| util-linux | 1:2.38.1-5+deb12u4, 2.38.1-5+deb12u4 | bsdutils, libblkid1, libmount1, libsmartcols1, libuuid1, mount, util-linux, util-linux-extra |
| xxhash | 0.8.1-1 | libxxhash0 |
| xz-utils | 5.4.1-1+deb12u2 | liblzma5 |
| zlib | 1:1.2.13.dfsg-1+deb12u1 | zlib1g |

### PostgreSQL（Debian 13），101 个源码包

各包的许可见镜像里的 `/usr/share/doc/<包名>/copyright`，没有这个文件的见 `THIRD_PARTY_LICENSES/debian-postgres.txt`。

| 源码包 | 版本 | 装了哪些包 |
|---|---|---|
| acl | 2.3.2-2+b1 | libacl1 |
| adduser | 3.152 | adduser |
| apparmor | 4.1.0-1 | libapparmor1 |
| apt | 3.0.4 | apt, libapt-pkg7.0 |
| attr | 1:2.5.2-3 | libattr1 |
| audit | 1:4.0.2-2+deb13u1 | libaudit-common, libaudit1 |
| base-files | 13.8+deb13u8 | base-files |
| base-passwd | 3.6.7 | base-passwd |
| bash | 5.2.37-2+b10 | bash |
| binutils | 2.44-3 | binutils, binutils-common |
| bzip2 | 1.0.8-6 | libbz2-1.0 |
| cdebconf | 0.280 | libdebconfclient0 |
| coreutils | 9.7-3 | coreutils |
| cyrus-sasl2 | 2.1.28+dfsg1-9 | libsasl2-2, libsasl2-modules-db |
| dash | 0.5.12-12 | dash |
| db5.3 | 5.3.28+dfsg2-9 | libdb5.3t64 |
| debconf | 1.5.91 | debconf |
| debian-archive-keyring | 2025.1 | debian-archive-keyring |
| debianutils | 5.23.2 | debianutils |
| diffutils | 1:3.10-4 | diffutils |
| dpkg | 1.22.22 | dpkg, dpkg-dev |
| e2fsprogs | 1.47.2-3+b12 | libcom-err2 |
| findutils | 4.10.0-3 | findutils |
| gcc-14 | 14.2.0-19 | gcc-14-base, libgcc-s1, libstdc++6 |
| gcc-defaults | 4:14.2.0-1 | cpp |
| gdbm | 1.24-2 | libgdbm-compat4t64, libgdbm6t64 |
| glibc | 2.41-12+deb13u5 | libc-bin, libc-l10n, libc6, locales |
| gmp | 2:6.3.0+dfsg-3 | libgmp10 |
| gnupg2 | 2.4.7-21+deb13u1, 2.4.7-21+deb13u1+b5 | dirmngr, gnupg, gnupg-l10n, gpg, gpg-agent, gpgconf, gpgsm |
| gnutls28 | 3.8.9-3+deb13u4 | libgnutls30t64 |
| grep | 3.11-4 | grep |
| gzip | 1.13-1+deb13u1 | gzip |
| hostname | 3.25 | hostname |
| icu | 76.1-4 | libicu76 |
| init-system-helpers | 1.69~deb13u1 | init-system-helpers |
| keyutils | 1.6.3-6 | libkeyutils1 |
| krb5 | 1.21.3-5+deb13u2 | libgssapi-krb5-2, libk5crypto3, libkrb5-3, libkrb5support0 |
| less | 668-1 | less |
| libassuan | 3.0.2-2 | libassuan9 |
| libbsd | 0.12.2-2 | libbsd0 |
| libcap-ng | 0.8.5-4+b1 | libcap-ng0 |
| libcap2 | 1:2.75-10+deb13u1+b3 | libcap2 |
| libedit | 3.1-20250104-1 | libedit2 |
| libffi | 3.4.8-2 | libffi8 |
| libgcrypt20 | 1.11.0-7+deb13u1 | libgcrypt20 |
| libgpg-error | 1.51-4 | libgpg-error0 |
| libidn2 | 2.3.8-2 | libidn2-0 |
| libjson-perl | 4.10000-1 | libjson-perl |
| libksba | 1.6.7-2+b1 | libksba8 |
| libmd | 1.1.0-2+b1 | libmd0 |
| libseccomp | 2.6.0-2 | libseccomp2 |
| libselinux | 3.8.1-1 | libselinux1 |
| libsemanage | 3.8.1-1 | libsemanage-common, libsemanage2 |
| libsepol | 3.8.1-1 | libsepol2 |
| libtasn1-6 | 4.20.0-2+deb13u1 | libtasn1-6 |
| libtext-charwidth-perl | 0.04-11+b4 | libtext-charwidth-perl |
| libtext-wrapi18n-perl | 0.06-10 | libtext-wrapi18n-perl |
| libunistring | 1.3-2 | libunistring5 |
| libxcrypt | 1:4.4.38-1 | libcrypt-dev, libcrypt1 |
| libxml2 | 2.12.7+dfsg+really2.9.14-2.1+deb13u3 | libxml2 |
| libxslt | 1.1.35-1.2+deb13u3 | libxslt1.1 |
| libzstd | 1.5.7+dfsg-1 | libzstd1, zstd |
| llvm-toolchain-19 | 1:19.1.7-3+b1 | libllvm19 |
| lz4 | 1.10.0-4 | liblz4-1 |
| mawk | 1.3.4.20250131-1 | mawk |
| media-types | 13.0.0 | media-types |
| ncurses | 6.5+20250216-2 | libncursesw6, libtinfo6, ncurses-base, ncurses-bin |
| netbase | 6.5 | netbase |
| nettle | 3.10.1-1 | libhogweed6t64, libnettle8t64 |
| npth | 1.8-3 | libnpth0t64 |
| nss-wrapper | 1.1.16-1 | libnss-wrapper |
| openldap | 2.6.10+dfsg-1 | libldap2 |
| openssl | 3.5.10-1~deb13u1 | libssl3t64, openssl, openssl-provider-legacy |
| p11-kit | 0.25.5-3 | libp11-kit0 |
| pam | 1.7.0-5 | libpam-modules, libpam-modules-bin, libpam-runtime, libpam0g |
| pcre2 | 10.46-1~deb13u3 | libpcre2-8-0 |
| perl | 5.40.1-6+deb13u1 | libperl5.40, perl, perl-base, perl-modules-5.40 |
| pinentry | 1.3.1-2 | pinentry-curses |
| postgresql-16 | 16.16-1.pgdg13+1 | postgresql-16, postgresql-client-16 |
| postgresql-19 | 19.0-2.pgdg13+1 | libpq5 |
| postgresql-common | 297.pgdg13+1 | postgresql-client-common, postgresql-common |
| procps | 2:4.0.4-9 | libproc2-0, procps |
| python3-defaults | 3.13.5-1 | python3 |
| python3.13 | 3.13.5-2+deb13u5 | libpython3.13-minimal, python3.13-minimal |
| readline | 8.2-6 | libreadline8t64, readline-common |
| rust-sequoia-sqv | 1.3.0-3+b2 | sqv |
| sed | 4.9-2+deb13u1 | sed |
| sensible-utils | 0.0.25 | sensible-utils |
| shadow | 1:4.17.4-2 | login.defs, passwd |
| sqlite3 | 3.46.1-7+deb13u2 | libsqlite3-0 |
| ssl-cert | 1.1.3 | ssl-cert |
| systemd | 257.13-1~deb13u1 | libsystemd-shared, libsystemd0, libudev1, systemd |
| sysvinit | 3.14-4 | sysvinit-utils |
| tar | 1.35+dfsg-3.1 | tar |
| tzdata | 2026f-0+deb13u1 | tzdata |
| ucf | 3.0052 | ucf |
| util-linux | 1:2.41.5-0+deb13u1, 1:4.16.0-2+really2.41.5-0+deb13u1, 2.41.5-0+deb13u1 | bsdutils, libblkid1, liblastlog2-2, libmount1, libsmartcols1, libuuid1, login, mount, util-linux |
| xxhash | 0.8.3-2 | libxxhash0 |
| xz-utils | 5.8.1-1+deb13u2 | liblzma5, xz-utils |
| z3 | 4.13.3-1 | libz3-4 |
| zlib | 1:1.3.dfsg+really1.3.1-1+deb13u1 | zlib1g |

## GPL、LGPL、MPL 组件的源码

都是上游发布的原版，没有修改，源码从上游获取：

- Alpine 包：<https://git.alpinelinux.org/aports/>，按上表的包名和版本找
- Debian 包：<https://snapshot.debian.org/>，按上表的源码包名和版本找
- PostgreSQL 镜像里 `pgdg` 版本的包：<https://apt.postgresql.org/>
- osslsigncode、FFmpeg、psycopg，以及按 MPL 授权的 Python 库：见各自的来源地址
- Python 库里夹带的 libiconv：<https://ftp.gnu.org/gnu/libiconv/>；libxcrypt：<https://github.com/besser82/libxcrypt/releases>；keyutils：CentOS 7.9 的 `keyutils-1.5.8-3.el7` 源码包，<https://vault.centos.org/7.9.2009/os/Source/SPackages/>
- 编进 osslsigncode 的 OpenSSL 3.5.9：<https://github.com/openssl/openssl/releases/tag/openssl-3.5.9>；zlib 1.4：<https://github.com/madler/zlib/releases/tag/v1.4>
- 按 MPL 授权的 Go 模块：模块名就是源码仓库地址，按上表的版本取

### 源码提供承诺

从你取得某个版本的镜像之日起三年内，任何人都可以来信 support@stabledge.com，写明镜像版本和组件名称。我们会提供这个版本里按 GPL、LGPL、MPL 等许可必须提供源码的第三方组件的对应源码。

这项承诺只针对第三方组件，不包括 StablEdge 自己的代码。

### Written offer for source code

For three years from the date you receive a given version of our images, anyone may write to support@stabledge.com, stating the image version and component name. We will provide the corresponding source code for the third-party components in that version whose licenses, such as the GPL, LGPL and MPL, require source code to be made available.

This offer covers third-party components only. It does not include StablEdge's own code.
