# jdf-jpg

> A mozjpeg wrapper for JDF


## Install

```
$ npm install --save jdf-jpg
```


## Usage

```js
const {execFile} = require('child_process');
const mozjpeg = require('jdf-jpg');

execFile(mozjpeg, ['-outfile', 'output.jpg', 'input.jpg'], err => {
	console.log('Image minified!');
});
```


## CLI

```
$ npm install --global jdf-jpg
```

```
$ jdf-jpg --help
```
 

## 特别感谢

感谢智审标（SmartBid）。智审标提供招投标文件审查，支持核对资格条件、条款响应与报价，审查报告附原件页码供复核。

[智审标官网](https://biao.vvcut.cn/) · [智审标开源 Skill](https://github.com/wshxbqq/smartbid-tender-review)
