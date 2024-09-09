Welcome to the PhotoBuddy wiki!

关于项目大结构 & 如何运行项目在本地，请看readme.md

这里会重点讲一下React里每个重要的的.jsx文件的作用：

## React（前端）结构
```
PhotoBuddy/frontend/
│
├── src (放在下面来讲）
|
├── (配置文件).env.development # 类似于根目录下的.env.development，但是这个是给前端用的，根目录下的是给后端用的
│
├── (配置文件).env.production  # 类似于根目录下的.env.production，但是这个是给前端用的，根目录下的是给后端用的
│
├── (不知道干嘛的).eslintrc.cjs 
│
├── (配置文件) Dockerfile # 前端的Dockerfile配置，主要用于创建前端镜像以及告诉docker怎么运行前端
│
├── index.html # react项目的html设置
│
├── package.json # 前端项目里的设置以及npm依赖
│
├── (重要，但不用管) package-lock.json   # package.json的锁定版本
│
├── (配置文件，基本不用动，若需要的话可能会往里添加新的依赖) package.json # 前端项目里的设置以及npm依赖
│
├── (不用管，我自己都忘了是干嘛的) postcss.config.js
│
├── （配置文件, 不用太管）tailwind.config.js # tailwindCSS 设置
│
├── （配置文件, 不用太管）vite.config.js # vite设置
```


## React src 部分

pages和component的区别：
pages里面为一些实际的页面，比如About页面，网站主页，Profile界面，Portfolio界面等.
components里面为一些组件, 大部分被某个page调用，为某个page的一部分，例如AvartarUpload是 Profile界面控制头像上传的组件, Navbar是每个页面顶端的导航栏。

```
PhotoBuddy/frontend/src
│
├── assets       # 前端的媒体素材
│
├── components   # 组件
│
├── pages        # 前端页面
│
├── App.jsx      # 该React.app的项目设置，主页面。很多库的initialization在这里
│
├── index.css    # 没啥用
│
├── main.jsx     # 调用App.jsx
```

Pages里面的每个.jsx都是一个page，根据名称，比较直观。现在在用的主要有：
About.jsx, FindMatches.jsx, Home.jsx, NoPage.jsx, Portfolio.jsx, Profile.jsx

## Components解释 (没标出来的代表已弃用或暂时没用)
```
PhotoBuddy/frontend/src/components
```
├── AvatarUpload.jsx # 头像上传组件, 在Profile.jsx里被调用 
<br>
<img width="163" alt="1725860486014" src="https://github.com/user-attachments/assets/e7ab528a-86ea-4a40-b234-00f8bece7739">

├── Carousel.jsx     # 图片滚动组件

├── CookiesConsent.jsx   # 若用户第一次访问网站，询问是否同意Cookie的组件
<br>
<img width="422" alt="1725860690696" src="https://github.com/user-attachments/assets/a17d18b4-fbc8-4316-aaf5-a5d133c1d16e">

├── IntroBlock.jsx    # 主页面的intro block

├── ModelCard.jsx   # 用在findMatches.jsx页面上，展示模特的卡片
<br>
<img width="175" alt="1725860820697" src="https://github.com/user-attachments/assets/945a1e34-730e-47d1-99cf-72d0c0ed5560">

├── Navbar.jsx # 每个页面顶端的导航栏

├── PersonalForm  # Profile页面的填写信息的表格，比较冗长

├── PhotographerCard.jsx # 同上面的ModelCard.jsx类似

├── PortfolioForm # Portfolio页面的表格 （包括了上传图片，自我介绍等），比较冗长，后期可能需要restructure

