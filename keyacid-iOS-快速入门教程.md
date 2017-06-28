[![](https://yvbbrjdr.me/wp-content/uploads/2017/06/App-Store-Badge.png)](https://itunes.apple.com/cn/app/keyacid/id1252296698?mt=8)

---

既然是快速入门，那我就写得简洁易懂一点。在看这篇教程之前，你需要知道这个软件的用途，即保护你和他人之间的通信，只有通信双方能看到明文，而且不会被其他人篡改。这个程序适用于任何媒介，包括不可信的微信等。下面直接进入正题。

keyacid的基本操作流程是，你和通信的对方交换公钥（这个现在不懂没关系），然后你发的每个消息程序都会帮你转换成密文，你把密文发给对方，对方用程序解密回明文。只有你和对方能解密，其他人都会解密失败。如果有人尝试对密文进行篡改，对方就会解密失败，这样篡改就暴露了。

打开keyacid，程序会自动跳转到Profiles管理界面。

<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.31.24-.png" width="400" height="711"/>

Local Profiles是你自己。点击Local Profiles下面的Add会进入一个新的界面。输入你的名字（昵称），点击下面的Generate Key Pair（随机生成密钥对），再点击Copy Public Key，你就把你的公钥复制到剪贴板了。点击Save保存。把这段公钥粘贴给通信的对方。

<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.32.04-.png" width="400" height="711"/>

对方也会把他的公钥发过来。你点击Remote Profiles下面的Add，输入对方的名字，粘贴对方的公钥，点击Save保存。

<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.32.39-.png" width="400" height="711"/>

在Profiles界面，单击你的profile和通信对方的profile，这样两个profile右面会出现一个对勾，就表示是你给对方那个人发加密消息。

<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.32.55-.png" width="400" height="711"/>

回到keyacid主界面，在输入框输入你想发送的消息，底下选Signed（防篡改模式），再点Encrypt & Copy，上面的输入框会生成一段密文，并且这段密文自动复制进了你的剪贴板，把它直接粘贴进通信软件发给对方就行了。

<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.33.31-.png" width="400" height="711"/>
<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.33.33-.png" width="400" height="711"/>

收到对方发来的密文，你只要把密文拷进输入框，点击下面的Decrypt就能解密。如果密文有问题或者你选错了Profile，都会提示解密失败。

如果你和对方已经交换过公钥，那么再次使用keyacid的时候就不必重新交换，直接在Profiles界面点击双方的profile即可。你的公钥可以分发给任何人，可以公开地放在你的个人主页、空间里，这都是非常安全的。一般情况下，没有必要创建多个Local Profile，而一个Remote Profile对应一个其他人，在加密之前千万不要选错。

如果你想迁移私钥，你需要在安全的媒介中（比如新建临时的keyacid profile）传输。传输后将私钥粘贴进Private Key中，点击Generate Public Key，就可以生成对应的（和之前一样的）公钥。

<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.33.56-.png" width="400" height="711"/>

**重要的注意事项：**

- **Local Profile里的Private Key是你的私钥，绝对不可以泄露，否则你的加密信息相当于完全公开。**
- **考虑到不可信的媒介有可能在交换公钥的时候篡改公钥，而且没法验证，造成明文泄露，我强烈建议面对面用二维码交换（就是下面的QR Code按钮），实在没条件的也最好用可信媒介，比如iMessage交换。**

<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.43.43-.png" width="400" height="711"/>
<img src="https://yvbbrjdr.me/wp-content/uploads/2017/06/Simulator-Screen-Shot-Jun-28-2017-20.43.45-.png" width="400" height="711"/>

以上只是keyacid最基本的用法，除此之外，keyacid还支持匿名发送，数字签名等功能，电脑版的keyacid还支持对文件进行操作。keyacid也不仅可以用于安全通信，还可以保护文件不被网盘审查等。更多的用法，请见[更高级的教程](https://github.com/keyacid/keyacid/wiki/keyacid%E7%9A%84%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86%E5%92%8C%E8%BF%9B%E9%98%B6%E7%94%A8%E6%B3%95)。