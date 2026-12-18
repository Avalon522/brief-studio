# Brief Studio

[打开网页版](https://avalon522.github.io/brief-studio/) · 支持本地分页、编辑与导出。Anna AI 生成需在 Anna 宿主内使用。

Anna App · brief-studio · schema 4

将项目笔记整理成 3–8 页中文汇报。生成后可改标题、要点、备注和配色，增删移动内容页，导出 16:9 PowerPoint。封面固定在第一页。文稿只保留在当前窗口，关闭前请导出。生成与删除共用一步撤回。

## 本地体验

直接打开 bundle/index.html 可编辑内置示例、下载 PPTX。AI 需要 Anna 宿主。使用 Node.js 22+ 和 uv（uvx 在 PATH 中），在解压后的项目根目录运行

```sh
npx -y @anna-ai/cli@0.1.77 validate
npx -y @anna-ai/cli@0.1.77 dev --mock-llm mock.jsonl
```

打开 http://localhost:5180/ 。保持默认 5 页点击生成，固定模拟数据应替换示例。改为 3 页再生成可复现页数不符的错误，原稿保留。模拟数据只由开发命令读取，不在 bundle 内。

## 连接 staging

按 https://staging.anna.partners/developers 完成注册验证。安装 npm install -g @anna-ai/cli@0.1.77 后在项目根目录执行

```sh
anna-app login --host https://staging.anna.partners
anna-app apps push --account https://staging.anna.partners
anna-app dev --llm-account https://staging.anna.partners --llm-app-slug brief-studio
```

push 会写入远端工作草稿。首次使用需确认 slug 可用。真实调用会消费当前用户额度。发布前应在真实宿主检查生成、下载及商店信息，再按官方审核流程提交。此包未在线注册或发布。

## 实现

app.json 为商店元数据，manifest.json 声明静态单页应用。bundle 为免构建源码和运行文件。app.js 使用宿主 SDK 的 llm.complete，每次生成发出一个请求，发送笔记、听众及页数，无自动重试。模型输出经结构与长度校验后整稿替换。预览与导出共享 paint 布局，PptxGenJS 4.0.1 在浏览器创建文本、图形和备注。字体与换行可能随本机 PowerPoint 环境变化。LICENSE 为 PptxGenJS 的 MIT 授权。

