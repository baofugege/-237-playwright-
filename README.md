# 前端记忆存储踩坑实录：一个刷新丢了237条用户草稿，我用Playwright堵上了这个漏洞

> 本文配套源码。完整文章见 [DevOS Blog](https://github.com/baofugege)

凌晨两点被运营电话炸醒，用户群炸锅：辛苦填了半小时的复杂表单，不小心刷新了一下页面，草稿全没了。后台一查，237条草稿仅剩3条。不是后端丢的——数据库根本没收到请求。问题出在前端记忆存储，而我们**没有一行自动化测试覆盖过它**。后来我们用 Playwright 给 localStorage 和 IndexedDB 的持久化加了自动化测试，再没出过同类事故。这篇文章就把这套“记忆存储体检”方案完整拆出来，连代码一起给你。

---

## 问题拆解：记忆存储为什么会悄无声息地坏掉

## 快速开始

```bash
git clone https://github.com/baofugege/前端记忆存储踩坑实录一个刷新丢了237条用户草稿我用playwright堵上.git
pip install -r requirements.txt  # 如果有依赖
python main.py
```

## 代码结构

- **把上面 `memory-storage.spec.ts` 复制进项目，改一下路由和选择器，然后跑：**

## License

MIT
