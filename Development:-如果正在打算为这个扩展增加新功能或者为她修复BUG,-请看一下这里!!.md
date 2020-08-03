这个项目的测试和发布是**自动进行**的.

**Github Actions**中有`CI`, `UploadRelease`, `VSCEPulish`,三个动作.


CI在每次PUSH都会执行, 进行单元测试, `CI`除了PUSH之外,在平时每小时都会执行一次, 因为单元测试中包含对外部API的测试.
 
`UploadRelease`和`VSCEPulish` 会在新的Tag被PUSH时进行.`UploadRelease`在单元测试没问题后自动将扩展打包成vsix文件, 然后上传至github release. `VSCEPulish`在单元测试没问题后将扩展发到Vscode Marketplace.

> **Note:** 在打上新的Tag时, 如果版本迭代了, 记得更新package.json中的version值. 否则VSCEPulish的动作会失败.如果很不幸,你真忘了,请呼叫 @sdttttt


---

如果我的代码给您造成了困惑, 请联系我.

![w7vfzhamyn651.jpg](https://idanmu.net/2020/08/567ae994481f3.jpg)