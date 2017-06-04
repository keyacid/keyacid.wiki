ORIGINALLY POSTED ON 2017-06-02

本文由[Wangwill](https://blog-wangwill.rhcloud.com/)撰写，原文位于[https://blog-wangwill.rhcloud.com/archives/23/](https://blog-wangwill.rhcloud.com/archives/23/)。很感激他的贡献，于是转发过来~

---

> 声明：我自己还没有玩透这个程序，先发个文占个坑。感觉这玩意很容易就被用来发车啊，咳咳咳，最近身体真的有点虚。。

感谢作者yvbbrjdr对本文的指导

<img height="200" width="200" src="https://avatars0.githubusercontent.com/u/28569226" />

## keyacid项目地址 ：[keyacid](https://github.com/keyacid)

感觉上信息可以通过2种方式传，在使用keyacid加密后：

1. 通过Keybeaker匿名传输 [keybeaker](https://github.com/keyacid/keybeaker)
2. 通过普通聊天软件传输（损失一定匿名性）

---

# 第一部分————本地客户端传递

## 下载客户端

首先进入Keyacid项目发布界面下载最新客户端 [https://github.com/keyacid/keyacid/releases](https://github.com/keyacid/keyacid/releases)

解压缩后运行 keyacid.exe

## 设置启动密码

第一次启动程序需要设置密码 之后再次启动就需要输入第一次设置的密码后才能继续操作

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/3978092939.png)

## 软件界面

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/3148043064.png)

**左边框 明文 右边框 密文**

中间为操作指令 自上而下分别为 **加密，解密，签名，验证， 匿名，文件**。

## 新建身份

先选择右下方Local Profiles --&gt; New 建立自己的身份 会弹出保存身份名称，Private Key(**勿泄露传播给他人**)和 Public Key 3个弹窗。

## 导入他人身份

右边中间 Remote Profiles 下的 New 是用来导入他人身份的。

可以把他人身份直接备注上，以防后期多人情况弄混身份。

> 一定！一定！一定！要注意身份的选择

## 加解密信息

使用加密功能时，在软件左边方框填入~~神秘代码~~（我在说什么）点击右下方Local Profiles的身份（此时自己作为发送者）点击右上方 Remote Profiles(选择钦定的接受者)

中间选择最上方 Encrypt后 点击下方 Operate--&gt;复制右边框中生成的神秘^2代码 然后就可以把它发送给收信人了！

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/3708523515.png)

解密功能即是接收者点击Decrypt，把上面步骤中的神秘2次方代码复制到右边框，在Local Profiles那里选择自己的身份，在Remote Profiles里选择发送者的身份，再点击Operate即可得到发送者信息的明文。

---

# 第二部分————网站传递

## 使用keybeaker网站传递信息

链接：[keybeaker](http://keybeaker.yvbbrjdr.me/)

## 登陆网站

打开网站后，点击右上方Inbox

网站会随机出现一组登陆信息

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/2568879186.png)

复制指定身份的Public Key 到第一个框中

> Local Profiles 第一次点击的是身份备注，第二次是Private Key, 第三次才是Public Key

复制网站的随机登陆信息到本地的Keyacid程序的左边框，中间选择 Sign（自己身份的签名）后点击 Operate 将右边生成的代码复制进网站的Signature 点击Login即可登陆

## 网站界面

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/78828524.png)

## 添加联系人

点击右上方Menu菜单--&gt; Manage Aliases--&gt; Create a new alias--&gt;复制联系人的Public Key,添加备注。

## 发送信息

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/3741788066.png)

Receiver Public Key 填入接受方的公钥/选择已保存的联系人

Content填写需要发送的已加密信息

**一般不在Content里写明文**

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/208553781.png)

Sig 客户端生成步骤 （懒得打字 直接上图）

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/1095685916.png)

复制Sig到网站后 点击发送

## 网站发信息成功界面

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/2257024916.png)

---

# P.S.

使用效果，2个神经病啊

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/3640901983.png)

## 关于匿名的使用

引用自作者

> 匿名加密就是只用对方的公钥给信息加密，这样对方收到信息之后用私钥解密就行了。不过解密的时候没法判断来源（即谁发的），所以叫匿名加密。加密的时候选中匿名加密，再选接收者Remote Profile就能加密了。解密的时候选中匿名解密，然后选接收者自己的Local Profile就能解密了。两个过程都不需要两个Profile都选，这就是匿名的意义。而且一旦加密完成，发送者自己就没办法给消息解密了。（只有接收者能解密）

---

## 文件加解密

![](https://blog-wangwill.rhcloud.com/usr/uploads/2017/06/1503619399.png)

## 加密文件

选择完加解密双方身份后,勾选 File,点击 Operate--&gt;打开要加密的文件--&gt;保存加密后的文件--&gt;发给收件人

文件格式可以自行修改，但要告知收件人。

## 解密文件

收件人选择Decrypt，Local Profiles选择自己身份，Remote Profiles选择发件人的身份--&gt;Operate--&gt;保存解密后的文件

文件大小限制： 内存大小+虚拟内存大小&gt;文件大小 即可