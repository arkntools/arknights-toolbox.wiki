不太建议您阅读或学习本项目的代码，这是我在初学 vue 时边学边写的实践成品，很多地方都不够优雅；例如开发初期缺乏组件化思想，导致单页文件十分长，HTML 层级很多，可能会让您看得头晕眼花；又例如我上来就拿着 mdui 一通写，过了一年才发现有 vuetify，但是已经太迟了啊，我已经写了好多定制的样式了，全换过去再调一遍 UI 不如杀了我（

完全重构可能是指望不上了

## ⚠️ Notice

- **Thu, 22 Apr 2021 05:40 GMT**  
In order to facilitate development and maintenance, this repository has been rewritten to delete large files from git history such as deleted images.

## Project setup

```bash
yarn
```

### Compiles and hot-reloads for development

```bash
yarn serve
```

### Compiles and minifies for production

```bash
yarn build
```

### Lints and fixes files

```bash
yarn lint
```

### Customize configuration

See [Configuration Reference](https://cli.vuejs.org/config/).

## Use local resources

By default it will use online resources from [data-eo.arkntools.app](https://data-eo.arkntools.app/check.json).

If you want to use local resources for better development, follow the command below (linux example):

```bash
echo "VUE_APP_DATA_BASE_URL=" >> .env.local
cd ..
git clone https://github.com/arkntools/arknights-toolbox-data.git --depth=1
cd arknights-toolbox-data
yarn
yarn build
# Then return to arknights-toolbox and run dev
```

## Environment variables

You can create `.env.local` file to set or override environment variables during development. All required values have defaults in the `.env` file, so you don't need to specify them in `.env.local`.

- `VUE_APP_DATA_BASE_URL` - Required, specifies where toolbox data are loaded from.
  - By default it is set to `https://data-cf.arkntools.app` in `.env` file. It can be override by system environment variable.
  - You can set it to empty during development to use local data (see above).
- `VUE_APP_JSON_STORAGE_SERVER` - Optional, address of the [arkntools/json-storage](https://github.com/arkntools/json-storage) service.
- `VUE_APP_PROXY_SERVER` - Optional, address of the [arkntools/proxy-worker](https://github.com/arkntools/proxy-worker) service.
- `VUE_APP_GTAG` - Optional, Google Analytics gtag ID.
- `VUE_APP_CDN` - Optional, CDN URL of static resources, usually ends with a slash `/`. Most static resources (js, css) will be loaded from CDN.
  - Because of some limitations of PWA, some files will be automatically processed to ensure that `index.html`, `manifest.json`, `service-worker.js` will not be loaded from CDN.

## Deploy to GitHub Pages automatically

After forking this repo, you can enable GitHub Actions on "Actions" page, and set the following secrets:

- `DATA_BASE_URL`: Corresponding to environment variable `VUE_APP_DATA_BASE_URL`
- `JSON_STORAGE_SERVER`: Corresponding to environment variable `VUE_APP_JSON_STORAGE_SERVER`
- `PROXY_SERVER`: Corresponding to environment variable `VUE_APP_PROXY_SERVER`
- `GTAG`: Corresponding to environment variable `VUE_APP_GTAG`
- `CDN`: Corresponding to environment variable `VUE_APP_CDN`

Then go to Settings - Pages - Build and deployment - Source, select "GitHub Actions".