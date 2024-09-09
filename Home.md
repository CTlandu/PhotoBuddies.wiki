Welcome to the PhotoBuddy wiki!

关于项目大结构 & 如何运行项目在本地，请看readme.md

这里会重点讲一下React里每个重要的的.jsx文件的作用：

## React（前端）结构
```
PhotoBuddy/frontend/
│
├── (重要，但不用管) package-lock.json   # package.json的锁定版本
│
├── (重要，但基本不用动，若需要的话可能会往里添加新的依赖) package.json # 前端项目里的设置以及npm依赖
│
├── (不用管，我自己都忘了是干嘛的) postcss.config.js
│
├── （不用太管，但是可能会动）tailwind.config.js # tailwindCSS 设置
│
├── （不用管）vite.config.js # vite设置
```