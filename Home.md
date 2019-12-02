不太建议您阅读或学习本项目的 vue 代码，这是我在初学的时候实践的成品，有很多使用频率不高的部分都没有组件化，为了直接传递数据也懒得组件化，单页 vue 文件就十分长，HTML 层级很多，用的还是宽度 4 的缩进，可能会让您看得头晕眼花，但 script 部分还是可以看的，大概

## Project setup

```bash
npm install
```

### Compiles and hot-reloads for development

```bash
npm run serve
```

### Compiles and minifies for production

```bash
npm run build
```

### Lints and fixes files

```bash
npm run lint
```

### Customize configuration

See [Configuration Reference](https://cli.vuejs.org/config/).

## Update arknights data

```bash
npm run update-data
```

## Github Actions

目前这块还在试探，坑比较多，用于自动构建和更新方舟数据，如果不需要建议删除`.github/workflows`

当你 fork 本项目后可以设置以下 secrets 来启用相应功能

- 自动构建：当更新源码 `src/**` `public/**` 后自动构建并发布到 GitHub Pages 或同步到其他远程仓库
  - `ACCESS_TOKEN`：[在此处创建](https://github.com/settings/tokens)，仅勾选 repo 即可
  - `CNAME`：GitHub Pages 的 CNAME
  - `REMOTE_URL`：填写后可以将`dist`推送到该远程仓库（注意，为强制推送，填前请三思），用户名和密码自然要包含在 URL 中，如果用户名中有`@`需要替换成`%40`

## 自动更新方舟数据

由于一个 workflow 不会触发另一个 workflow，因此不好在 GitHub 内直接实现自动更新

目前做了点变通，利用 coding 的 workflow 进行定时更新并推送回该仓库

更新时间是每周的周三和周六 4:00 AM